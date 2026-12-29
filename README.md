# Inventory Management System

A browser-based inventory and shop-management application with product catalog management, a point-of-sale workflow, order history, printable invoices, sales analytics, and a simple loan register.

## Features

- **Inventory:** create, view, edit and delete products; track SKU, price, quantity, category, brand and image URL.
- **Point of sale:** search products, build a cart, check stock and submit a cash order. The server calculates totals from stored product prices and deducts stock.
- **Orders and invoices:** browse saved orders, retrieve an individual order and print an invoice.
- **Analytics:** view revenue, order and product totals, top-selling products, a seven-day sales trend, category distribution and active-loan totals.
- **Loan register:** create loans, list loans and update loan records/status.
- **Responsive interface:** plain HTML, CSS and JavaScript with a mobile navigation layout.

## Technology

- Node.js and Express 5
- MongoDB with Mongoose 8
- Vanilla HTML, CSS and JavaScript
- Chart.js (loaded by the browser UI)
- dotenv for environment configuration

The repository does not include a frontend framework or a build step.

## Requirements

- Node.js (use a currently supported release)
- npm
- A reachable MongoDB instance

## Run locally

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/Jatinjain1802/Inventory-Management-System.git
   cd Inventory-Management-System
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Create a root-level `.env` file:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/inventory_db
   PORT=3000
   ```

   Set `MONGO_URI` to the connection string for your own MongoDB deployment. Do not commit real credentials.

4. Start the server:

   ```bash
   node server.js
   ```

5. Open [http://localhost:3000](http://localhost:3000).

The server connects to MongoDB when it starts and serves the static application from `public/`. The package manifest defines no `start` or build script; the command above is the verified launch command.

## Project layout

```
.
├── public/
│   ├── index.html    # Inventory, POS, orders, loans and analytics views
│   ├── script.js     # Browser-side API calls and interface behavior
│   └── style.css     # Layout, responsive styles and invoice print styles
├── server.js         # Express server, Mongoose models and API routes
├── package.json      # Runtime dependencies
└── README.md
```

## HTTP API

All endpoints are served by the same Express application.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/products` | List products |
| GET | `/api/products/:id` | Retrieve one product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |
| GET | `/api/orders` | List orders |
| GET | `/api/orders/:id` | Retrieve one order |
| POST | `/api/orders` | Create an order and deduct stock |
| GET | `/api/analytics` | Retrieve sales, product and loan aggregates |
| GET | `/api/loans` | List loans |
| POST | `/api/loans` | Create a loan |
| PUT | `/api/loans/:id` | Update a loan |

Order creation expects an `items` array containing `product_id` and `quantity`; optional fields include `customer_name` and `payment_method`. The current browser checkout defaults the payment method to cash.

## Data model overview

- **Product:** name, required unique SKU, price, description, image URL, quantity, category and brand.
- **Order:** customer name, line items, total price, status, payment method and creation date.
- **Loan:** borrower name, amount, interest rate, duration, status and creation date.

## Important implementation and security notes

- The application currently has no authentication or authorization middleware. Do not expose it to an untrusted network or use it for sensitive business data without adding appropriate access controls.
- The order handler checks stock and then updates products in separate database operations; it does not use a MongoDB transaction. Concurrent checkouts may therefore require stronger consistency controls before production use.
- Product and loan write routes accept request-body fields directly. Validate and authorize inputs before production deployment.
- Configure MongoDB access and network rules securely, keep `.env` out of version control, and use HTTPS behind an appropriately configured deployment proxy.
- The analytics endpoint includes loan aggregates as well as sales metrics.

## Scripts and testing

The current `package.json` defines only a placeholder `test` script that exits with an error. There are no declared `start`, build, lint or automated test scripts. Run the application with `node server.js`; validate changes with a test suite before relying on the system.

## License

The package manifest declares `ISC`, while the earlier README referred to an MIT license. No root-level license file was verified during this review. Check the repository's intended license before redistribution; this README does not make a new licensing grant.
