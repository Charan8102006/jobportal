# JobPortal Project

## Overview

JobPortal is a full-stack web application for job searching and management. It's built as a modern React application with an Express.js backend, featuring user authentication, session management, and a clean job browsing interface. The application uses a PostgreSQL database with Drizzle ORM for data persistence and includes a comprehensive UI component library built with shadcn/ui and Tailwind CSS.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, using Vite for build tooling and development
- **Routing**: wouter for client-side routing with protected routes
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and dark/light theme support
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Framework**: Express.js with TypeScript for the REST API server
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Authentication**: Session-based authentication using express-session with PostgreSQL session store
- **Password Security**: bcryptjs for password hashing and verification
- **Development**: Hot reload with Vite integration for seamless development experience

### Data Storage Solutions
- **Primary Database**: PostgreSQL configured through Drizzle with migrations support
- **Session Storage**: PostgreSQL-backed session store using connect-pg-simple
- **Schema Management**: Drizzle Kit for database migrations and schema management
- **Fallback Storage**: In-memory storage implementation for development/testing

### Authentication and Authorization
- **Session Management**: Express sessions with configurable expiration (30 minutes default)
- **Password Security**: bcrypt hashing with salt rounds for secure password storage
- **Route Protection**: Middleware-based authentication for API endpoints and React route guards
- **User Context**: React context for managing authentication state across the application

### External Dependencies
- **Database Provider**: Neon Database serverless PostgreSQL
- **UI Framework**: Radix UI for accessible, unstyled component primitives
- **Validation**: Zod for runtime type validation and schema definition
- **Development Tools**: Replit-specific plugins for enhanced development experience
- **Build System**: esbuild for production server bundling, Vite for client bundling