# TradePilot Automation Suite

**Production-Grade B2B Export Trade Automation Platform**

A comprehensive, enterprise-ready web application for textile and commodity trading businesses, featuring AI-powered buyer communication, deal automation, supplier coordination, accounting, and HR control.

## 🎯 Core Features

### 1. **Overseas Buyer AI Sales Agent**
- Continuous follow-up messaging through configurable channels (Email, WhatsApp)
- Intelligent context-aware reply generation using Claude Haiku
- Deal stage detection: Lead → Inquiry → Negotiation → Objection → Ready to Close → Closed
- Automatic objection handling (price, quality, delivery, MOQ, trust, payment terms)
- Personalized messaging based on buyer history, country, and preferences
- Human-in-the-loop approval for exceptional discounts or risky commitments

### 2. **Deal Lock & Supplier Order Automation**
- Automatic conversion of confirmed buyer orders into structured records
- Supplier purchase order generation with approval workflows
- Invoice/Proforma invoice drafting
- Margin tracking between buyer price and supplier cost
- Approval checkpoints for threshold-based orders

### 3. **Regular Buyer Coordination (CRM)**
- Complete buyer profiles with order history and preferences
- Automated reorder reminders based on purchase cycles
- Buyer-specific negotiation notes and quality sensitivities
- AI-recommended follow-up timing
- Payment behavior tracking

### 4. **Accounting & Finance Module**
- Invoice and proforma invoice management
- Receivables and payables tracking
- Buyer and supplier ledgers
- Profitability per order analysis
- Aging of receivables dashboard
- Payment reminders for overdue accounts
- Commission tracking (configurable)

### 5. **HR + Admin Control Tower**
- Super admin visibility over all teams, agents, communications, orders, and finances
- User and role management with granular permissions
- Approval matrix for pricing exceptions, credit limits, supplier changes
- Employee performance metrics (leads, deals closed, response time, collections)
- Comprehensive audit logs for all critical actions
- Workload distribution and monitoring

## 🏗️ Architecture

**Monorepo Structure:**
```
packages/
├── frontend/          # Next.js dashboard (React)
├── backend/           # NestJS API & microservices
└── shared/            # Shared types and utilities
```

**Tech Stack:**
- **Frontend:** Next.js 14+, React, TailwindCSS, shadcn/ui, TypeScript
- **Backend:** NestJS, PostgreSQL, Prisma ORM, Claude API (Haiku)
- **Infrastructure:** Docker, PostgreSQL 15+, Redis

## 🚀 Quick Start

```bash
npm install
npm run db:migrate
npm run dev
```

Frontend: http://localhost:3000
Backend API: http://localhost:3001

## 📊 Modules

- Dashboard
- Buyer Inbox & AI Conversation
- Deal Pipeline
- Orders & Suppliers
- Buyer CRM
- Accounting & Finance
- HR/Admin Control
- Reports & Analytics

---

**Status:** In Development (Core Infrastructure Phase)  
**Last Updated:** 2026-05-30
