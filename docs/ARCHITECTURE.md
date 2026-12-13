# StayPlatform AI - System Architecture



## 1. Overview



StayPlatform AI follows a modular full-stack architecture built around property operations, booking management, revenue visibility, subscription entitlements, and an evolving intelligence layer.



The architecture separates the presentation, application, business logic, data, and intelligence responsibilities.



## 2. High-Level Architecture



```mermaid

flowchart TD

&#x20;   U\["Property Operator"] --> UI\["Next.js User Interface"]

&#x20;   UI --> API\["Application API Routes"]



&#x20;   API --> AUTH\["Authentication"]

&#x20;   API --> PROPERTY\["Property Management"]

&#x20;   API --> BOOKING\["Booking Management"]

&#x20;   API --> ANALYTICS\["Revenue and Analytics"]

&#x20;   API --> SUB\["Subscription Entitlements"]

&#x20;   API --> AI\["AI-Assisted Intelligence"]



&#x20;   AUTH --> DB\[("MongoDB")]

&#x20;   PROPERTY --> DB

&#x20;   BOOKING --> DB

&#x20;   ANALYTICS --> DB

&#x20;   SUB --> DB

&#x20;   AI --> DB

```



## 3. Technology Choices



| Technology | Architectural role |

|---|---|

| Next.js | Full-stack application framework |

| React | User interface components |

| TypeScript | Application type safety |

| Tailwind CSS | UI styling |

| MongoDB | Persistent application data |

| Mongoose | Data modeling and database access |

| jose | JWT-based authentication utilities |

| bcryptjs | Password hashing |

| Recharts | Data visualization |

| Lucide React | Interface icons |



## 4. Application Layers



### Presentation Layer



Responsible for the user-facing workspace, including:



\- Dashboard

\- Property views

\- Booking views

\- Revenue and analytics views

\- Subscription pricing

\- AI-assisted interface components



### Application Layer



Next.js API routes handle requests for application functionality, including authentication, property records, booking records, dashboard information, and intelligence-related operations.



### Business Logic Layer



Responsible for application rules such as:



\- User access

\- Property ownership

\- Subscription entitlements

\- Property limits

\- Booking status

\- Revenue calculations



### Data Layer



MongoDB provides persistent storage, with Mongoose used for data modeling and database interactions.



### Intelligence Layer



The evolving intelligence layer includes rule-based assistance, decision-support endpoints, Digital Twin components, and What-If simulation components.



Advanced intelligence capabilities remain under development.



## 5. Authentication and Access Control



The application uses JWT-based authentication utilities and password hashing.



Subscription entitlements are used to control access to plan-dependent functionality.



Security and access-control implementation should continue to be reviewed before production use.



## 6. Subscription Model



The product defines three subscription tiers:



| Plan | Intended audience |

|---|---|

| Starter | Small property operators |

| Growth | Growing property portfolios |

| AI Pro | Professional operators |



Paid subscription checkout, payment verification, and automated plan activation are not yet implemented.



## 7. Current Architectural Scope



The architecture describes the current application foundation and intended component responsibilities. It does not imply that every planned capability is complete, independently validated, or production-ready.



Future development may expand the intelligence, automation, integration, and commercial layers.



\---



*StayPlatform AI — Building a more intelligent operating system for short-term rentals.*

