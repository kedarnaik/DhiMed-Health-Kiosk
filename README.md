# DhiMed | Healthcare Kiosk

**Real-world healthcare product delivery · Connected medical devices · Technical product ownership**

<p align="center">
  <img src="assets/dhimed-kiosk.png" alt="DhiMed touchscreen healthcare kiosk product image" width="780">
</p>

DhiMed is a self-service healthcare kiosk that brings multiple medical-device readings into a single digital workflow. I worked across product discovery, software development, hardware integration and deployment, collaborating with manufacturing partners to turn the concept into a physical product.

| Project evidence | Summary |
| --- | --- |
| Role | Director and Product Owner; hands-on software and hardware integration delivery |
| Delivery period | April 2023 – December 2024 |
| Deployment | Four healthcare kiosks, including a primary-care setting |
| Scope | 70+ health parameters across the wider solution |
| Device integration | Bluetooth medical devices, optical character recognition (OCR) and NFC |
| Application stack | Flutter (Android and web), Python backend, MongoDB and MySQL |

> This repository is a portfolio case study of previously delivered work. It does not contain the original commercial application's source code, vendor SDKs or patient records.

## The problem

Health measurements arrive from different types of devices, while clinics need a coordinated workflow rather than isolated instrument displays. The product goal was to bring connected measurement capture and clinic workflows together in a self-service kiosk, with a practical interface for real healthcare settings.

## Hardware and software integration

| Device or input | Role in the workflow |
| --- | --- |
| Blood pressure monitor | Capture blood pressure measurements |
| Pulse oximeter | Capture oxygen saturation and pulse |
| Glucometer | Capture blood glucose readings |
| Scales | Capture weight and supported scale measurements |
| NFC tags | Support contactless interaction within the solution |
| OCR | Capture readings from device displays where applicable |

Bluetooth integration and OCR address different sources of device data. NFC is a separate contactless interaction capability, not a clinical measurement device. The table is representative; the 70+ figure refers to the overall health-parameter scope, not the number of physical instruments.

### High-level solution

```mermaid
flowchart LR
  subgraph D["Connected devices and input"]
    BP["Blood pressure monitor"]
    OX["Pulse oximeter"]
    GL["Glucometer"]
    SC["Scales"]
    OCR["OCR-based reading capture"]
    NFC["NFC tags"]
  end
  subgraph K["Kiosk"]
    UI["Flutter interface"]
    CAP["Device integration / capture"]
  end
  subgraph P["Clinic management platform"]
    API["Python backend"]
    DB[("MongoDB / MySQL")]
    WF["Patient, doctor and clinic workflows"]
  end
  BP --> CAP
  OX --> CAP
  GL --> CAP
  SC --> CAP
  OCR --> CAP
  NFC --> UI
  CAP --> UI
  UI --> API
  API --> DB
  API --> WF
```

*Conceptual system overview for this portfolio, not a reproduction of the original production architecture or a device-specific protocol specification.*

## My contribution

- Owned product vision, roadmap and backlog for the clinic management platform.
- Translated patient, clinician and clinic requirements into software workflows.
- Designed healthcare kiosk prototypes in collaboration with manufacturing partners.
- Worked on integrating Bluetooth medical devices, OCR-based capture and NFC capabilities into the wider solution.
- Led discovery, MVP and beta release activities, balancing user feedback, technical feasibility and operational constraints.
- Helped deliver and deploy four healthcare kiosks, including an installation in a primary health centre.

## Why this project matters

DhiMed demonstrates end-to-end delivery across physical hardware, software, external partners and operational users. The experience is directly transferable to connected-device products, self-service kiosks, systems integration and technical product ownership.

- [Device integration overview](docs/device-integration.md)
- [Product delivery case study](docs/product-delivery.md)

## Repository scope

This is documentation, not an open-source medical device or an installable clinical application. No claims are made here about diagnostic accuracy, regulatory clearance or clinical outcomes. Commercial implementation details and confidential information are intentionally excluded.
