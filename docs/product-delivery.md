# Product delivery case study

## Commercial delivery

DhiMed was a live commercial healthcare application delivered to multiple clients. Four healthcare kiosks were deployed, including in a primary health centre. The application supported patient, doctor, telemedicine and clinic workflows, with integrated medical devices (including ECG) capturing more than 70 health metrics and recording rapid-test information. The smart scale alone captured 50 metrics.

## My role

As Developer and Product Owner (April 2023 – December 2024), I owned the product direction and backlog, worked with software and manufacturing partners, and helped take DhiMed from initial requirements through commercial delivery and deployment.

## Product and technical delivery

| Area | Evidence |
| --- | --- |
| Discovery | Worked from patient, clinician and clinic requirements |
| Product ownership | Managed vision, roadmap and backlog |
| Hardware collaboration | Designed and engineered kiosks with manufacturing partners for deployment |
| Technical delivery | Integrated multiple medical devices, including ECG, a Bluetooth-connected smart scale, OCR, NFC and software workflows |
| Release delivery | Led release delivery and used client feedback to refine priorities |
| Deployment | Live application delivered to multiple clients; four kiosks deployed |
| Health metrics | 70+ across the solution, including 50 from the Bluetooth-connected smart scale |
| Capture catalogue | 23 health-parameter labels and 15 rapid-test labels ([view all](captured-parameters.md)) |

## Decisions and trade-offs

### Supporting devices with different interfaces

The device integration strategy combined Bluetooth and optical character recognition (OCR) instead of relying on a single communication method. The Bluetooth-connected smart weighing scale captured 50 metrics; OCR provided a separate capture path for readings from device displays. The trade-off was between direct device communication and broader device compatibility, with different capture paths requiring different handling.

### Unifying measurement capture and clinic workflows

The product combined a Flutter application for Android and web with a Python (FastAPI) backend and MongoDB/MySQL. This kept connected-device acquisition within the wider clinic application, rather than treating the kiosk as a stand-alone measurement device. The trade-off was the additional integration work required to connect multiple device types with patient, clinician and clinic workflows.

### Maintaining separate interaction and measurement functions

NFC and medical-device inputs were integrated as distinct capabilities. NFC supported contactless interaction, while Bluetooth, OCR and connected medical devices supplied health measurements. Keeping these functions separate reflected their different roles in the application.

Proprietary vendor protocols, detailed deployment configurations and patient information remain confidential.

## Transferable skills

Technical analysis · stakeholder management · roadmap and backlog ownership · software and hardware integration · connected devices · commercial deployment · iterative releases · cross-functional collaboration.
