# SvelteKit Supabase Authentication Template

A production-ready, full-stack web application template built with SvelteKit and Supabase, featuring OAuth authentication, user profile management, and a modern UI component library.

## Overview

This template provides a solid foundation for building authenticated web applications with SvelteKit and Supabase. It includes a complete authentication flow, user profile management, and a carefully curated tech stack optimized for developer experience and performance.

## Features

- **OAuth Authentication**: Secure GitHub OAuth integration via Supabase Auth
- **User Profile Management**: Complete CRUD operations for user profiles
- **Type-Safe Database**: Drizzle ORM with PostgreSQL for type-safe database queries
- **Modern UI Components**: shadcn-svelte component library with Tailwind CSS
- **Dark Mode Support**: Built-in theme switching with system preference detection
- **Form Validation**: Zod schema validation for type-safe form handling
- **Server-Side Rendering**: Full SSR support with SvelteKit
- **TypeScript**: End-to-end type safety across the entire application

## Tech Stack

### Core Framework
- **[SvelteKit](https://kit.svelte.dev/)** - The fastest way to build Svelte applications
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript

### Backend & Database
- **[Supabase](https://supabase.com/)** - Open-source Firebase alternative with PostgreSQL
- **[Drizzle ORM](https://orm.drizzle.team/)** - TypeScript ORM for SQL databases
- **[PostgreSQL](https://www.postgresql.org/)** - Robust relational database

### UI & Styling
- **[shadcn-svelte](https://www.shadcn-svelte.com/)** - Beautifully designed component library
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[Lucide Svelte](https://lucide.dev/)** - Icon library
- **[Iconify](https://iconify.design/)** - Unified icon framework

### Validation & Utilities
- **[Zod](https://zod.dev/)** - TypeScript-first schema validation
- **[zod-form-data](https://github.com/airjp73/remix-validated-form)** - Form data validation

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher)
- **pnpm** (v8 or higher) - Package manager
- **Docker Desktop** - Required for local Supabase development
- **Supabase CLI** - For managing local and remote Supabase instances

### Installing Prerequisites

1. **Docker Desktop**: Download from [docker.com](https://docs.docker.com/desktop/install/)
2. **Supabase CLI**: Install via npm or your preferred package manager:
   ```bash
   npm install -g supabase
   ```

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd sveltekit-supabase
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Environment Configuration

Create a `.env.local` file in the root directory based on `.env.example`:

```bash
cp .env.example .env.local
```

Fill in your Supabase credentials and OAuth provider settings.

### 4. Start Local Supabase Instance

Start the local Supabase development environment:

```bash
supabase start
```

This command will:
- Start a local PostgreSQL database
- Initialize Supabase services (Auth, Storage, etc.)
- Provide connection details in the terminal output

The Supabase Studio dashboard will be available at `http://localhost:54323`.

### 5. Run Database Migrations

Apply the database schema:

```bash
supabase db reset
```

Or manually run migrations:

```bash
supabase migration up
```

### 6. Start Development Server

Launch the SvelteKit development server:

```bash
pnpm run dev
```

The application will be available at `http://localhost:5173`.

## Project Structure

```
├── src/
│   ├── lib/
│   │   ├── auth/          # Authentication utilities
│   │   ├── components/    # Reusable UI components
│   │   │   └── ui/        # shadcn-svelte components
│   │   ├── db/            # Database configuration and schema
│   │   └── utils.ts       # Utility functions
│   ├── routes/            # SvelteKit routes
│   │   ├── auth/          # Authentication routes
│   │   │   ├── callback/  # OAuth callback handler
│   │   │   ├── login/     # Login page
│   │   │   └── logout/    # Logout handler
│   │   └── +page.svelte   # Home page
│   ├── hooks.server.ts    # Server-side hooks
│   └── app.css            # Global styles
├── supabase/
│   ├── migrations/        # Database migrations
│   └── config.toml        # Supabase configuration
└── static/                # Static assets
```

## Database Schema

The application uses a simple profile table structure:

```typescript
profile {
  id: uuid (primary key)
  firstName: text
  lastName: text
  email: text
}
```

## Development

### Available Scripts

- `pnpm run dev` - Start development server
- `pnpm run build` - Build for production
- `pnpm run preview` - Preview production build
- `pnpm run check` - Run TypeScript type checking
- `pnpm run lint` - Run ESLint and Prettier checks
- `pnpm run format` - Format code with Prettier
- `pnpm run db:generate` - Generate Drizzle migrations

### Code Quality

The project includes:
- **ESLint** for code linting
- **Prettier** for code formatting
- **TypeScript** for type checking
- **Svelte Check** for Svelte-specific validation

## Deployment

### Deploying to Vercel

This application is optimized for deployment on Vercel with Supabase as the backend.

#### Database Setup

1. Create a new project in the [Supabase Dashboard](https://app.supabase.com)
2. Authenticate with Supabase CLI:
   ```bash
   supabase login
   ```
3. Link your local project to the remote Supabase project:
   ```bash
   supabase link --project-ref <YOUR_PROJECT_REF>
   ```
4. Push your database schema:
   ```bash
   supabase db push
   ```

#### Application Deployment

1. Create a new project on [Vercel](https://vercel.com)
2. Connect your GitHub repository
3. Configure environment variables in Vercel dashboard:
   - `PUBLIC_SUPABASE_URL`
   - `PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - OAuth provider credentials (GitHub Client ID/Secret)
4. Deploy

Vercel will automatically detect SvelteKit and configure the build settings.

### OAuth Configuration

1. Create a GitHub OAuth App in [GitHub Developer Settings](https://github.com/settings/developers)
2. Set the authorization callback URL to: `https://<your-supabase-project>.supabase.co/auth/v1/callback`
3. Add the Client ID and Secret to your Supabase project's authentication settings
4. Update environment variables with your OAuth credentials

## Security Considerations

- Environment variables are never committed to version control
- Supabase handles authentication securely with JWT tokens
- Database queries use parameterized statements via Drizzle ORM
- Server-side validation with Zod schemas
- Row Level Security (RLS) policies should be configured in Supabase

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Resources

- [SvelteKit Documentation](https://kit.svelte.dev/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
- [shadcn-svelte Documentation](https://www.shadcn-svelte.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## Support

For issues, questions, or contributions, please open an issue on the repository.
