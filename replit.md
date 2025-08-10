# Counter & List App

## Overview

This is a production-ready React-based counter and list management application that fulfills the requirements of the RAIQA Health assignment. The application features advanced UI/UX design with micro-interactions, animations, and comprehensive functionality including counter operations, list management, sorting, highlighting, and data persistence. Built using modern full-stack architecture with React frontend, Express backend, and sophisticated client-side features.

## Recent Changes (August 10, 2025)

✓ **Enhanced UI/UX Implementation**: Added gradient backgrounds, backdrop blur effects, and modern glassmorphism design
✓ **Advanced Highlighting System**: Implemented dynamic highlighting for highest (green) and lowest (red) values with visual indicators
✓ **Micro-interactions & Animations**: Added smooth transitions, hover effects, counter animations, and list item entrance animations
✓ **Reset Functionality**: Implemented complete list reset button with confirmation animations
✓ **LocalStorage Persistence**: Added automatic save/load functionality for data persistence across sessions
✓ **Enhanced Statistics Dashboard**: Created comprehensive stats with visual cards showing totals, sums, averages, and ranges
✓ **Responsive Design Improvements**: Optimized layout for all screen sizes with mobile-first approach
✓ **Advanced Animation System**: Implemented custom CSS animations including shimmer, float, glow effects
✓ **Professional UI Components**: Added badges, legends, hover overlays, and status indicators

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Library**: Shadcn/UI components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design system variables
- **State Management**: React's built-in useState for local component state
- **Routing**: Wouter for client-side routing
- **Data Fetching**: TanStack Query for server state management

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Runtime**: Node.js with ES modules
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Session Management**: Express sessions with PostgreSQL session store
- **Build System**: ESBuild for server-side bundling

### Data Storage
- **Primary Database**: PostgreSQL with Neon serverless driver
- **Schema Management**: Drizzle migrations in the `/migrations` directory
- **Session Storage**: PostgreSQL-based session storage using connect-pg-simple
- **Local Storage**: Optional browser localStorage for data persistence

### Authentication & Authorization
- **Session-based Authentication**: Express sessions with secure cookie configuration
- **User Schema**: Basic user model with username/password fields
- **Memory Storage Fallback**: In-memory storage implementation for development

### Development & Build Tools
- **Development Server**: Vite dev server with HMR for frontend, tsx for backend
- **Type Safety**: TypeScript across the entire stack with shared types
- **Code Quality**: Path aliases for clean imports, strict TypeScript configuration
- **Deployment**: Production build creates optimized static assets and bundled server

## External Dependencies

### Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Hook Form with Zod validation
- **Backend Framework**: Express.js with TypeScript support
- **Build Tools**: Vite, ESBuild, TypeScript compiler

### UI & Styling
- **Component Library**: Radix UI primitives for accessible components
- **Styling Framework**: Tailwind CSS with PostCSS processing
- **Icons**: Lucide React for consistent iconography
- **Fonts**: Inter font family from Google Fonts

### Database & ORM
- **Database Driver**: @neondatabase/serverless for PostgreSQL connections
- **ORM**: Drizzle ORM with Drizzle Kit for migrations
- **Validation**: Drizzle-Zod for schema validation
- **Session Store**: connect-pg-simple for PostgreSQL session storage

### Development Tools
- **Replit Integration**: Vite plugins for Replit development environment
- **Error Handling**: Runtime error overlay for development
- **Code Mapping**: Source map support for debugging

### Utility Libraries
- **State Management**: TanStack React Query for server state
- **Form Handling**: React Hook Form with Hookform Resolvers
- **Styling Utilities**: clsx and tailwind-merge for conditional styling
- **Date Handling**: date-fns for date manipulation
- **Component Variants**: class-variance-authority for component styling patterns