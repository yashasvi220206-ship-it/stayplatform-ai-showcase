# StayPlatform AI

### Intelligent Operations for Short-Term Rentals.

**An AI-powered operating system for property management, booking operations, revenue visibility, and intelligent decision support.**

StayPlatform AI is an early-stage SaaS product initiative designed to bring short-term rental operations into one connected workspace.

The platform aims to simplify property management, organize booking information, provide revenue visibility, and introduce an evolving intelligence layer to support better operational decisions.

<p align="center">

  **ONE PLATFORM. CONNECTED OPERATIONS. SMARTER DECISIONS.**

</p>

---

## Product Preview

The StayPlatform dashboard brings important property and business information into a centralized workspace.

![StayPlatform AI Dashboard](./screenshots/dashboard.png)

---

## The Opportunity

Short-term rental operators often manage their businesses through disconnected tools, spreadsheets, booking platforms, and manual workflows.

This creates fragmented information and makes it harder to maintain a clear view of property performance and operations.

**StayPlatform aims to bring these workflows together.**

| Operational challenge | StayPlatform direction |
|---|---|
| Disconnected property records | Centralized property management |
| Scattered booking information | Unified booking workspace |
| Limited revenue visibility | Revenue and analytics dashboard |
| Manual operational decisions | AI-assisted decision support |
| Fragmented property insights | Connected property intelligence |

---

## Platform Capabilities

### 01 — Property Management

A centralized workspace for organizing short-term rental properties.

- Property records and configuration
- Property information management
- Subscription-based property limits
- Property performance views

### 02 — Booking Management

A unified environment for managing booking information.

- Booking records and status tracking
- Guest and property associations
- Booking value calculations
- Upcoming booking visibility

### 03 — Revenue & Analytics

A centralized view of important business and property information.

- Revenue overview
- Booking-value summaries
- Property performance insights
- Analytics dashboard

### 04 — AI-Assisted Intelligence

An evolving intelligence layer intended to support operational decisions.

- Rule-based AI assistant
- AI decision and recommendation endpoints
- Property intelligence capabilities
- Feature-gated advanced intelligence

### 05 — Digital Twin & Scenario Simulation

A developing concept for exploring property performance under different operating scenarios.

The intended direction includes property-level digital representations and What-If simulation capabilities.

Advanced forecasting and optimization are still under development and are not yet validated commercial services.

### 06 — Subscription Architecture

A foundation for managing different product access levels.

- Starter, Growth, and AI Pro plan definitions
- Feature-based access control
- Server-side property limits
- Subscription status handling

**Commercial payment integration is not yet implemented.** Paid-plan checkout, payment processing, and automated subscription activation remain future development work.

---

## Technology Stack

StayPlatform is built using a modern full-stack JavaScript and TypeScript architecture.

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 |
| UI Framework | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | MongoDB |
| Data Modeling | Mongoose |
| Authentication | JWT with jose |
| Password Security | bcryptjs |
| Data Visualization | Recharts |
| Icons | Lucide React |
| Deployment Target | Vercel |

---

## System Architecture

StayPlatform follows a modular architecture designed to separate the user interface, application logic, data management, and intelligence capabilities.

```mermaid
flowchart TD
    A["User Interface<br/>Next.js + React"] --> B["Application Layer<br/>API Routes"]
    B --> C["Business Logic<br/>Properties, Bookings, Access Control"]
    C --> D[("MongoDB<br/>Mongoose")]
    B --> E["Intelligence Layer<br/>Recommendations and Decision Support"]
    E --> D

    style A fill:#172554,color:#fff,stroke:#3b82f6
    style B fill:#1e293b,color:#fff,stroke:#64748b
    style C fill:#1e293b,color:#fff,stroke:#64748b
    style D fill:#14532d,color:#fff,stroke:#22c55e
    style E fill:#312e81,color:#fff,stroke:#818cf8
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Presentation Layer | Next.js pages and reusable React components |
| Application Layer | API routes and application workflows |
| Business Logic | Subscription entitlements, property limits, and application rules |
| Data Layer | MongoDB database and Mongoose models |
| Intelligence Layer | Decision-support and evolving property intelligence capabilities |

---

## Development Progress

StayPlatform is an actively developed early-stage product.

| Capability | Development status |
|---|---|
| Authentication | Implemented |
| Property Management | Implemented |
| Booking Management | Implemented |
| Dashboard | Implemented |
| Revenue & Analytics Views | Implemented |
| Subscription Entitlements | Implemented |
| AI Assistant | Rule-based implementation |
| Advanced AI Intelligence | In Development |
| Digital Twin | In Development |
| What-If Simulator | In Development |
| Payment Gateway | Not Implemented |
| Automated Paid-Plan Activation | Not Implemented |

> **Development transparency:** The presence of a feature or interface does not mean all its advanced capabilities are complete or production-ready.

---

## Product Roadmap

The roadmap describes the intended direction of development.

### Phase 01 — Core Platform

- Property management foundation
- Booking management
- Guest records
- Revenue dashboard
- Authentication and access control

### Phase 02 — Property Intelligence

- Expanded property insights
- Improved decision-support workflows
- More comprehensive performance analytics
- Data-driven recommendations

### Phase 03 — Pricing & Simulation

- Pricing optimization research and development
- Scenario simulation improvements
- Demand intelligence
- Forecasting supported by reliable data

### Phase 04 — Intelligent Automation

- AI-assisted operational workflows
- Expanded automation capabilities
- Improved operator experience

### Phase 05 — Commercial Infrastructure

- Secure payment integration
- Subscription checkout
- Payment verification
- Automated subscription activation

---

## Product Vision

The long-term vision is to evolve StayPlatform beyond conventional property-management software into an intelligent operating system for short-term rentals.

The broader direction includes:

- **Unified Operations:** Connecting property, booking, and guest workflows.
- **Property Intelligence:** Turning operational data into useful insights.
- **Pricing Intelligence:** Exploring data-driven