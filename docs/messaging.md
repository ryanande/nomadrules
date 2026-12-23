# Messaging

What runs today: one queue, from the crawler to ingest, carrying `LawChangeDetected`
(`src/crawler/src/types/messages.ts`). After ingest the services work from the shared Postgres database.

## The transport seam

**Decision: Broker-neutral messaging seam (Service Bus now, RabbitMQ possible later)**
- **Why**: Service Bus is managed and near-free at our volume, but a move to AWS or on-prem would favor RabbitMQ. A library like MassTransit/Wolverine/Rebus would only cover .NET (the crawler publishes from TypeScript) and MassTransit v9 is commercially licensed, so the seam is our own thin interfaces: crawler `IMessagePublisher` (`src/crawler/src/core/messageBus.ts`) and ingest `IMessageSource` (`src/ingest/NomadRules.Ingest/Ingest/`). Each has a transport registry (`transports` map / `MessageSources`); an unknown `TRANSPORT` fails fast.
- **Contract a new transport must keep**: at-least-once delivery; consumer settles only after the DB row is durable (`CompleteAsync`); poison messages go to a dead-letter destination (`DeadLetterAsync`, e.g. RabbitMQ reject to a DLX); dedup is by the producer's `messageId` in the DB, so brokers need no exactly-once feature; messages are the JSON `LawChangeDetected` envelope (no broker-specific headers).
- **To add RabbitMQ**: implement both interfaces, add one registry entry per service, add broker settings to Helm/Terraform. No pipeline code changes.
- **Trade-off**: Helm/Key Vault names and env vars (`AZURE_SERVICE_BUS_*`, `servicebus-connection-string`) are still Azure-named; neutralize them when a second transport actually lands rather than speculatively.


## Planned events

The event-driven design this repo started from. **Only `LawChangeDetected` is built**, and its fields are the ones in
`messages.ts`, not these.

#### Events Published

All events follow a common envelope:
```json
{
  "eventType": "string (PascalCase)",
  "eventId": "UUID",
  "timestamp": "ISO 8601",
  "correlationId": "UUID",
  "payload": { /* service-specific data */ }
}
```

**Crawler** publishes:
- `law_change_detected` — { sourceId, state, category, rawText, url, detectedAt }

**Summarizer** publishes:
- `law_change_summarized` — { changeId, plainEnglishSummary, headline, affectedSegments, qualityScore }

**Scorer/Tagger** publishes:
- `law_change_scored` — { changeId, severity, actionRequired, deadline }
- `law_change_tagged` — { changeId, states[], categories[], segments[] }

**Subscriber API** publishes:
- `subscriber_registered` — { subscriberId, email, domicile, categories }
- `subscriber_profile_updated` — { subscriberId, renewalDates, categoryPreferences }

**Email Delivery** publishes:
- `digest_sent` — { subscriberId, itemCount, sentAt }
- `urgent_alert_sent` — { subscriberId, changeId, sentAt }

**Portal** consumes all events for real-time feed and notification history.

#### Service Dependencies

```
Crawler → AsyncBus
  └─→ Summarizer → AsyncBus
       └─→ Scorer/Tagger → AsyncBus
            └─→ Subscriber API (matches change to profiles)
                 └─→ Email Delivery Service (routes to digest or urgent)
                      └─→ Portal (displays feed)
```
