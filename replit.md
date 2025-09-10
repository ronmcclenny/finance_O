# Personal Finance Web App - Origin Clone

## Overview

A production-ready personal finance web application inspired by Origin (useorigin.com) with dark-themed UI for tracking spending, building wealth through investing, financial planning, and estate management. The application provides comprehensive financial management capabilities including account linking, transaction tracking, budgeting, investment portfolio management, and goal planning.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development builds
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: shadcn/ui components built on Radix UI primitives for accessibility
- **Styling**: Tailwind CSS with dark theme by default and CSS variables for design tokens
- **State Management**: Zustand for client-side state persistence with localStorage
- **Data Fetching**: TanStack Query for server state management with caching and background updates
- **Charts**: Recharts for financial data visualization
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Server**: Express.js with TypeScript for REST API endpoints
- **Development**: tsx for TypeScript execution in development mode
- **Database Schema**: Drizzle ORM with PostgreSQL for type-safe database operations
- **Storage**: In-memory storage implementation with interface for easy database integration
- **Authentication**: Mock authentication with magic link flow (demo mode)
- **API Design**: RESTful endpoints with proper error handling and request/response logging

### Database Design
- **Users**: Profile management with currency preferences
- **Accounts**: Multiple account types (cash, credit, brokerage, savings, loan) with institution linking
- **Transactions**: Categorized financial transactions with merchant and notes
- **Budgets**: Monthly budget tracking by category with spent amount monitoring
- **Holdings**: Investment portfolio with quantity, price, and cost basis tracking
- **Goals**: Financial goals with target amounts, current progress, and monthly contributions

### UI/UX Architecture
- **Design System**: Consistent design tokens with CSS variables for theming
- **Accessibility**: WCAG AA compliance with keyboard navigation and screen reader support
- **Responsive Design**: Mobile-first approach with breakpoint-based layouts
- **Theme Support**: Dark theme default with light theme toggle capability
- **Command Palette**: Keyboard shortcuts (Cmd/Ctrl+K) for quick navigation and actions
- **Layout**: Sidebar navigation with responsive mobile drawer

### Development Setup
- **Build Process**: Vite for frontend bundling, esbuild for backend production builds
- **Type Safety**: Shared TypeScript schemas between frontend and backend
- **Code Quality**: ESLint and Prettier integration (referenced in requirements)
- **Path Aliases**: Configured for clean imports (@/, @shared/, @assets/)

## External Dependencies

### Database & ORM
- **@neondatabase/serverless**: Serverless PostgreSQL database connection
- **drizzle-orm**: Type-safe ORM for database operations
- **drizzle-kit**: Database migration and schema management tools

### UI & Styling
- **@radix-ui/***: Comprehensive set of accessible UI primitives
- **tailwindcss**: Utility-first CSS framework for styling
- **class-variance-authority**: Type-safe component variants
- **clsx & tailwind-merge**: Conditional CSS class composition

### State & Data Management
- **@tanstack/react-query**: Server state management with caching
- **zustand**: Lightweight client-side state management
- **react-hook-form**: Performant form handling
- **@hookform/resolvers**: Form validation integration
- **zod**: Runtime type validation and schema definition

### Charts & Visualization
- **recharts**: React charting library for financial data visualization
- **embla-carousel-react**: Touch-friendly carousel component

### Development & Build Tools
- **vite**: Fast development server and build tool
- **@vitejs/plugin-react**: React integration for Vite
- **tsx**: TypeScript execution for development
- **esbuild**: Fast JavaScript bundler for production

### Session Management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### Utility Libraries
- **date-fns**: Date manipulation and formatting
- **nanoid**: Unique ID generation
- **cmdk**: Command palette implementation