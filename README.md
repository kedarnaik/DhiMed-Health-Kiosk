# DhiMed | Healthcare Kiosk

**Commercial healthcare platform · Live client deployments · Connected medical devices**

<p align="center">
  <img src="assets/dhimed-kiosk.png" alt="DhiMed touchscreen healthcare kiosk product image" width="780">
</p>

DhiMed is a commercial healthcare kiosk and clinic management application delivered to multiple clients. Four kiosks were deployed, including in a primary health centre, with a digital application capturing more than 70 health metrics and recording rapid-test information. The Bluetooth-connected smart weighing scale alone captured 50 metrics.

As Director and Product Owner, I owned the product roadmap and worked across software delivery, device integration, collaboration with hardware manufacturers and client deployments.

| Delivery | Summary |
| --- | --- |
| Role | Director and Product Owner; hands-on software and hardware integration delivery |
| Delivery period | April 2023 – December 2024 |
| Deployment | Live commercial application delivered to multiple clients; four healthcare kiosks deployed |
| Health metric coverage | 70+ health metrics across the solution, including 50 captured by the smart scale |
| Capture catalogue | 23 health-parameter labels and 15 rapid-test labels ([view catalogue](docs/captured-parameters.md)) |
| Device integration | Medical-device integrations, Bluetooth, optical character recognition (OCR) and NFC |
| Application stack | Flutter (Android and web), Python backend, MongoDB and MySQL |

## Product overview

DhiMed brings connected measurement capture and clinic workflows together in a self-service kiosk. It integrates multiple device inputs with a digital application supporting patient, clinician, telemedicine and clinic workflows.

## Hardware and software integration

| Device or input | Role in the workflow |
| --- | --- |
| Digital blood pressure monitor | Capture blood pressure measurements |
| Pulse oximeter | Capture oxygen saturation and pulse-related readings |
| Glucometer | Capture blood glucose readings |
| Smart weighing scale | Bluetooth integration capturing 50 weight and body-composition metrics |
| Digital thermometer | Capture body temperature |
| Digital stadiometer | Capture height |
| Haemoglobin analyser | Capture haemoglobin readings |
| ECG device | Electrocardiogram integration |
| NFC tags | Support contactless interaction within the solution |
| Camera and OCR | Capture readings from device displays where applicable |
| Android tablet | Kiosk application tablet |

Bluetooth integration and OCR address different sources of device data. NFC is a separate contactless interaction capability, not a clinical measurement device. The [capture catalogue](docs/captured-parameters.md) documents the health parameters and rapid-test labels recorded by the application.

### High-level solution

```mermaid
flowchart LR
  subgraph D["Connected devices and input"]
    BP["Digital BP monitor"]
    OX["Pulse oximeter"]
    GL["Glucometer"]
    SC["Smart scale - Bluetooth / 50 metrics"]
    TEMP["Digital thermometer"]
    HEIGHT["Digital stadiometer"]
    HB["Haemoglobin analyser"]
    ECG["ECG device"]
    OCR["Camera / OCR reading capture"]
    NFC["NFC tags"]
  end
  subgraph K["Kiosk"]
    UI["Flutter interface / Android tablet"]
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
  TEMP --> CAP
  HEIGHT --> CAP
  HB --> CAP
  ECG --> CAP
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

- [Captured health parameters and rapid tests](docs/captured-parameters.md)
- [Integrated medical devices and application hardware](docs/device-integration.md)
- [Product delivery case study](docs/product-delivery.md)

## Repository scope

This repository documents the commercial DhiMed solution. Proprietary application source code, vendor-specific implementation details and patient information remain confidential.
