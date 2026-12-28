# Device integration overview

DhiMed combines a physical touchscreen kiosk with device integration and clinic management software. The application was delivered to multiple clients, with four healthcare kiosk deployments.

## Device and application integration

| Surface | Purpose | Integration area |
| --- | --- | --- |
| Bluetooth devices | Capture readings from supported blood pressure monitors, pulse oximeters, glucometers and scales | Connection lifecycle, device compatibility, pairing, reading transfer and units |
| OCR capture | Read values from device displays where appropriate | Image quality, recognition confidence, units, and confirmation of extracted values |
| NFC | Support contactless interactions | Tag detection and interaction with the appropriate software workflow |
| Kiosk frontend | Present the capture process and associated software flows | User experience, guided steps, clear status and recovery from interrupted interactions |
| Clinic backend | Support patient, doctor, telemedicine and clinic workflows | Integration boundaries, data integrity and access control |

The technology stack included Flutter for Android and web, a Python backend and MongoDB/MySQL.

## Integrated workflow

- Bluetooth medical devices transfer supported measurements into the kiosk application.
- OCR captures readings from device displays where applicable.
- NFC supports contactless interactions separately from clinical measurement capture.
- The kiosk application connects the capture workflow to the clinic management platform, which supports patient, clinician, telemedicine and clinic workflows.

The integration overview describes the delivered solution at a high level. Proprietary protocols, vendor SDKs and patient information remain confidential.
