# Janrajya Agro — E-Commerce & Company Management Platform

A runnable full-stack demo for Janrajya Agro Farmer Producer Company Pvt. Ltd.

## Included
- Responsive public storefront
- Product search/category filter
- Cart and checkout
- Customer registration/login with JWT
- Orders and order history
- Admin dashboard
- Product management
- Inventory stock validation
- Employee management
- Attendance
- Salary calculation and payment-record workflow
- Sales/order statistics
- SQLite database

## Run on Windows
1. Install Node.js 18+.
2. Open this folder in Cursor/VS Code.
3. Run `npm install`.
4. Run `npm start`.
5. Open `http://localhost:3000`.

## Demo admin
Email: `admin@janrajyaagro.in`
Password: `Admin@123`

Change the JWT secret and admin password before real deployment.

## Notes
This version uses SQLite for easy local setup. For production, move to a managed database and connect a compliant payment provider/UPI business integration. Never store UPI PINs, OTPs, card CVVs, or banking passwords.
