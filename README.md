# Arabati – Phase 6: Final Application Deployment

**Course:** SWE 363 – Web Engineering & Development  
**Term:** 261  
**Team:** 20

## 1. Project Overview

Arabati is a web application that connects customers with verified coffee, food, and dessert cart vendors for events in Saudi Arabia's Eastern Province.

The platform allows customers to discover vendors, explore menus and packages, check availability, and submit booking requests. Vendors can manage their profiles, menus, availability, and booking requests. Administrators can review vendor applications, approve listings, manage users, and monitor platform activity.

Phase 6 focuses on deploying the final full-stack application and making it accessible through a live production environment.

## 2. Live Application

- **Frontend:** https://arabati-phase-6-deployment-of-the-f.vercel.app/
- **Backend API:** https://arabati-phase-6-deployment-of-the-final.onrender.com
- **GitHub Repository:** https://github.com/Ali-AlShelaty/Arabati-phase-6---Deployment-of-the-Final-Application.git

## 3. Technologies Used

### Frontend
- React
- JavaScript
- Vite
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST API

### Database
- MongoDB
- MongoDB Atlas

### Deployment and Version Control
- Vercel – Frontend hosting
- Render – Backend hosting
- Git and GitHub – Version control

## 4. Main Features

### Customer Features
- Customer registration and login.
- Browse available and verified vendors.
- Search and filter vendor listings.
- View vendor profiles, menus, and packages.
- Submit booking requests.
- View booking status and history.

### Vendor Features
- Vendor registration and login.
- Create and manage vendor profiles.
- Add and manage menu items.
- Manage packages and pricing.
- Manage availability and calendar.
- Submit listings for administrator verification.
- Receive and manage booking requests.
- Accept or decline booking requests.

### Administrator Features
- Administrator authentication.
- Admin dashboard and platform statistics.
- Review vendor applications.
- Approve vendor listings.
- Manage user records.
- View and manage moderation records.
- View listings and booking records.

## 5. Application Workflow

1. A vendor registers and creates a vendor profile.
2. The vendor adds menu items and submits the listing for verification.
3. The administrator reviews the application and approves the listing.
4. The approved vendor becomes visible in the customer marketplace.
5. A customer discovers the vendor and submits a booking request.
6. The vendor reviews the request and accepts or declines it.
7. The customer can view the updated booking status.

## 6. Project Structure

The project is organized into frontend, backend, and supporting configuration files.

| Directory / File | Purpose |
|---|---|
| `src/` | React frontend application |
| `src/components/` | Reusable UI components |
| `src/pages/` | Application pages |
| `src/services/` | Frontend API services |
| `server/` | Backend application |
| `server/index.js` | Backend entry point |
| `vite.config.js` | Vite development configuration |
| `vercel.json` | Vercel API rewrite configuration |
| `package.json` | Project dependencies and scripts |
| `.env.example` | Example environment variable configuration |
| `.gitignore` | Files excluded from Git |

## 7. Local Installation and Setup

### Requirements
- Node.js 22.12 or newer
- npm
- MongoDB Atlas account or an accessible MongoDB database

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ali-AlShelaty/Arabati-phase-6---Deployment-of-the-Final-Application.git
```

### Step 2: Enter the Project Directory

```bash
cd Arabati-phase-6---Deployment-of-the-Final-Application
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as a reference.

Configure the required database connection and application settings. Use your own development credentials.

**Never commit the `.env` file or publish passwords, database connection strings, or other secrets.**

### Step 5: Start the Application

```bash
npm run dev
```

Open the local URL printed in the terminal.

For the production backend, use the configured start command:

```bash
npm start
```

## 8. Production Deployment

The final application is deployed using separate frontend and backend hosting services.

### Frontend – Vercel

The React frontend is hosted on Vercel.

- Connect the GitHub repository to Vercel.
- Configure the frontend build settings.
- Deploy the application.
- Configure `vercel.json` to forward `/api` requests to the Render backend.

### Backend – Render

The Node.js and Express backend is hosted on Render.

- Connect the GitHub repository.
- Install dependencies using `npm install`.
- Start the application using `npm start`.
- Configure production environment variables.
- Connect the backend to MongoDB Atlas.

### Database – MongoDB Atlas

MongoDB Atlas provides the cloud database used by the production backend.

The production database is configured separately from the local development environment.

## 9. Environment Variables

The backend requires environment variables for production configuration.

| Variable | Purpose |
|---|---|
| `NODE_ENV` | Application environment |
| `HOST` | Backend listening host |
| `MONGODB_URI` | MongoDB connection string |
| `MONGODB_DB` | Database name |
| `APP_ORIGIN` | Allowed frontend origin |
| `SEED_DEMO` | Controls demo data initialization |
| `ADMIN_NAME` | Initial administrator name |
| `ADMIN_EMAIL` | Initial administrator email |
| `ADMIN_PASSWORD` | Initial administrator password |
| `ADMIN_MOBILE` | Initial administrator mobile number |

Set actual values in the hosting provider's environment settings. Do not include secret values in this README.

## 10. Production Testing

The deployed application was tested using the customer, vendor, and administrator roles.

The production tests included:

- Frontend and backend connectivity.
- Administrator login and dashboard access.
- Moderation and user records.
- Vendor registration and login.
- Vendor profile and menu submission.
- Administrator vendor verification and approval.
- Displaying approved vendors in the customer marketplace.
- Customer registration and booking submission.
- Vendor booking request management.

Additional testing should cover notifications, calendar updates, cancellation, mobile responsiveness, and session behavior.

## 11. Team Members

**Team 20 – SWE 363**

| Member | KFUPM ID | Main Responsibility |
|---|---|---|
| Mhammed Basel Aboalsaud | 202254380 | Customer |
| Ali Jihad Alshelaty | 202155070 | Vendor |
| Rayan Yasir Albakistani | 202168230 | Admin, Authentication, and Repository |

## 12. Conclusion

Arabati Phase 6 delivers the final deployed version of the application, connecting the React frontend, Express backend, and MongoDB database.

The application provides separate workflows for customers, vendors, and administrators, allowing users to discover vendors, manage listings, and handle event booking requests through a centralized platform.
