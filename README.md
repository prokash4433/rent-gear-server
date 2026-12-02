Rent Gear -- Equipment Rental Platform
 
A modern equipment rental marketplace that connects equipment owners
with customers. Owners can list and manage equipment, customers can
discover and book equipment for a selected rental period, and
administrators can manage users, listings, and rental activity.

Live Website: https://rent-gear-client.vercel.app

Client Repository: https://github.com/prokash4433/rent-gear-client

Server Repository:  https://github.com/prokash4433/rent-gear-server

## Project Overview

Rent Gear is an equipment rental platform where customers can browse, search, favorite, book, and securely rent approved 
equipment.Equipment owners can list and manage their equipment, while administrators oversee users, listings, and rental
activities.
The platform features three role-based dashboards and a fully responsive interface for desktop, tablet, and mobile devices.

Key Features
- Responsive marketplace interface for desktop, tablet, and mobile.
- Email and password authentication with Google sign-in.
- Role-based access for Customers, Owners, and Admins.
- Dynamic equipment listing and details pages.
- Equipment image uploads using ImgBB.
- Server-side equipment search, filtering, and sorting.
- Equipment favorites saved to the database.
- Rental booking with date, quantity, and contact information.
- Rental amount calculation based on rental duration and quantity.
- Stripe Checkout integration for secure online payments.
- Booking and payment status management.
- Customer, Owner, and Admin dashboards.
- Dynamic dashboard analytics and charts.
- Admin equipment approval and rejection workflow.
- Profile management.
- Loading, error, and not-found pages.
- Protected routes and API endpoints.

  User Roles
  Role Permissions
  Customer
  Browse equipment, view details,
  manage favorites, book equipment,
  pay for bookings, and manage profile.

  Owner
  Add, update, and manage own
  equipment; view rental requests and
  business analytics; manage profile.

  Admin
  Manage users and roles, approve or
  reject equipment, manage equipment
  and rentals, and view platform
  analytics.

Technology Stack

Frontend
- Next.js (App Router)
- React
- TypeScript 
- Tailwind CSS
- shadcn
- Framer Motion
- Lucide React

Backend
- Node.js
- Express.js
- MongoDB Native Driver
Authentication and Authorization
- Better Auth
- MongoDB Adapter
- JWT
- Role-based access control (RBAC)
Payment and Media
- Stripe Checkout
- ImgBB image hosting
Other Tools
- Git and GitHub
- Vercel (frontend/backend deployment, if configured)
Keep this list aligned with the dependencies actually installed in the
project. Remove any package or service that is not used.


## Main Modules

### 1. Public Website
- Responsive navbar with authentication.
- Homepage banner, featured equipment, popular categories, reviews, and platform benefits.
- Animated sections using Framer Motion.
- All Equipment page with search, filters, sorting, and equipment cards.
- How It Works and discovery sections.

### 2. Equipment Details & Booking
- Equipment images, descriptions, pricing, category, availability, and owner information.
- Add/remove favorites.
- Booking with rental dates, quantity, contact details, and delivery address.
- Automatic rental cost calculation and availability validation.

### 3. Customer Dashboard
- **My Rentals:** Manage bookings and view payment and rental status.
- **Favorites:** View and manage saved equipment.
- **Profile:** Update personal information and profile image.

### 4. Owner Dashboard
- **Add Equipment:** Create equipment listings with pricing, images, and rental details.
- **My Equipment:** Manage equipment listings.
- **My Rentals:** Monitor customer bookings and rental activities.
- **Analytics:** Track listings, completed rentals, and earnings.
- **Profile:** Manage owner information.

### 5. Admin Dashboard
- **Users:** View users and manage roles.
- **Equipment:** Review, approve, reject, update, and delete listings.
- **Rentals:** Monitor all platform bookings and statuses.
- **Analytics:** Track platform performance.
- **Profile:** Manage administrator information.

### 6. Authentication & Security
- Email/password registration and Google sign-in.
- Password validation and JWT authentication.
- Role-based access control for Customer, Owner, and Admin.
- Protected frontend routes and backend APIs.
- Environment variables for sensitive credentials.

### 7. Payment System
- Secure Stripe Checkout integration.
- Booking and equipment availability validation.
- Automatic rental cost calculation.
- Payment status updates and transaction records.
- Payment success page with booking details.

### 8. Search, Filtering & User Experience
- Search by equipment name and location.
- Filter by category, rental type, price, and availability.
- Sort by price and recently added.
- Responsive desktop, tablet, and mobile layouts.
- Loading states, custom 404 page, and toast notifications.
- Consistent profile image updates across the platform.

Acknowledgement
Rent Gear was developed as an equipment rental marketplace project to
demonstrate full-stack web development, authentication, authorization,
database operations, payment integration, and responsive dashboard
design.

Made with care for a smoother equipment rental experience.
