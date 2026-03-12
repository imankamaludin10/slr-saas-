# API Documentation

Base URL: `/api/v1`

## Auth

- POST /auth/register
- POST /auth/login
- POST /auth/logout

## Transactions

- GET /transactions
- POST /transactions
- PUT /transactions/{id}
- DELETE /transactions/{id}

## Products

- GET /products
- POST /products
- PUT /products/{id}

## Orders

- GET /orders
- POST /orders
- PUT /orders/{id}/status

## Customers

- GET /customers
- POST /customers
- PUT /customers/{id}

## Invoices

- POST /invoices
- GET /invoices/{id}

## Marketing

- POST /broadcast
- POST /broadcast/send

## AI

- POST /ai/financial-insight
- POST /ai/product-description

## Search

- POST /search (uses pgvector similarity search)
