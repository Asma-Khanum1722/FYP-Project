# GreenRoute — Real-Time Web-Based Bus Tracking System

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB%20%2B%20Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet.js-199900?style=flat-square&logo=leaflet&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

![Fleet](https://img.shields.io/badge/e--buses%20in%20scope-33-2E7D32?style=flat-square)
![Roles](https://img.shields.io/badge/user%20roles-3-2F4A6B?style=flat-square)
![GPS](https://img.shields.io/badge/GPS%20interval-5%20s-6A4C93?style=flat-square)
![Alert](https://img.shields.io/badge/arrival%20alert-%3C%20500%20m-2E7D32?style=flat-square)
![Status](https://img.shields.io/badge/status-final%20submission-2F4A6B?style=flat-square)

Live bus locations, route details and arrival times for Sargodha's electric bus
service — in the browser, with nothing to install.

Passengers open a map and see where the bus is right now. Drivers start a trip with
one tap and their phone becomes the tracker. Administrators manage the fleet from a
dashboard instead of phone calls.

Built as the BS Computer Science Final Year Project (Fall 2022 – 2026) at the
Department of Computer Science, University of Sargodha.

🌐 [Live web app](https://greenroutesargodhapk.vercel.app/) · 💻 [Application source code](https://github.com/Asma-Khanum1722/greenroute-webapp)

> **About this repository.** This repo holds the project's **documentation and
> design artefacts** — proposal, SRS, SDS, architecture diagrams, weekly reports and
> the final presentation. The working application lives in a separate repository:
> [`greenroute-webapp`](https://github.com/Asma-Khanum1722/greenroute-webapp).

---

## The problem

Public transport in Sargodha is a blind spot. Passengers have no idea where the bus
is, so they wait at the stop and hope.

- **Uncertainty** — no visibility of bus locations, so waiting is anxious guesswork.
- **Lost time** — students lose an estimated 15–20 minutes a day at stops.
- **Manual management** — administration tracks drivers by phone call.
- **Little local precedent** — GPS bus tracking is well studied internationally, but
  adoption in Pakistan's public and institutional transport has been limited.

GreenRoute replaces that gap with real-time digital tracking built for the 33
E-Buses launched in Sargodha under the Chief Minister's initiative.

---

## What makes it different

Three decisions shaped the system, and each one came from a constraint rather than a
preference.

**The driver's phone is the tracker.** No dedicated GPS hardware is needed. A driver
signs in, taps *Start Trip*, and the phone streams its position. That keeps the cost
of onboarding a bus close to zero and lets the system scale from 33 buses to many
more without code changes.

**No maps bill.** The design originally targeted Google Maps. The final system uses
**Leaflet.js with OpenStreetMap** tiles, which removes per-load API costs entirely —
a real constraint for a university project and a public service. ETA is computed
in-house instead of through a paid routing API.

**Serverless real-time sync.** Firebase Realtime Database sits at the centre.
Drivers write a position; every connected passenger and admin receives it through a
listener, with no server-side connection management and no page refresh.

---

## Roles

| Role | What they do | Interface |
|---|---|---|
| **Passenger** | View live bus positions, routes, stops and ETA; search buses and routes; get arrival alerts | Mobile-first live map |
| **Driver** | Start and stop a trip, broadcast GPS with one tap | Lightweight tracking screen |
| **Admin** | Add, edit and remove buses and routes; monitor active buses and drivers; review activity logs | Desktop dashboard |

Access is enforced with **role-based access control (RBAC)** on top of Firebase
Authentication — passengers cannot reach driver or admin features.

---

## Features

- Live bus markers on an interactive map, moving without a page refresh
- Bus number, route, stops and **estimated time of arrival**
- Search for a specific bus or route, with start/end points and major stops
- One-tap trip start/stop for drivers; tracking stops automatically when the trip ends
- Proximity notification when a bus is within **500 m** of a stop
- Admin dashboard for fleet and route management and system activity logs
- Client-side smoothing so markers glide between GPS updates
- "Last updated" timestamps so users know when data is stale
- Responsive PWA — one codebase for phone, tablet and desktop
- Automatic session timeout for inactive users
- AI chat assistant for commuter questions about schedules (Gemini)

---

## Architecture

```
   Driver phone                Firebase                    Passenger / Admin
  ──────────────          ──────────────────          ──────────────────────
   GPS every 5 s   ─────▶   Realtime Database   ─────▶   live listener
   sanitise (null/          /buses/{id}                   smooth + interpolate
   zero check)              /locations/{bus_id}           recompute ETA
                                   │                      redraw marker
                            Authentication  ◀──── login, role check (RBAC)
```

Trip lifecycle, as designed in the sequence diagram:

```
   Start Trip ──▶ validate session token (role: DRIVER)
              ──▶ fetch assigned route and stops
              ──▶ bus status = ACTIVE
        loop every 5 s
              ──▶ read GPS ─▶ sanitise ─▶ write {lat, lng, timestamp}
              ──▶ listeners fire ─▶ passengers update map and ETA
              ──▶ distance < 500 m ─▶ "Bus arriving soon" alert
   Stop Trip  ──▶ bus status = IDLE ─▶ removed from live map ─▶ trip summary
```

The design follows three strategies, each documented with its trade-offs in the SDS:

| Strategy | Why | Trade-off accepted |
|---|---|---|
| Serverless real-time data architecture | Firebase handles concurrency and broadcast | Vendor lock-in; usage cost at high update rates |
| Modular, tiered structure (Admin / Driver / Passenger) | Separation of concerns, easier extension | Three interfaces to test and maintain |
| Progressive Web App client | Installable, app-like, no app store | Limited native device access |

<p align="center">
  <img src="Updated%20Diagrams/System%20Level%20Architecture.jpeg" alt="System level architecture" width="85%">
</p>

---

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Framer Motion |
| State | Zustand, TanStack Query |
| Maps | Leaflet.js, React-Leaflet, OpenStreetMap tiles |
| Backend | Firebase Realtime Database, Firebase Authentication, Cloud Firestore |
| AI assistant | Gemini API |
| Delivery | Progressive Web App, hosted on Vercel |
| Tooling | Visual Studio Code, PlantUML, draw.io |

---

## Scope

| In scope | Out of scope |
|---|---|
| Live tracking for the Sargodha E-Bus fleet | Digital ticketing and payment integration |
| Responsive PWA on desktop and mobile browsers | Native Android / iOS applications |
| Role-based access for passenger, driver and admin | Offline operation — needs live internet and GPS |
| Route, stop and ETA information | AI-based route optimisation and traffic prediction |
| Arrival and delay notifications | Private, intercity or non-government transport |

---

## Requirements at a glance

The full specification is in the SRS. In summary:

**Functional** — user registration and email/password login; real-time bus map;
bus details (number, route, ETA); driver trip start/stop and GPS sharing; admin
bus and route CRUD; admin monitoring dashboard; search; full route information;
live movement without refresh; responsive layout; access restriction by role;
system activity logging.

**Non-functional**

| Area | Requirement |
|---|---|
| Performance | Minimal lag between GPS transmission and display; multiple concurrent users without degradation |
| Safety | Updates resume automatically after network or GPS failure; tracking stops when a trip ends; the interface must not distract the driver; backup and recovery in place |
| Security | HTTPS everywhere; Firebase Authentication; admin-only bus and route management; sensitive driver and route data never exposed in the UI; inactive sessions logged out |
| Documentation | In-app help, tooltips and FAQ; no separate manual needed |

---

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| GPS inaccuracy or signal loss | Frequent updates, smoothing, last-updated timestamps |
| Unstable internet | Automatic resync when the connection returns |
| Free-tier limits (Firebase, OpenStreetMap) | Send updates only when position meaningfully changes; avoid unnecessary requests |
| Real-time sync delay | Firebase real-time listeners |
| Data breach | HTTPS, Firebase Authentication, RBAC |
| Scalability | Serverless cloud backend |
| Driver battery drain | Lightweight tracking logic; GPS stops when the trip ends |
| Data loss or system failure | Backup and recovery in the cloud database |

---

## Quick start

The application code is in its own repository.

```bash
git clone https://github.com/Asma-Khanum1722/greenroute-webapp.git
cd greenroute-webapp
npm install
```

Create a `.env` file in the project root:

```ini
VITE_FIREBASE_API_KEY="your_firebase_api_key"
VITE_FIREBASE_AUTH_DOMAIN="your_firebase_auth_domain"
VITE_FIREBASE_DATABASE_URL="your_firebase_database_url"
VITE_FIREBASE_PROJECT_ID="your_firebase_project_id"
VITE_FIREBASE_STORAGE_BUCKET="your_firebase_storage_bucket"
VITE_FIREBASE_MESSAGING_SENDER_ID="your_firebase_messaging_sender_id"
VITE_FIREBASE_APP_ID="your_firebase_app_id"
VITE_GEMINI_API_KEY="your_gemini_api_key"
```

```bash
npm run dev
```

Requires Node.js 18 or higher. Never commit `.env` — it holds your API keys.

---

## Repository layout

```
FYP-Project/
├── Project-Proposal/              Proposal, including the supervisor-reviewed copy
├── SRS-Document/                  Software Requirements Specification (approved)
├── SRS Document (Version-2.0).docx
├── SDS-Document (Version 1.0)/    Design document and diagram set, v1
├── SDS-Document (Version 2.0)/    Approved design document and diagram set, v2
├── SDS-Document (Version 3.0).doc
├── Updated Diagrams/              Final architecture, data model and class diagrams
├── Weekly-Reports/                Weekly progress reports 1–3
├── GreenRoute Final Documentation.doc    Consolidated proposal + SRS + SDS
└── FYP Presentation (GreenRoute).pptx    Final defence slides
```

---

## Documentation

| Document | Covers |
|---|---|
| [Final Documentation](GreenRoute%20Final%20Documentation.doc) | Proposal, SRS and SDS consolidated in one document |
| [Project Proposal](Project-Proposal/Project%20Proposal%20%28Reviewed%20By%20Supervisor%29.pdf) | Background, methodology, scope, high-level plan |
| [SRS (approved)](SRS-Document/SRS%20Document%20%28Approved%20By%20Supervisor%29.pdf) | Functional and non-functional requirements, interfaces, constraints |
| [SDS v2.0 (approved)](SDS-Document%20%28Version%202.0%29/SDS%20Document%20-%20Version%202.0%20%28Approved%29.pdf) | Architecture, design strategies, detailed design |
| [Presentation](FYP%20Presentation%20%28GreenRoute%29.pptx) | Final project defence slides |
| [Weekly Reports](Weekly-Reports/) | Progress reports through the project |

### Design diagrams

| Diagram | File |
|---|---|
| System-level architecture | [`System Level Architecture.jpeg`](Updated%20Diagrams/System%20Level%20Architecture.jpeg) |
| Module-level architecture | [`Module Level Architecture.jpeg`](Updated%20Diagrams/Module%20Level%20Architecture.jpeg) |
| Sub-module architecture | [`Sub-Module Level Architecture.jpeg`](Updated%20Diagrams/Sub-Module%20Level%20Architecture.jpeg) |
| Class diagram | [`Class Diagram V2.jpg.jpeg`](Updated%20Diagrams/Class%20Diagram%20V2.jpg.jpeg) |
| Physical data model (Firebase NoSQL) | [`Physical Data Model.png`](Updated%20Diagrams/Physical%20Data%20Model.png) |
| Sequence, state transition, DFD level 0 | [SDS v2 diagrams](SDS-Document%20%28Version%202.0%29/SDS%20Document%20Diagrams%20%28Version%202.0%29/) |

---

## Engineering notes

**Google Maps to Leaflet and OpenStreetMap.** Paid map APIs scale their cost with
usage — a poor fit for a university project and a public service. The mapping layer
moved to open-source Leaflet with OSM tiles, removing the cost while keeping
smooth interaction on desktop and mobile.

**ETA without a routing API.** Without a paid directions service, straight-line
distance badly underestimates road time. ETA is computed from the Haversine
(great-circle) distance between the bus and the selected stop, multiplied by a
1.35 urban-tortuosity factor to approximate road distance, then divided by an
assumed average electric-bus city speed of 25 km/h.

**Creating drivers without logging the admin out.** Firebase client authentication
signs out the current user when a new account is created. Admins register drivers
through a temporary secondary Firebase app instance, so the admin's own session is
never interrupted.

**Smooth markers from sparse data.** GPS updates arrive every few seconds. Passenger
clients interpolate between them so buses glide rather than jump, and display a
last-updated time when signal degrades.

---

## Known limitations

- **Needs connectivity.** There is no offline mode; drivers must keep GPS and mobile
  data on, and passengers need internet access.
- **GPS accuracy varies** with signal strength and device quality.
- **Free-tier ceilings.** Firebase and OpenStreetMap usage limits could interrupt
  service at larger scale.
- **ETA is an estimate.** It uses a fixed tortuosity factor and average speed, not
  live traffic.
- **English only.** The interface has no Urdu or other language support yet.
- **Vendor lock-in.** The design is centred on Firebase, and a NoSQL model makes
  relational queries (e.g. all buses near a stop) harder.

---

## Future scope

- AI-based delay prediction and schedule optimisation from historical route data
- Smart ticketing with QR / NFC digital payments, as a separate module
- Offline-capable native Android and iOS applications
- Urdu and multi-language interface through i18n resource files
- Driver analytics in the admin dashboard

---

## Team

| Name | Role |
|---|---|
| **Asma Khanum** | Team Lead |
| **Mahnoor Paracha** | Team Member |
| **Wajeeha Safdar** | Team Member |

**Project Manager:** Prof. Dr. Muhammad Ilyas
**Supervisor:** Dr. Hussam Ali
**Project ID:** BSCS-AWM-153435-2025
**Program:** BS Computer Science, Session Fall 2022 – 2026
**Institution:** Department of Computer Science, University of Sargodha, Pakistan

---

## References

- Patel et al. (2017). *Real-time bus tracking system.* IRJET, 4(3), 743–746.
- Gharge et al. (2016). *Real-time bus monitoring system using GPS.* IJSR, 5(5), 918–921.
- [Firebase Realtime Database](https://firebase.google.com/docs/database) · [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Leaflet.js](https://leafletjs.com) · [OpenStreetMap](https://www.openstreetmap.org)
- [React](https://react.dev) · [Vite](https://vitejs.dev) · [Zustand](https://zustand-demo.pmnd.rs)

---

## License

Developed as a BSCS Final Year Project for the Department of Computer Science,
University of Sargodha. All rights reserved.
