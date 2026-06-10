# Modules and Components

This page describes the main modules and components of the Movin' In platform.

For an overview of the system design, see Software Architecture.

------------------------------------------------------------------------------

# Project Structure

Movin' In
├── backend/
├── frontend/
├── admin/
├── mobile/
├── packages/

------------------------------------------------------------------------------

# Frontend

Location: /frontend

Responsibilities:
- Property search and filtering
- Booking management
- User account management
- Payment integration
- User interface rendering

Main Components:

frontend/src/
├── assets/
├── components/
├── config/
├── context/
├── hooks/
├── lang/
├── models/
├── pages/
├── services/
├── utils/
├── App.tsx
└── index.tsx

Key Components:
- Pages
- Components
- Services
- Hooks
- Context Providers
- Utilities

------------------------------------------------------------------------------

# Admin Panel

Location: /admin

Responsibilities:
- User management
- Property management
- Booking administration
- Agency management
- Platform monitoring

Main Components:

admin/src/
├── assets/
├── components/
├── config/
├── context/
├── hooks/
├── lang/
├── models/
├── pages/
├── services/
├── utils/
├── App.tsx
└── index.tsx

Key Components:
- Dashboard Pages
- Management Forms
- Services
- Context Providers
- Reusable Components

------------------------------------------------------------------------------

# Backend

Location: /backend

Responsibilities:
- Authentication and authorization
- Business logic execution
- Booking management
- Payment processing
- REST API services
- Data persistence

Main Components:

backend/src/
├── config/
├── controllers/
├── lang/
├── middlewares/
├── models/
├── monitoring/
├── payment/
├── routes/
├── setup/
├── utils/
├── app.ts
└── index.ts

Key Components:
- Controllers
- Models
- Routes
- Middlewares
- Payment Services
- Monitoring Services
- Utilities

------------------------------------------------------------------------------

# Mobile Application

Location: /mobile

Responsibilities:
- Property browsing
- Reservation management
- Mobile payments
- Push notifications
- Mobile user experience

Main Components:

mobile/
├── assets/
├── config/
├── context/
├── lang/
├── plugins/
├── screens/
├── components/
├── services/
├── types/
├── utils/
└── App.tsx

Key Components:
- Screens
- Components
- Services
- Navigation
- Context Providers
- Notification Services

------------------------------------------------------------------------------

# Shared Packages

Location: /packages

Shared packages provide reusable functionality across multiple applications.

Available Packages:

- movinin-types
- movinin-helper
- currency-converter
- disable-react-devtools
- reactjs-social-login

------------------------------------------------------------------------------

# Module Interaction

All client applications communicate with the Backend API, which acts as the central business and data layer.

Frontend ----\
              \
Admin Panel ---> Backend API ---> MongoDB
              /
Mobile App ---/

Shared packages are used across all applications to ensure consistency and code reuse.

------------------------------------------------------------------------------

# Architecture Principles

- Modularity
- Reusability
- Type Safety
- Scalability
- API-First Design
- Security by Design
- Shared Code Strategy

------------------------------------------------------------------------------

# Related Documentation

- Software Architecture
- Run from Source (Docker)
- Installing (Docker)