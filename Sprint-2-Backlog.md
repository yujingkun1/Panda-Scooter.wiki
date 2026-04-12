## Sprint 2 Backlog

| ID   | Description | Type | Priority | Depends On | Status |
|------|-------------|------|----------|------------|--------|
| U-16 | User logout endpoint (`POST /user/logout`) | F | 2 | U-03 | To do |
| U-17 | User account deletion with password and verification code (`DELETE /user/delete`) | F | 1 | U-03, U-01 | To do |
| U-18 | Forgot password reset with verification code and new password (`POST /user/password`) | F | 1 | U-01 | To do |
| U-19 | Query user wallet balance and active packages (`GET /user/wallet`) | F | 1 | U-03 | To do |
| U-20 | Query all bills (`GET /user/bills`) | F | 2 | U-03 | To do |
| U-21 | Recharge wallet (`POST /user/bill` with `type=2`) | F | 2 | U-03, U-19 | To do |
| U-22 | Purchase subscription package (`POST /user/bill` with `type=4`) | F | 2 | U-03, U-25, U-19 | To do |
| U-23 | Query all available subscription packages (`GET /subscription`) | F | 1 | U-03 | To do |
| U-24 | Query ride history (`GET /ride-history`) | F | 1 | U-03 | To do |
| U-25 | Pay unpaid order (`POST /unpaid-order`) | F | 2 | U-03, U-24, U-19 | To do |
| U-26 | Query personal info (`GET /user/info`) | F | 1 | U-03 | To do |
| U-27 | Report scooter fault with image and description (`POST /fault`) | F | 2 | U-03, U-10 | To do |
| U-28 | Query fault reports history (`GET /faults`) | F | 3 | U-03 | To do |
| U-29 | Front-end pages for wallet, bills, history, personal info, and packages | NF | 2 | U-19, U-20, U-24, U-26, U-23 | To do |
| U-30 | Front-end forgot password and account deletion flows | NF | 2 | U-18, U-17 | To do |
| U-31 | Camera integration for fault reporting image upload | NF | 3 | U-27 | To do |