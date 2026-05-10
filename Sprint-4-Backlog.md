# Admin End – Sprint 4 Backlog

| ID | Description | Type | Priority | Depends On |
|----|-------------|------|----------|-------------|
| A-01 | Admin login with email and password, returning JWT token (POST /admin/log/login) | F | 1 | - |
| A-02 | Password hashing (bcrypt) before storage for admin accounts | NF | 1 | - |
| A-03 | JWT authentication middleware for all protected admin endpoints | NF | 1 | A-01 |
| A-04 | Admin logout endpoint (POST /admin/log/logout) | F | 2 | A-01 |
| A-05 | Front-end admin login page with validation | NF | 1 | A-01 |
| A-06 | Dashboard – fetch real-time data (GET /admin/data/liveData) and display today’s orders, revenue, online/fault scooters | F | 1 | A-03 |
| A-07 | Dashboard – fetch data overview with date range and granularity (GET /admin/data/overview) and display charts | F | 1 | A-03 |
| A-08 | Front-end dashboard with charts and real-time data refresh | NF | 2 | A-06, A-07 |
| A-09 | Get pricing rules (GET /admin/pricingRule/getRules) | F | 1 | A-03 |
| A-10 | Edit pricing rules (POST /admin/pricingRule/editRules) – price per minute, base price, billing interval | F | 1 | A-03 |
| A-11 | Front-end pricing settings page with form and validation | NF | 2 | A-09, A-10 |
| A-12 | Get package list with pagination and search (GET /admin/packages/getPackageList) | F | 1 | A-03 |
| A-13 | Add new subscription package (POST /admin/packages/addPackage) | F | 1 | A-03 |
| A-14 | Edit subscription package (POST /admin/packages/editPackage) | F | 1 | A-03 |
| A-15 | Delete subscription package (DELETE /admin/packages/deletePackage) | F | 2 | A-03 |
| A-16 | Front-end package management page (list, add, edit, delete) | NF | 2 | A-12, A-13, A-14, A-15 |
| A-17 | Get zone list (operational areas) with pagination (GET /admin/zones/getZoneList) | F | 1 | A-03 |
| A-18 | Add new zone with polygon drawing (POST /admin/zones/addZone) | F | 1 | A-03 |
| A-19 | Get zone details (GET /admin/zones/getZoneDetail) | F | 1 | A-03 |
| A-20 | Edit zone (POST /admin/zones/editZone) | F | 1 | A-03 |
| A-21 | Delete zone (DELETE /admin/zones/deleteZone) | F | 2 | A-03 |
| A-22 | Front-end zone management page with interactive map for polygon drawing | NF | 2 | A-17, A-18, A-19, A-20, A-21 |
| A-23 | Get no-parking zone list with pagination (GET /admin/noParkingZones/getZoneList) | F | 2 | A-03 |
| A-24 | Add no-parking zone with polygon drawing (POST /admin/noParkingZones/addZone) | F | 2 | A-03 |
| A-25 | Edit no-parking zone (POST /admin/noParkingZones/editZone) | F | 2 | A-03 |
| A-26 | Delete no-parking zone (DELETE /admin/noParkingZones/deleteZone) | F | 2 | A-03 |
| A-27 | Front-end no-parking zone management page with map drawing | NF | 3 | A-23, A-24, A-25, A-26 |
| A-28 | Get dispatcher list with pagination and filters (GET /admin/dispatchers/getDispatcherList) | F | 1 | A-03 |
| A-29 | Add new dispatcher (POST /admin/dispatchers/addDispatcher) | F | 1 | A-03 |
| A-30 | Edit dispatcher (POST /admin/dispatchers/editDispatcher) | F | 1 | A-03 |
| A-31 | Delete dispatcher (DELETE /admin/dispatchers/deleteDispatcher) | F | 2 | A-03 |
| A-32 | Front-end dispatcher management page (list, add, edit, delete) with area assignment dropdown | NF | 2 | A-28, A-29, A-30, A-31 |
| A-33 | Get parking point list with pagination (GET /admin/ParkingPoint/getPointList) | F | 2 | A-03 |
| A-34 | Add parking point (POST /admin/ParkingPoint/addPoint) | F | 2 | A-03 |
| A-35 | Edit parking point (POST /admin/ParkingPoint/editPoint) | F | 2 | A-03 |
| A-36 | Delete parking point (DELETE /admin/ParkingPoint/deletePoint) | F | 2 | A-03 |
| A-37 | Front-end parking point management page with map picker for coordinates | NF | 3 | A-33, A-34, A-35, A-36 |