# Inter-Island Ferry and Freight Management System

A web application built for **Goundar Shipping Limited** to manage inter-island ferry operations across Fiji — passenger bookings, cargo/vehicle freight, routes, schedules, real-time tracking, and customer notifications.

## Project Overview

**Project Number:** 2

The system is designed to be user-friendly, secure, and reliable for managing both cargo and passenger information. Development follows an **Incremental Development** methodology, delivering the system in modules — each functional module is completed and delivered while additional features remain in development.

## Tech Stack

- **Frontend:** React
- **Backend:** Node.js (REST API)
- **Database:** SQLite

## Functional Modules

| # | Module | Description | Owner |
|---|--------|-------------|-------|
| 1 | Passenger & Cargo Booking | Booking of passenger tickets and cargo space | Avantika |
| 2 | Routes & Schedules | Update routes, sailing schedules and routes | Gaurav |
| 3 | Freight & Cargo Tracking | Tracking and management of freight and cargo | Kavish |
| 4 | Ferry Location Tracking | Track ferry locations and delays in real time | Sultan |
| 5 | Notifications | SMS/Email alerts and notifications on ferry updates | Anubhav |

## Project Structure

```
.
├── client/          # React frontend
├── server/          # Node.js backend (API)
│   └── database/    # SQLite database & migrations
└── README.md
```

> Note: The above structure is the intended layout. Folders will be added as each module is implemented.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- npm

### Setup

```bash
# Clone the repository
git clone <repo-url>
cd Inter-Island-Ferry-and-Frieght-Management-system-

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Running the App

```bash
# Start the backend server
cd server
npm start

# Start the frontend (in a separate terminal)
cd client
npm start
```

## Development Methodology

This project follows an **Incremental Development** approach:

1. Requirements are broken down by module (see Functional Modules table above).
2. Each module is designed, built, and tested independently.
3. Completed modules are integrated and delivered while remaining modules continue development.
4. Security and data reliability are considered at every increment, given the system handles passenger and cargo information.

## Team

| Name | Responsibility |
|------|-----------------|
| Avantika | Passenger ticket & cargo space booking |
| Gaurav | Routes & sailing schedule management |
| Kavish | Freight & cargo tracking |
| Sultan | Real-time ferry location & delay tracking |
| Anubhav | SMS/Email alerts & notifications |
