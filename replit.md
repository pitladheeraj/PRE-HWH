# Stock Consultant Agent

## Overview

The Stock Consultant Agent is an AI-powered portfolio management platform designed to help beginner investors make informed decisions. It provides personalized stock recommendations, risk assessment, portfolio tracking, and interactive AI consultation features. The application combines real-time market data with intelligent analysis to offer users a comprehensive investment management experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack React Query for server state and caching
- **UI Components**: Radix UI primitives with shadcn/ui design system
- **Styling**: Tailwind CSS with custom design tokens
- **Theme System**: Custom light/dark mode implementation with CSS variables

### Component Organization
- **Layout Components**: Sidebar navigation, header, and protected route wrapper
- **Dashboard Components**: Portfolio summary cards, market overview, risk gauges
- **Interactive Components**: Stock input forms, chat interface, activity feeds
- **Data Visualization**: Custom charts and performance metrics displays

### Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: Session-based authentication with HTTP-only cookies
- **API Design**: RESTful endpoints with proper error handling
- **Development Tools**: Vite for hot module replacement and development server

### Data Storage
- **Database**: PostgreSQL (configured via Drizzle)
- **Schema Management**: Drizzle migrations with schema definitions
- **Session Storage**: In-memory storage for development (designed for database sessions in production)
- **User Data**: Encrypted password storage with salt-based hashing

### Authentication & Authorization
- **Session Management**: HTTP-only cookies with secure flags in production
- **Password Security**: Scrypt-based password hashing with random salts
- **Route Protection**: Middleware-based authentication checks
- **User Context**: React context for client-side authentication state

### Design System
- **Design Language**: Material Design principles adapted for financial applications
- **Color Palette**: Trust-building blues and greens with professional styling
- **Typography**: Inter for UI text, JetBrains Mono for financial data
- **Component Library**: Consistent spacing (Tailwind units), hover states, and elevation effects
- **Responsive Design**: Mobile-first approach with breakpoint-based layouts

## External Dependencies

### UI & Component Libraries
- **Radix UI**: Accessible component primitives for complex UI patterns
- **shadcn/ui**: Pre-built component library based on Radix UI
- **Tailwind CSS**: Utility-first CSS framework for rapid styling
- **Lucide React**: Consistent icon system

### Development & Build Tools
- **Vite**: Fast development server and build tool
- **TypeScript**: Type safety across frontend and backend
- **ESBuild**: Fast JavaScript bundling for production
- **PostCSS**: CSS processing and optimization

### Data & State Management
- **TanStack React Query**: Server state management and caching
- **React Hook Form**: Form state management with validation
- **Zod**: Runtime type validation and schema parsing
- **date-fns**: Date manipulation and formatting

### Backend Infrastructure
- **Drizzle ORM**: Type-safe database operations and migrations
- **Neon Database**: Serverless PostgreSQL database provider
- **Express.js**: Web application framework for Node.js

### Authentication & Security
- **Node.js Crypto**: Built-in cryptographic functions for password hashing
- **Connect PG Simple**: PostgreSQL session store for Express

### Development Environment
- **Replit Integration**: Development environment with runtime error handling
- **TSX**: TypeScript execution for development server
- **Nanoid**: Unique ID generation for sessions and entities