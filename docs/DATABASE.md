# Database Design

Database: PostgreSQL (Supabase)

Extensions:

- pgvector
- uuid-ossp

## Core

- users
- organizations
- subscriptions

## Financial

- transactions
- transaction_categories
- budgets
- financial_goals
- financial_insights

## Business

- products
- product_categories
- inventory_movements
- stock_alerts
- customers
- customer_notes

## Orders

- orders
- order_items
- order_status_history
- shipments

## Invoices

- invoices
- invoice_items
- invoice_payments

## Marketing

- broadcasts
- broadcast_recipients
- message_templates

## AI

- ai_requests
- ai_insights

## Vector Search

Table: embeddings
Columns:

- entity_type
- entity_id
- embedding vector
- created_at
