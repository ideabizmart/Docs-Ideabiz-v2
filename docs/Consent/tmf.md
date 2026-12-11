# TM Forum (TMF) reference

Which of our APIs are **TMF-ready**, and which TM Forum Open API each one follows. Every
TMF-ready API also has a native (IdeaBiz) format; you can use either, or both while you
migrate.

| API | TMF-ready | TM Forum specification | What follows it |
|-----|-----------|------------------------|-----------------|
| MSISDN Detect status and lookup, TMF format — `msisdndetect-tmf/v1/status`, `/lookup` | **Yes** | **TMF681** format, **TMF632** `IndividualIdentification` | TMF envelope and `ERR-` codes; the subscriber as an `IndividualIdentification` of an `Individual` with a mobile `contactMedium` |
| MSISDN Detect status and lookup, IdeaBiz format | No (native) | — | IdeaBiz `statusCode` format |
| MSISDN Detect server notification | No (native) | — | IdeaBiz format |
| MSISDN Resolver — `msisdn_resolver/tmf/v1/individualIdentification` | **Yes** | **TMF632** `IndividualIdentification` | Same resource as MSISDN Detect TMF |
| Consent v2 lookup API, TMF endpoints — `consent-ext-tmf/v1/status`, `/lookup` | **Yes** | **TMF681** format, **TMF632** `IndividualIdentification` | Same envelope as MSISDN Detect; journey data in `characteristic`, custom fields in `attachment` |
| Consent v2 notifications, TMF format | **Yes** | **TMF681** format, **TMF632** `IndividualIdentification` | Same body as the TMF lookup |
| Consent v2 payment status | Mapped | **TMF676** Payment Management (`Payment`) | Charges map to the `Payment` resource; the TMF endpoints still return the TMF681-format body |
| Consent v2 lookup and notifications, native format | No (native) | — | Flat native format |
| Consent v2 OAuth2 — `/v2/authorize`, `/v2/token`, `/v2/userinfo` | No | — | OAuth 2.0 / OpenID Connect |

!!! note
    TMF632, TMF676 and TMF681 are TM Forum Open API specifications. Our TMF formats follow their resource shapes; they are not a TM Forum certification.

## Pick a format

- Your stack already uses TM Forum Open APIs: use the TMF-ready endpoints.
- Otherwise use the native format. It is flatter and carries every field, including some
  that the TMF format does not carry yet (see [Notifications](consent-v2/notifications.md)).
- Authentication errors on the TMF endpoints use the native error shape, because they are
  returned before the TMF handler runs.
