# Phase 2 — Field List

## Data Fields
| Field | Why Needed | Notes / Uncertainty |
|---|---|---|
| CustomerID | Unique identifier for each customer | PK — surrogate, auto-assign |
| LastName | Who placed the rental | Part of split from FullName |
| Phone | Contact customer about overdue bikes | VARCHAR — not INT |
| HourlyRate | Calculate rental charges | Property of the bike, not the rental |
| BikeID (on Rental) | Link rental to which bike | FK reference → Bikes table |

## Calculated Fields (do NOT store)
| Field | Derivation |
|---|---|
| TotalCharge | EndDateTime − StartDateTime in hours × HourlyRate |

