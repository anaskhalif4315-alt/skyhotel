# Overview

SKY HOTEL AND SUITES is a luxury hotel booking and management system built as a full-stack web application. The project provides a complete hotel website with room booking functionality, contact management, restaurant menu display, and gallery features. It's designed to showcase hotel amenities and facilitate customer interactions through a modern, responsive interface.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side is built with **React 18** using **TypeScript** and **Vite** as the build tool. The architecture follows a component-based design with:

- **Routing**: Uses Wouter for lightweight client-side routing
- **UI Framework**: Implements shadcn/ui components built on Radix UI primitives
- **Styling**: TailwindCSS with custom CSS variables for theming (dark theme with gold accents)
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation

The frontend is organized into pages (home, rooms, menu, gallery, restaurant, contact) with reusable UI components and a responsive layout including navigation and footer.

## Backend Architecture
The server-side uses **Express.js** with **TypeScript** running on Node.js:

- **API Design**: RESTful API endpoints for bookings and contacts
- **Request Handling**: Express middleware for JSON parsing, CORS, and request logging
- **Validation**: Zod schemas for input validation
- **Development Setup**: Vite middleware integration for hot reloading in development

## Data Storage Solutions
The application uses **Drizzle ORM** with **PostgreSQL** as the database:

- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Data Models**: Users, bookings, and contacts with proper relationships
- **Fallback Storage**: In-memory storage implementation for development/testing

The database schema includes proper constraints, UUIDs for primary keys, and timestamp tracking.

## Authentication and Authorization
Currently implements a basic user system with:

- User model with username/password fields
- Storage interface for user management
- Foundation for session-based authentication (though not fully implemented in current codebase)

## External Dependencies

### Database & ORM
- **Neon Database**: Serverless PostgreSQL hosting
- **Drizzle ORM**: Type-safe database ORM for PostgreSQL
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### UI & Styling
- **Radix UI**: Comprehensive component primitives for React
- **shadcn/ui**: Pre-built component system based on Radix UI
- **TailwindCSS**: Utility-first CSS framework
- **Lucide React**: Icon library for UI elements

### Frontend Libraries
- **React Query (TanStack)**: Server state management and caching
- **React Hook Form**: Form handling and validation
- **Wouter**: Lightweight router for React
- **Zod**: Schema validation library

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type safety across the application
- **ESBuild**: Fast JavaScript bundler for production builds

### Third-party Integrations
- **Google Fonts**: Typography (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)
- **Unsplash**: Image hosting for hotel gallery and room photos
- **Replit Integration**: Development environment specific tooling