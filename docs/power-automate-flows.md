# Power Automate flows

All flows use standard connectors only (SharePoint, Office 365 Outlook, OneDrive for Business), so no premium licence is needed.

## 1. VB - Booking emails
**Trigger:** SharePoint, *When an item is created or modified* on `Bookings`.

**Switch on** `Status`:

| Case | Condition | Email |
|---|---|---|
| Approved | `ApprovedBy` is empty **and** `Created = Modified` (new booking only) | To the key holder: who booked, car, time, destination, purpose. "Hand over the key in the app (Keys → Hand out)". Admins in CC |
| Cancelled | — | To the requester, with the key holder's reason |

The `Created = Modified` check stops duplicate emails when a booking row is edited later:

```
equals(triggerOutputs()?['body/Created'], triggerOutputs()?['body/Modified'])  is equal to  true
```

Times are shown in Malaysia time:

```
convertFromUtc(triggerOutputs()?['body/StartDT'], 'Singapore Standard Time', 'ddd d MMM yyyy, h:mm tt')
```

## 2. VB - Weekly vehicle reminders
**Trigger:** Recurrence, every Monday 8:30 AM (Malaysia time).

Reads `Vehicles` and emails a reminder listing the cars whose road tax, insurance or service date is due soon.

## 3. VBMonthlyReportPDF
**Trigger:** Power Apps (V2), one text input `Report` holding JSON from the app:

```
VBMonthlyReportPDF.Run(JSON({Key, Label, Generated, Trips, Km, Petrol,
    Rows: ForAll(colRep, {...}), Vehicles: ForAll(colRepSum, {...})}))
```

**Steps:**
1. `Compose R`: `json(triggerBody()?['text'])`
2. **Get items** `MonthlyReports` where `Title eq '<yyyy-mm>'` → `Sig = first(...)`, giving the CEO signature (`SignatureData`, a PNG data URI) and the signed date.
3. **Select** `VehRows` and `Rows` → HTML table rows (text mode).
4. **Compose HTML**: an A4 report with a summary, a table per vehicle, all trips, and a "CEO approval" block with the signature image.
5. **OneDrive, Create file** `/VehicleReports/<yyyy-mm>.html`
6. **OneDrive, Convert file** → PDF
7. **Send an email (V2)** to `x-ms-user-email` (the person who tapped "Email PDF"), with the PDF attached.

Only flows started from Power Apps (this one) need to be added to the app (Data → Power Automate). The other two run by themselves.
