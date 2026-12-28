# DhiMed | Healthcare Kiosk

**Commercial healthcare platform · Live client deployments · Connected medical devices**

<p align="center">
  <img src="assets/dhimed-kiosk.png" alt="DhiMed touchscreen healthcare kiosk product image" width="780">
</p>

DhiMed is a commercial healthcare kiosk and clinic management application delivered to multiple clients. Four kiosks were deployed, including in a primary health centre, with integrated medical devices supporting more than 70 health parameters across the solution.

As Director and Product Owner, I owned the product roadmap and worked across software delivery, device integration, collaboration with hardware manufacturers and client deployments.

| Delivery | Summary |
| --- | --- |
| Role | Director and Product Owner; hands-on software and hardware integration delivery |
| Delivery period | April 2023 – December 2024 |
| Deployment | Live commercial application delivered to multiple clients; four healthcare kiosks deployed |
| Scope | 70+ health parameters across the wider solution |
| Device integration | Bluetooth medical devices, optical character recognition (OCR) and NFC |
| Application stack | Flutter (Android and web), Python backend, MongoDB and MySQL |

## Product overview

DhiMed brings connected measurement capture and clinic workflows together in a self-service kiosk. It integrates multiple device inputs with a digital application supporting patient, clinician, telemedicine and clinic workflows.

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

*High-level system overview showing the main application components and integration surfaces.*

## My contribution

- Owned product vision, roadmap and backlog for the clinic management platform.
- Translated patient, clinician and clinic requirements into software workflows.
- Designed and engineered the healthcare kiosks in collaboration with manufacturing partners, taking the product into deployment.
- Integrated Bluetooth medical devices, OCR-based capture and NFC capabilities into the wider solution.
- Led product discovery, release delivery and iterative improvements, balancing client requirements, technical feasibility and operational constraints.
- Delivered the application to multiple clients and helped deploy four healthcare kiosks, including an installation in a primary health centre.

## Project documentation

- [Device integration overview](docs/device-integration.md)
- [Product delivery case study](docs/product-delivery.md)

## Repository scope

This repository documents the commercial DhiMed solution. Proprietary application source code, vendor-specific implementation details and patient information remain confidential.
