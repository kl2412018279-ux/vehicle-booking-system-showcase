# SharePoint lists

The app uses one SharePoint Online site with the lists below. "Written by app" columns are filled in by Power Apps, so nobody types them by hand.

## Vehicles
One row per vehicle.

| Column | Type | Notes |
|---|---|---|
| Title | Text | Registration number, e.g. `VKD2385` |
| Model, VehicleType, FuelType, Seats | Text / Number | Shown in the vehicle picker |
| PrimaryDept | Text | Owning department (label only) |
| Status | Choice | `Available` or out of service |
| ApproverName, ApproverEmails | Text | **Assigned** key holder(s), `;`-separated. Set by Admin |
| AllowedEmails | Text | Optional. If filled, only these people can book (e.g. CEO and Chairman cars) |
| KeyMode | Choice | `Key holder` or `In vehicle` (security vehicles: key stays in the car, 24/7) |
| KeyStatus | Choice | `With key holder`, `Out`, `In vehicle`. Written by app |
| KeyHolderName, KeyHolderEmail | Text | Person who has **borrowed** the key right now. Written by app, cleared on return |
| CurrentBookingNo, KeyOutAt, KeyDueBack | Text / Date | Current trip. Written by app |
| Odometer | Number | Updated at Finish trip |
| LastLat, LastLon, LastLocationAt | Number / Date | Last shared location |
| RoadTaxExpiry, InsuranceExpiry, NextServiceDate | Date | Drive the "Due soon" card and the weekly reminder email |

## Bookings
One row per trip.

`Title` (booking number `VByymmddhhmmss`), `VehicleReg`, `VehicleModel`, `RequestedBy`, `RequestedByEmail`, `Department`, `Driver`, `Contact`, `Passengers`, `VisitorFrom`, `Purpose`, `Destination`, `StartDT`, `EndDT`, `Status` (`Approved`, `In Progress`, `Completed`, `Cancelled`), `ApprovedDate`, `KeyOutAt`, `TripStartAt`, `TripEndAt`, `KeyInAt`, `VerifiedBy`, `VerifiedDate`, `CancelReason`.

## Trip detail lists
| List | Columns | Purpose |
|---|---|---|
| UsageLog | Title, VehicleReg, DriverName, ActualOut, ActualIn, OdoOut, OdoIn, Distance, FuelIn, ConditionIn | Replaces the paper vehicle logbook |
| KeyLog | Title, VehicleReg, Action, ActionAt, PersonName, PersonEmail, ExpectedBack, VerifiedByName | Every key handover and return |
| TripLocations | Title, VehicleReg, Lat, Lon, RecordedAt, RecordedByEmail, Source | Location snapshots: trip start, "Share location now", trip end |
| TripReceipts | Title (booking no), VehicleReg, type, amount (optional), photo attachment | Petrol and other receipts, summed in the monthly report |
| AuditLog | Title, BookingNo, VehicleReg, ActorName, ActorEmail, OldStatus, NewStatus, Details, ActionAt | Who changed what, including cancel reasons |

## Admin lists
| List | Columns | Purpose |
|---|---|---|
| VehicleBookingUsers | Title, Email, Role (Choice: `Admin`, `Key Holder`), Department | Only special roles. Everyone else is Staff automatically |
| MonthlyReports | Title (`yyyy-mm`), MonthStart, Trips, Km, Petrol, PreparedBy, PreparedEmail, PreparedAt, Status (`Waiting CEO`, `Signed`), SignedBy, SignedAt, CEOSignature (Image), SignatureData (multi-line text) | Monthly report and the CEO's e-signature |

## Permissions
- All staff are site **Members** (Edit), because the app saves with each user's own login.
- `VehicleBookingUsers`, `MonthlyReports`, `Settings` and `Departments` have **unique permissions**: Members get **Read**. Only Admins and the CEO get **Edit** on `MonthlyReports`. Nobody can make themselves Admin or fake a signature.
- SharePoint version history records every change on the other lists.
- Planned: move all writes into flows so staff only need Read on every list.
