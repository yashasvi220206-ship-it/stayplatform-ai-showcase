# StayPlatform AI

### An AI-Powered Operating System for Short-Term Rental Management

**StayPlatform AI** is an early-stage SaaS product initiative focused on bringing property operations, booking management, revenue visibility, and intelligent decision support into one unified workspace.

The goal is to help short-term rental operators move beyond disconnected management tools towards a more connected, data-informed way of managing their properties.

> **Product status:** Early-stage development. The application has a functioning full-stack foundation. Advanced intelligence, automation, and commercial capabilities are still evolving.

---

## Product Overview

Short-term rental operators often rely on separate tools and manual processes to manage property information, bookings, guest records, revenue, and pricing decisions.

StayPlatform aims to bring these workflows together in one platform, with an evolving intelligence layer designed to support better operational and business decisions.

### The Core Idea

**One workspace. Connected property data. Smarter operational decisions.**

---

## Key Product Capabilities

### 1. Property Management

- Centralized property records
- Property details and configuration
- Subscription-based property limits
- Property performance views

### 2. Booking Management

- Booking records and status tracking
- Guest and property associations
- Booking value calculations
- Upcoming booking visibility

### 3. Revenue & Analytics

- Revenue overview
- Booking-value summaries
- Property performance insights
- Analytics dashboard

### 4. AI-Assisted Intelligence

- Rule-based AI assistant
- AI decision and recommendation endpoints
- Property intelligence capabilities
- Feature-gated advanced intelligence

### 5. Digital Twin & Scenario Simulation

The product includes Digital Twin and What-If Simulator components intended to explore property performance under different operating scenarios.

Advanced capabilities remain under development and should not be interpreted as validated forecasting or optimization services.

### 6. Subscription Architecture

- Starter, Growth, and AI Pro plan definitions
- Feature-based access control
- Server-side property limits
- Subscription status handling

Paid-plan checkout, payment processing, and automated subscription activation are not yet implemented.

---

## Product Screenshots

The current dashboard interface is shown below.

\<p align="center">   \<img src="./screenshots/dashboard.png" alt="StayPlatform AI Dashboard" width="100%"> \</p>

| Product area    | Description                         |
| --------------- | ----------------------------------- |
| Dashboard       | Property and workspace overview     |
| Properties      | Property information and management |
| Bookings        | Booking and guest records           |
| Revenue         | Revenue and performance visibility  |
| AI Intelligence | Decision-support capabilities       |
| Pricing         | Subscription plan presentation      |

See the `screenshots/` directory for available product visuals.

---

## Technology Stack

| Layer                | Technology    |
| -------------------- | ------------- |
| Frontend framework   | Next.js 16    |
| UI library           | React 19      |
| Programming language | TypeScript    |
| Styling              | Tailwind CSS  |
| Database             | MongoDB       |
| Data modeling        | Mongoose      |
| Authentication       | JWT with jose |
| Password security    | bcryptjs      |
| Charts               | Recharts      |
| Icons                | Lucide React  |
| Deployment target    | Vercel        |

---

## System Architecture

StayPlatform follows a modular full-stack architecture.

```mermaid
flowchart TD
    A["User Interface<br/>Next.js + React"] --> B["Application Layer<br/>API Routes"]
    B --> C["Business Logic<br/>Properties, Bookings, Access Control"]
    C --> D[("MongoDB<br/>Mongoose")]
    B --> E["Intelligence Layer<br/>Recommendations and Decision Support"]
    E --> D
```

### Architecture Layers

1. **Presentation layer** — Next.js pages and reusable React components.
2. **Application layer** — API routes for authentication, properties, bookings, analytics, and intelligence.
3. **Business logic layer** — subscription entitlements, property limits, and application rules.
4. **Data layer** — MongoDB with Mongoose models.
5. **Intelligence layer** — recommendation, decision-support, Digital Twin, and simulation capabilities.

---

## Development Status

StayPlatform is an actively developed early-stage product.

| Capability                     | Current status            |
| ------------------------------ | ------------------------- |
| Authentication                 | Implemented               |
| Property management            | Implemented               |
| Booking management             | Implemented               |
| Dashboard                      | Implemented               |
| Revenue and analytics views    | Implemented               |
| Subscription entitlements      | Implemented               |
| AI assistant                   | Rule-based implementation |
| Advanced AI intelligence       | In development            |
| Digital Twin                   | In development            |
| What-If Simulator              | In development            |
| Payment gateway integration    | Not implemented           |
| Automated paid-plan activation | Not implemented           |

Feature availability and maturity may vary. A component's presence in the application does not necessarily mean that all its advanced capabilities are production-ready.

---

## Product Roadmap

The following are development goals, not promises of currently available functionality.

### Phase 1 — Core Platform

- Property management foundation
- Booking management
- Guest records
- Revenue dashboard
- Authentication and access control

### Phase 2 — Property Intelligence

- Expanded property insights
- Improved decision-support workflows
- More comprehensive performance analytics
- Better data-driven recommendations

### Phase 3 — Pricing & Simulation

- Pricing optimization research and development
- Scenario simulation improvements
- Demand intelligence
- Forecasting capabilities supported by reliable data

### Phase 4 — Automation

- AI-assisted operational workflows
- More advanced automation capabilities
- Improved operator experience

### Phase 5 — Commercial Infrastructure

- Secure payment integration
- Subscription checkout
- Payment verification
- Automated subscription activation

---

## Project Structure

This public repository is organized as a product showcase:

```text
StayPlatform-Showcase/
│
├── README.md
│
├── screenshots/
│   └── dashboard.png
│
└── docs/
    ├── ARCHITECTURE.md
    └── ROADMAP.md
```

The application source code is maintained separately and is not included in this showcase repository.

---

## Product Vision

The long-term vision is to evolve StayPlatform beyond conventional property-management software into an intelligent operating system for short-term rentals.

The broader direction includes:

- Unified property operations
- Data-driven pricing decisions
- Improved demand intelligence
- AI-assisted business decisions
- Operational workflow automation
- Portfolio-level performance insights

The ambition is to make property operations more connected, measurable, and intelligent.

---

## Commercial Opportunities

StayPlatform AI is open to discussions with:

- Short-term rental operators interested in pilot usage
- Potential technology and business partners
- Companies interested in licensing or collaboration
- Parties interested in acquiring or taking over the project

For business inquiries, please reach out through GitHub.

---

## Important Disclaimer

StayPlatform AI is an independent product initiative in active development.

This showcase documents the product direction, architecture, and development progress. It is not a representation of a fully deployed, production-validated commercial service.

Some capabilities are experimental, incomplete, or planned for future releases. No claims of guaranteed revenue improvements or forecasting accuracy are made.

The public showcase does not contain the private application source code, credentials, or production configuration.

---

**StayPlatform AI**

*Building a more intelligent operating system for short-term rentals.*
