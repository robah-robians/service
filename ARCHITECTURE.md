# FundiPro System Architecture

## System Overview Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         FUNDIPRO PLATFORM                        │
└─────────────────────────────────────────────────────────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   CLIENT     │  │   PROVIDER   │  │    ADMIN     │  │   SUPPORT    │
│  Dashboard   │  │  Dashboard   │  │  Dashboard   │  │   Agent      │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │                 │
       └─────────────────┴─────────────────┴─────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   FRONTEND        │
                    │   (HTML/CSS/JS)   │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │   REST API        │
                    │   (Express.js)    │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │   CONTROLLERS     │
                    │   & MIDDLEWARE    │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │   MySQL DATABASE  │
                    │   (smartservice)  │
                    └───────────────────┘
```

## User Flow Diagram

```
CLIENT FLOW:
Register → Login → Book Service → Track → Pay → Rate
   │        │          │            │      │     │
   ▼        ▼          ▼            ▼      ▼     ▼
  DB     JWT Token   Service     Status  Payment Review
                    Request              Record

PROVIDER FLOW:
Register → Upload Docs → Wait Approval → Accept Jobs → Complete → Earn
   │           │              │              │           │         │
   ▼           ▼              ▼              ▼           ▼         ▼
  DB      Documents      Verification    Service      Timer    Wallet
                         Status          Request               Update

ADMIN FLOW:
Login → Verify Providers → Manage Services → Process Withdrawals
  │           │                  │                    │
  ▼           ▼                  ▼                    ▼
JWT      Approval           Categories           Bank Transfer
        Status              Management            Processing
```

## Database Relationship Diagram

```
┌─────────────┐
│    users    │
│  (id, role) │
└──────┬──────┘
       │
       ├──────────────────────────────────────────┐
       │                                          │
       ▼                                          ▼
┌──────────────────┐                    ┌──────────────────┐
│ client_profiles  │                    │provider_profiles │
│   (user_id)      │                    │   (user_id)      │
└──────────────────┘                    └────────┬─────────┘
                                                 │
                    ┌────────────────────────────┼────────────────┐
                    │                            │                │
                    ▼                            ▼                ▼
          ┌──────────────────┐      ┌──────────────────┐  ┌──────────────┐
          │provider_documents│      │provider_wallets  │  │provider_bank │
          │  (provider_id)   │      │  (provider_id)   │  │  _accounts   │
          └──────────────────┘      └──────────────────┘  └──────────────┘

┌──────────────────┐
│service_categories│
│      (id)        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│service_requests  │
│ (client_id,      │
│  provider_id,    │
│  service_id)     │
└────────┬─────────┘
         │
         ├──────────────────────────────┐
         │                              │
         ▼                              ▼
┌──────────────────┐          ┌──────────────────┐
│ service_timers   │          │    payments      │
│(service_request) │          │(service_request) │
└──────────────────┘          └──────────────────┘
```

## Service Request Lifecycle

```
┌──────────────┐
│   PENDING    │  ← Client creates booking
└──────┬───────┘
       │
       │ Provider accepts
       ▼
┌──────────────┐
│   ACCEPTED   │  ← Chat opens, provider assigned
└──────┬───────┘
       │
       │ Provider starts
       ▼
┌──────────────┐
│   ONGOING    │  ← Timer running
└──────┬───────┘
       │
       │ Provider completes
       ▼
┌──────────────┐
│  COMPLETED   │  ← Payment calculated, wallet updated
└──────────────┘
```

## Payment Flow Diagram

```
Service Completed
       │
       ▼
┌─────────────────────────────────┐
│  Calculate Total Cost           │
│  Base + Time + Distance + Extra │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Calculate Commission (10%)     │
│  Commission = Total × 0.10      │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  Calculate Provider Amount      │
│  Provider = Total - Commission  │
└────────────┬────────────────────┘
             │
             ├──────────────────┬──────────────────┐
             ▼                  ▼                  ▼
      ┌───────────┐      ┌───────────┐    ┌──────────────┐
      │  Payment  │      │  Wallet   │    │  Commission  │
      │  Record   │      │  Update   │    │   Tracking   │
      └───────────┘      └───────────┘    └──────────────┘
```

## Authentication Flow

```
User Login Request
       │
       ▼
┌─────────────────┐
│ Validate Email  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Check Password  │
│   (bcrypt)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Generate JWT    │
│   Token         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Return Token    │
│ + User Data     │
└─────────────────┘

Protected Request
       │
       ▼
┌─────────────────┐
│ Extract Token   │
│ from Header     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Verify Token    │
│   (JWT)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Check Role      │
│ Authorization   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Process Request │
└─────────────────┘
```

## Provider Verification Flow

```
Provider Registers
       │
       ▼
┌──────────────────────┐
│ Upload National ID   │
│ (Front & Back)       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Upload Certificate   │
│ (Title, Institution) │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Add Bank Account     │
│ (Bank Transfer Only) │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Status: PENDING      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Admin Reviews        │
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐ ┌─────────┐
│APPROVED │ │REJECTED │
└─────────┘ └─────────┘
     │
     ▼
Can Accept Jobs
```

## Withdrawal Process Flow

```
Provider Requests Withdrawal
       │
       ▼
┌──────────────────────┐
│ Check Wallet Balance │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Deduct from Wallet   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Create Withdrawal    │
│ Status: PENDING      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Admin Reviews        │
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌──────────┐ ┌──────────┐
│PROCESSED │ │ FAILED   │
└──────────┘ └────┬─────┘
                  │
                  ▼
          ┌──────────────┐
          │ Refund Wallet│
          └──────────────┘
```

## Chat System Architecture

```
Service Request Created
       │
       ▼
┌──────────────────────┐
│ Provider Accepts     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Create Chat          │
│ Type: client_provider│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Add Participants     │
│ (Client + Provider)  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Messages Exchange    │
└──────────────────────┘

Support Ticket Created
       │
       ▼
┌──────────────────────┐
│ Create Chat          │
│ Type: support        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Add Participants     │
│ (User + Support)     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Support Messages     │
└──────────────────────┘
```

## API Layer Structure

```
┌─────────────────────────────────────────┐
│           CLIENT REQUEST                │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│         CORS MIDDLEWARE                 │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│      BODY PARSER MIDDLEWARE             │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│      AUTHENTICATION MIDDLEWARE          │
│      (JWT Verification)                 │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│      AUTHORIZATION MIDDLEWARE           │
│      (Role Check)                       │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│           ROUTE HANDLER                 │
│           (Controller)                  │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│         DATABASE QUERY                  │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│           RESPONSE                      │
└─────────────────────────────────────────┘
```

## File Upload Flow

```
User Selects File
       │
       ▼
┌──────────────────────┐
│ Frontend Validation  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Send to Backend      │
│ (multipart/form-data)│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Multer Middleware    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ File Type Check      │
│ (jpg, png, pdf only) │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ File Size Check      │
│ (max 5MB)            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Generate UUID Name   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Save to uploads/     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Save Path to DB      │
└──────────────────────┘
```

## Commission Calculation Example

```
SERVICE: Plumbing
─────────────────────────────────────
Base Fee:           KES   500.00
Time (60 min × 10): KES   600.00
Distance (5km × 20):KES   100.00
Extras:             KES     0.00
─────────────────────────────────────
TOTAL:              KES 1,200.00
─────────────────────────────────────
Commission (10%):   KES   120.00
Provider Gets:      KES 1,080.00
─────────────────────────────────────
Platform Keeps:     KES   120.00
```

## Technology Stack Layers

```
┌─────────────────────────────────────────┐
│         PRESENTATION LAYER              │
│  HTML5 | TailwindCSS | JavaScript       │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         APPLICATION LAYER               │
│  Express.js | JWT | Multer              │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         BUSINESS LOGIC LAYER            │
│  Controllers | Middleware | Utils       │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         DATA ACCESS LAYER               │
│  MySQL2 | Connection Pool               │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         DATABASE LAYER                  │
│  MySQL | smartservice DB                │
└─────────────────────────────────────────┘
```

This architecture ensures:
✅ Separation of concerns
✅ Scalability
✅ Security
✅ Maintainability
✅ Clear data flow
