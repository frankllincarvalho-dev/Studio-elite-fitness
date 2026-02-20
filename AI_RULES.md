# AI Development Rules - Elite Fitness Studio

This document outlines the technical stack and development standards for the Elite Fitness Studio application.

## Tech Stack
- **Framework**: React 19 with TypeScript for type-safe, modern UI development.
- **Build Tool**: Vite for fast development and optimized production builds.
- **Styling**: Tailwind CSS v4 using the `@theme` configuration for a consistent design system.
- **Routing**: React Router v7 for client-side navigation and deep linking.
- **Animations**: `motion` (formerly framer-motion) for smooth, performant UI transitions.
- **Icons**: Lucide React for a consistent and lightweight icon set.
- **SEO**: React Helmet Async for managing document head tags and metadata.
- **AI Integration**: Google Generative AI (Gemini) for intelligent features.
- **Backend**: Express with Better-SQLite3 for lightweight data persistence (where applicable).

## Library Usage Rules

### 1. Styling & Design
- **Always** use Tailwind CSS utility classes for styling.
- **Avoid** writing custom CSS in `index.css` unless defining theme variables or global base styles.
- Use the predefined theme colors: `brand-primary` (Gold), `brand-secondary` (Black), and `brand-accent` (Dark Gray).

### 2. Components & Icons
- Use **Lucide React** for all iconography. Do not import other icon libraries.
- Create small, focused components in `src/components/`.
- Use `motion` for any entry animations or interactive state transitions.

### 3. Routing & Navigation
- All routes must be defined in `src/App.tsx` using the `ROUTES` constant from `src/constants.ts`.
- Use the `Link` component from `react-router-dom` for internal navigation.

### 4. SEO & Metadata
- Every page component must include the `SEO` component from `src/components/SEO.tsx`.
- Titles and descriptions should be localized and relevant to the page content.

### 5. State Management
- Prefer React's built-in `useState` and `useEffect` for local state.
- For global configuration, use `src/constants.ts`.

### 6. Code Quality
- Maintain strict TypeScript types. Avoid using `any`.
- Follow the existing project structure: `src/pages/` for route-level components and `src/components/` for reusable UI elements.