# User End – Sprint 3 Backlog

| ID | Description | Type | Priority | Depends On |
|----|-------------|------|----------|------------|
| U-32 | User reports scooter fault with scooter ID, description, and photo upload (POST /fault) | F | 1 | U-03, U-10 |
| U-33 | Fault report history page – view all submitted reports with status (processing/completed) | F | 2 | U-03, U-32 |
| U-34 | Subscription plan purchase – select monthly/yearly package and pay via wallet | F | 1 | U-03, U-19, U-23 |
| U-35 | Wallet balance display and recharge functionality (top-up amount) | F | 1 | U-03, U-19 |
| U-36 | Transaction history – view detailed billing records (recharge, ride costs, package purchases) | F | 1 | U-03, U-20 |
| U-37 | Front-end fault reporting UI with image capture/upload | NF | 2 | U-32 |
| U-38 | Front-end fault history list with status badges | NF | 2 | U-33 |
| U-39 | Front-end subscription store page with plan selection and checkout | NF | 2 | U-34 |
| U-40 | Front-end wallet page with balance, recharge button, and transaction list | NF | 2 | U-35, U-36 |

# Dispatcher End – Sprint 3 Backlog

| ID | Description | Type | Priority | Depends On |
|----|-------------|------|----------|------------|
| D-16 | Dispatcher map view – display all scooters with markers indicating no-parking zone violations | F | 1 | D-07, D-08 |
| D-17 | Scooter detail popup on map – show scooter ID, battery level, status (idle/faulty/dispatched) | F | 2 | D-16 |
| D-18 | QR code scan to unlock scooter for relocation (single scooter operation) | F | 1 | D-09, D-11 |
| D-19 | Batch mode – continuous unlock/lock of multiple scooters without page reload | NF | 2 | D-18 |
| D-20 | Dispatch history page – list all dispatch operations (ongoing and completed tasks) | F | 1 | D-11, D-13 |
| D-21 | Complete lock operation from history page for scooters that were not properly locked | F | 1 | D-20, D-13 |
| D-22 | Front-end dispatch dashboard update – integrate map with violation highlighting and quick actions | NF | 2 | D-16, D-17, D-18 |
| D-23 | Front-end batch operation panel for dispatchers | NF | 3 | D-19 |
| D-24 | Front-end dispatch history list with status filters and manual lock completion button | NF | 2 | D-20, D-21 |