# Device integration overview

DhiMed combines a physical touchscreen kiosk with device integration and clinic management software. The application was delivered to multiple clients, with four healthcare kiosk deployments.

## Integrated medical devices

| Integrated device | Captured information / role |
| --- | --- |
| Pulse oximeter | Oxygen saturation and pulse-related readings |
| Digital blood pressure monitor | Non-invasive blood pressure |
| Glucometer | Blood glucose |
| Digital thermometer | Body temperature |
| Digital stadiometer | Height |
| Smart weighing scale | Bluetooth integration capturing 50 metrics, including weight and body composition |
| Haemoglobin analyser | Haemoglobin |
| ECG device | Electrocardiogram integration |

## Kiosk application hardware

| Component | Device specification / role |
| --- | --- |
| Application tablet | Android touchscreen tablet |
| Camera | Image input for OCR-based capture |
| NFC tags | Contactless interactions within the application |

## Integration methods

| Surface | Purpose | Integration area |
| --- | --- | --- |
| Bluetooth | Capture measurements from compatible devices; smart scale integration | Connection lifecycle, device compatibility, pairing and reading transfer |
| OCR capture | Read values from device displays where appropriate | Image quality, recognition confidence, units, and confirmation of extracted values |
| NFC | Support contactless interactions | Tag detection and interaction with the appropriate software workflow |
| Kiosk frontend | Present the capture process and associated software flows | User experience, guided steps, clear status and recovery from interrupted interactions |
| Python (FastAPI) clinic backend | Support patient, doctor, telemedicine and clinic workflows | Integration boundaries, data integrity and access control |

The technology stack included Flutter for Android and web, a Python (FastAPI) backend and MongoDB/MySQL. The smart weighing scale was integrated via Bluetooth. Device manufacturer and model details are confidential.

## Smart weighing scale integration

The smart weighing scale was integrated via Bluetooth and captured **50 metrics** within the DhiMed application. Its measurements contributed to the solution’s broader coverage of 70+ health metrics, including weight and body composition.

## Captured measurements and tests

The documented application catalogue contains 23 health-parameter labels and 15 rapid-test labels, including vital signs, body composition, haemoglobin, blood glucose and rapid-test information. These labels can encompass multiple underlying device metrics. See the [full captured catalogue](captured-parameters.md).

## Integrated workflow

- Bluetooth medical devices transfer supported measurements into the kiosk application.
- OCR captures readings from device displays where applicable.
- NFC supports contactless interactions separately from clinical measurement capture.
- The kiosk application connects the capture workflow to the clinic management platform, which supports patient, clinician, telemedicine and clinic workflows.

The integration overview describes the delivered solution at a high level. Proprietary protocols, vendor SDKs and patient information remain confidential.
