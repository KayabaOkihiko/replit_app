# Overview

This is an AI-powered project analysis application built as a full-stack web application. The system allows users to input project details (work type and estimated hours) and receive AI-generated analysis including timeline calculations, relevant constraints, and project recommendations. The application features a clean, modern interface built with React and shadcn/ui components, with a Node.js/Express backend that integrates with OpenAI's API for intelligent project analysis.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built using **React with TypeScript** and follows a component-based architecture:
- **UI Framework**: shadcn/ui components with Radix UI primitives for accessibility
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds

The application uses a single-page design with multiple interactive sections: work type selection, analysis form, real-time process visualization, results display, and analysis history.

## Backend Architecture
The backend follows a **REST API pattern** using Express.js:
- **Framework**: Express.js with TypeScript
- **Development**: tsx for TypeScript execution in development
- **Production**: esbuild for bundling the server code
- **Error Handling**: Centralized error middleware with structured responses
- **Logging**: Custom request/response logging middleware

## Data Storage Solutions
The application uses a **dual storage approach**:
- **Database**: PostgreSQL with Drizzle ORM for schema management and type-safe database operations
- **In-Memory Storage**: MemStorage class for development/testing with pre-seeded constraint data
- **Schema**: Well-defined TypeScript schemas using Zod for validation

Key data entities include Users, Analyses (project analysis results), and Constraints (project limitation rules).

## Authentication and Authorization
Currently implements a **basic user system** with:
- User registration and login capabilities
- Password-based authentication
- Session management with connect-pg-simple for PostgreSQL session storage
- User isolation for analysis history

## External Service Integrations

### OpenAI Integration
- **Purpose**: AI-powered project analysis and recommendations
- **Model**: Uses GPT-5 (latest available model as of August 2025)
- **Processing**: Analyzes work type, hours, and relevant constraints to generate timeline calculations and project recommendations
- **Error Handling**: Graceful fallbacks for API failures

### Document Generation
- **Library**: docx for Microsoft Word document generation
- **Feature**: Export analysis results to downloadable .docx files
- **Content**: Includes project details, constraints, recommendations, and AI analysis

### Database Provider
- **Primary**: Neon Database (PostgreSQL) for production
- **Configuration**: Environment-based connection with DATABASE_URL
- **Migrations**: Drizzle Kit for schema migrations and database management

### Development Tools
- **Replit Integration**: Custom Vite plugins for Replit environment
- **Hot Reload**: Vite HMR for fast development cycles
- **Error Overlay**: Runtime error modal for development debugging

The architecture prioritizes type safety throughout the stack with shared schemas between frontend and backend, ensuring consistent data flow and reducing runtime errors.