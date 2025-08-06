# MultiVid Downloader

## Overview

This is a full-stack video downloader application that allows users to download videos from multiple social media platforms. The app supports platforms like TikTok, YouTube, Instagram, Twitter, and others, providing a clean web interface for managing downloads with real-time progress tracking.

## User Preferences

Preferred communication style: Simple, everyday language.
Storage capacity: Unlimited
Removed fetch intervals to prevent unhandled rejection errors

## System Architecture

The application follows a modern monorepo structure with clear separation between client and server code:

- **Frontend**: React with TypeScript, using Vite for development and building
- **Backend**: Express.js with TypeScript, providing REST API endpoints
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **UI**: shadcn/ui components with Tailwind CSS for styling
- **State Management**: TanStack React Query for server state management

## Key Components

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite with custom configuration for monorepo setup
- **Routing**: Wouter for lightweight client-side routing
- **UI Library**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens
- **State Management**: TanStack React Query for API calls and caching

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **ORM**: Drizzle ORM for type-safe database queries
- **Database**: PostgreSQL (Neon Database for cloud hosting)
- **Video Processing**: yt-dlp integration for downloading from various platforms
- **Session Management**: connect-pg-simple for PostgreSQL-backed sessions

### Database Schema
The application uses three main tables:
- **Downloads**: Stores download requests, progress, metadata, and status
- **Settings**: User preferences for quality, format, and behavior
- **Statistics**: Tracks usage metrics and platform-specific data

### Storage Strategy
- **Development**: In-memory storage implementation for rapid development
- **Production**: PostgreSQL with Drizzle ORM migrations
- **File Storage**: Local filesystem with configurable download directory

## Data Flow

1. **User Input**: Users paste video URLs into the web interface
2. **URL Processing**: Backend validates URLs and extracts video metadata using yt-dlp
3. **Queue Management**: Downloads are queued with configurable auto-start behavior
4. **Real-time Updates**: Frontend polls for download progress every 2 seconds
5. **File Management**: Completed downloads are stored in the configured directory
6. **Statistics Tracking**: Platform usage and success rates are recorded

## External Dependencies

### Core Technologies
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon Database
- **drizzle-orm**: Type-safe ORM with PostgreSQL dialect
- **@tanstack/react-query**: Powerful data synchronization for React
- **@radix-ui/***: Accessible component primitives for UI
- **yt-dlp**: External dependency for video downloading (system-level)

### Development Tools
- **Vite**: Modern build tool with HMR and optimized bundling
- **TypeScript**: Type safety across the entire stack
- **Tailwind CSS**: Utility-first CSS framework
- **ESBuild**: Fast bundling for production server builds

### Platform Support
The application supports downloads from:
- TikTok
- YouTube
- Instagram
- Twitter/X
- Snapchat
- Pinterest
- Rumble

## Deployment Strategy

### Development Environment
- **Hot Reload**: Vite dev server with Express middleware integration
- **Database**: Uses environment variable DATABASE_URL for connection
- **Storage**: Falls back to in-memory storage if database unavailable

### Production Build
- **Frontend**: Vite builds optimized React bundle to `dist/public`
- **Backend**: ESBuild bundles server code to `dist/index.js`
- **Database**: Drizzle migrations in `migrations/` directory
- **Environment**: Requires DATABASE_URL and yt-dlp system installation

### Scaling Considerations
- **Database**: Uses connection pooling via @neondatabase/serverless
- **File Storage**: Currently local filesystem, can be extended to cloud storage
- **Download Processing**: Single-threaded with potential for worker queue implementation
- **Real-time Updates**: Polling-based, can be upgraded to WebSocket connections

The application is designed for easy deployment to platforms like Replit, with built-in support for development banners and runtime error overlays.