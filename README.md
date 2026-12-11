# POS Frontend

Angular client for a point-of-sale system: browse the product catalog, build an order by search or barcode scan, save it, and review every saved order with its items and total.

Built with **Angular 14** and **TypeScript**, talking to a Spring Boot REST API.

## Tech stack

- Angular 14, TypeScript 4.7
- RxJS, Angular Router, Angular Forms
- Angular HttpClient against the POS backend

## Pages

- **Products** — the full catalog, searchable, with price and image
- **New Order** — search or scan a barcode, add items to the cart, see the running total, save the order
- **Orders** — every saved order on the left; pick one and its line items, quantities and total appear on the right

## Project structure

```
src/app/
  models/            product.ts, order.ts - the data types
  services/          api.service.ts - every HTTP call to the backend
  products/          product catalog page
  new-order/         cart and save-order page
  orders/            saved orders with their items
  app.component      shell and navigation bar
```

## Run locally

Requirements: Node.js 16+, and the backend running on `http://localhost:8080`.

```bash
npm install
ng serve
```

Open `http://localhost:4200`.

The API base URL is set in `src/app/services/api.service.ts`; change it there if your backend runs on another port.

## Backend

https://github.com/Aboleila-Engineer/pos

## Author

Saad Fakry Saad Ahmed — [GitHub](https://github.com/Aboleila-Engineer)
