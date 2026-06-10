\# Modules and Components



This page describes the main modules and components of the Movin' In platform.



For an overview of the system design, see \[Software Architecture](./Software-Architecture).



\---



\# Project Structure



```text

Movin' In

├── backend/

├── frontend/

├── admin/

├── mobile/

├── packages/

```



\---



\# Frontend



\*\*Location:\*\* `/frontend`



\## Responsibilities



\* Property search and filtering

\* Booking management

\* User account management

\* Payment integration

\* User interface rendering



\## Main Components



```text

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

```



\### Key Components



\* Pages

\* Components

\* Services

\* Hooks

\* Context Providers

\* Utilities



\---



\# Admin Panel



\*\*Location:\*\* `/admin`



\## Responsibilities



\* User management

\* Property management

\* Booking administration

\* Agency management

\* Platform monitoring



\## Main Components



```text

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

```



\### Key Components



\* Dashboard Pages

\* Management Forms

\* Services

\* Context Providers

\* Reusable Components



\---



\# Backend



\*\*Location:\*\* `/backend`



\## Responsibilities



\* Authentication and authorization

\* Business logic execution

\* Booking management

\* Payment processing

\* REST API services

\* Data persistence



\## Main Components



```text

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

```



\### Key Components



\* Controllers

\* Models

\* Routes

\* Middlewares

\* Payment Services

\* Monitoring Services

\* Utilities



\---



\# Mobile Application



\*\*Location:\*\* `/mobile`



\## Responsibilities



\* Property browsing

\* Reservation management

\* Mobile payments

\* Push notifications

\* Mobile user experience



\## Main Components



```text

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

```



\### Key Components



\* Screens

\* Components

\* Services

\* Navigation

\* Context Providers

\* Notification Services



\---



\# Shared Packages



\*\*Location:\*\* `/packages`



Shared packages provide reusable functionality across multiple applications.



\## Available Packages



\### movinin-types



Shared TypeScript interfaces and models.



\### movinin-helper



Common utility functions and helper methods.



\### currency-converter



Currency conversion utilities.



\### disable-react-devtools



Utility for disabling React Developer Tools in production.



\### reactjs-social-login



Social authentication utilities.



\---



\# Module Interaction



All client applications communicate with the Backend API, which acts as the central business and data layer.



```text

Frontend

\\\&#x20;    \\\\\\\\

\\\&#x20;     \\\\\\\\

Admin Panel ----> Backend API ----> MongoDB

\\\&#x20;     /

\\\&#x20;    /

Mobile App

```



Shared packages are used across all applications to ensure consistency and code reuse.



\---



\# Architecture Principles



\* Modularity

\* Reusability

\* Type Safety

\* Scalability

\* API-First Design

\* Security by Design

\* Shared Code Strategy



\---



\# Related Documentation



\* \[Software Architecture](./Software-Architecture)

\* \[Run from Source (Docker)](./Run-from-Source-%28Docker%29)

\* \[Installing (Docker)](./Installing-%28Docker%29)

