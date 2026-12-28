# Device integration overview

DhiMed combined a physical touchscreen kiosk with a connected-device software workflow. This document describes the integration capabilities at a portfolio level; the commercial implementation and vendor-specific communication details are not published.

## Integration surfaces

| Surface | Purpose | Technical considerations |
| --- | --- | --- |
| Bluetooth devices | Capture readings from supported blood pressure monitors, pulse oximeters, glucometers and scales | Connection lifecycle, device compatibility, pairing, reading transfer and units |
| OCR capture | Read values from device displays where appropriate | Image quality, recognition confidence, units, and confirmation of extracted values |
| NFC | Support contactless interactions | Tag detection and interaction with the appropriate software workflow |
| Kiosk frontend | Present the capture process and associated software flows | User experience, guided steps, clear status and recovery from interrupted interactions |
| Clinic backend | Support patient, doctor, telemedicine and clinic workflows | Integration boundaries, data integrity and access control |

The technology stack included Flutter for Android and web, a Python backend and MongoDB/MySQL.

## Integration design discussion

The following is a **conceptual pattern** for discussing connected-device designs. It is not a claim that these specific abstractions or mechanisms existed in the original implementation.

```mermaid
flowchart TD
  S["Start measurement session"] --> D["Choose supported device or input"]
  D --> C["Acquire reading"]
  C --> V["Check capture integrity and units"]
  V --> Q{"Capture valid?"}
  Q -->|"No"| R["Show capture issue / request recapture"]
  R --> C
  Q -->|"Yes"| W["Hand off to application workflow"]
  W --> E["Complete or repeat as required"]
```

### Engineering questions for interview discussion

- How do you isolate vendor-specific communication logic from the application interface?
- How should the workflow handle unavailable, disconnected or incompatible devices?
- When using OCR, what happens when a value is missing, ambiguous or unreadable?
- How do you preserve units and distinguish readings from different devices?
- How should the application avoid unintentionally mixing measurement sessions?
- Which capture paths can be covered by test doubles before testing against real hardware?

These are engineering considerations, not a published description of clinical safeguards or a claim of completed tests. No patient records, live device endpoints or proprietary integration details are included.
