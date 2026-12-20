# Vehicle Booking System

A mobile-first low-code app that replaces the paper vehicle logbook and "ask around for the key" routine at a free-trade-zone company in Malaysia. Staff book a company car on their phone, key holders hand over and take back keys in the app, and every trip records its time, mileage, location and petrol receipts. At the end of the month the CEO signs the usage report inside the app, and it is emailed as a PDF.

Built end-to-end by me during my industrial training (Nov 2026 – Feb 2027): requirements gathering, data design, build, testing and roll-out.

> Source code is kept private because the system belongs to the organisation. This repository is a showcase only. All screenshots use test data.

---

## Tech stack

| Layer | Technology |
|---|---|
| App | Microsoft Power Apps canvas app (responsive: phone, tablet, PC) |
| Data | SharePoint Online lists (10 lists) |
| Automation | Power Automate (3 cloud flows, standard connectors only) |
| Reports | HTML → PDF through OneDrive, emailed with Outlook |
| Language | Power Fx |

## Architecture

```mermaid
flowchart LR
    subgraph Users
        S[Staff<br/>phone]
        K[Key holder<br/>phone / PC]
        A[Admin<br/>PC]
        C[CEO]
    end

    subgraph App[Power Apps canvas app]
        H[Home]
        B[Book: Use now / Book for later]
        T[My trip: start, share location,<br/>receipts, finish]
        KY[Keys: hand out, cancel,<br/>key returned]
        AD[Admin dashboard]
        R[Monthly report + e-signature]
    end

    subgraph SP[SharePoint Online]
        V[(Vehicles)]
        BK[(Bookings)]
        LG[(UsageLog / KeyLog /<br/>TripLocations / TripReceipts)]
        AU[(AuditLog)]
        MR[(MonthlyReports)]
        U[(VehicleBookingUsers)]
    end

    subgraph PA[Power Automate]
        F1[Booking emails]
        F2[Weekly due-date reminders]
        F3[Monthly report PDF]
    end

    S --> H & B & T
    K --> KY
    A --> AD & R
    C --> R
    B --> BK
    T --> LG & V
    KY --> BK & V & AU
    R --> MR
    BK --> F1 --> E[Key holder / staff inbox]
    V --> F2 --> E2[Admin inbox]
    R --> F3 --> P[PDF by email]
```

## How a trip works

```mermaid
flowchart TD
    A([Start]) --> B[/Book in app: car, time, destination/]
    B --> C{Car free at<br/>that time?}
    C -- No --> C2[Show the clash, pick another car or time]
    C -- Yes --> D{Key kept<br/>in vehicle?}
    D -- Yes, security car --> S1[Start using] --> S2[/Stop using: odometer/] --> Z1([End])
    D -- No --> E[Ready for pickup + email to key holder]
    E --> F[Ask key holder face to face]
    F --> G{Key holder<br/>hands over?}
    G -- No --> G2[Cancel with reason, staff emailed] --> Z2([End: cancelled])
    G -- Yes --> H[Hand over key: trip starts, location saved]
    H --> I[Use the car: share location, add receipts]
    I --> J[/Finish trip: odometer, petrol, time in/]
    J --> K[Key returned: key holder confirms]
    K --> Z3([End: completed])
```

## Features

### Staff
- **Use now** or **Book for later** (up to 30 days ahead, max 3 days per trip)
  - Clash check with a 15-minute gap between bookings of the same car
  - Cars with a restricted list (CEO / Chairman cars) only shown to allowed people
- **My trip**: live countdown, "Need more time", **Share location now**, petrol receipt photos, Finish trip with odometer
- **My trips**: Current and History tabs with colour-coded status (Ready for pickup, In use, Overdue, Completed)

### Key holder
- **Keys tab**: Hand out (with "start time passed" warning), Keys out (overdue in red), **Key returned**
- **Cancel with a reason**: the requester is emailed the reason and it is stored in the audit log
- Security vehicles keep the key in the car: officers just tap **Start using / Stop using**, 24/7

### Admin
- Dashboard tiles: overdue trips, vehicles in use, not picked up, keys to check
- Vehicles out now with last shared location and a map link
- Road tax, insurance and service dates due soon
- **Monthly report**: trips, km and petrol per vehicle and per trip, sent to the CEO for signing

### CEO
- Sees a "report waiting for your signature" banner on Home
- Signs with a finger or mouse (Pen input). The signed report is emailed as an A4 PDF with the signature

### Quality and design
- Responsive layout: bottom navigation on phones, pill menu on laptops, tested from 320 px wide
- Roles worked out automatically: anyone not listed is Staff, key holders come from the Vehicles list
- Sensitive lists locked with unique SharePoint permissions, so nobody can make themselves Admin or fake a signature
- Duplicate-safe booking emails (only on a new booking, not on later edits)

## Screenshots

| | |
|---|---|
| ![Home](screenshots/01-home.png) | ![My trips](screenshots/02-my-trips.png) |
| Home: available cars, Use now / Book for later | My trips |
| ![Keys](screenshots/03-keys-hand-out.png) | ![Admin](screenshots/04-admin.png) |
| Keys: hand over or cancel | Admin dashboard |

## Documentation
- [SharePoint lists and permissions](docs/sharepoint-lists.md)
- [Power Automate flows](docs/power-automate-flows.md)

## What I learned
- Fitting a system to how people already work: staff still ask for the key face to face, and the app records it instead of adding an approval step
- Responsive canvas-app layout that holds up on any phone, tablet or laptop
- Role-based access without extra licences: SharePoint unique permissions plus role checks in Power Fx
- Power Automate patterns: HTML to PDF through OneDrive, avoiding duplicate emails from "created or modified" triggers
- Replacing a paper sign-off with an in-app e-signature

## Author
**Sairul Ali bin Saiful** · IT student, Universiti Poly-Tech Malaysia (UPTM)
