# Phase 2 — Field List

## Data Fields
| Field | Why Needed | Notes / Uncertainty |Table|
|---|---|---|---|
| CustomerID | Unique identifier for each customer | PK — surrogate, auto-assign | Customer |
| LastName | Who placed the rental | Part of split from FullName | Customer |
| Phone | Contact customer about overdue bikes | VARCHAR — not INT | Phone (pull out into it's own table) |
| HourlyRate | Calculate rental charges | Property of the bike, not the rental | Rate (Rental will need it's own table) |
| BikeID (on Rental) | Link rental to which bike | FK reference → Bikes table | Rental |

## Calculated Fields (do NOT store)
| Field | Derivation |
|---|---|
| TotalCharge | EndDateTime − StartDateTime in hours × HourlyRate |

