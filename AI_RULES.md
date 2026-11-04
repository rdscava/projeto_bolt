# AI Rules - Tech Stack & Library Usage

## Tech Stack

- **React 18** with TypeScript - Core UI library with static typing
- **Vite 5** - Build tool and development server
- **Tailwind CSS 3** - Utility-first CSS framework for all styling
- **shadcn/ui** - Pre-built UI components built on Radix UI
- **@supabase/supabase-js** - Backend-as-a-service for auth, database, and storage
- **lucide-react** - Icon library for consistent visual symbols
- **sonner** - Toast notification library for user feedback
- **ESLint + TypeScript** - Code quality and type safety

## Library Usage Rules

### UI Components & Styling
- **Always use Tailwind CSS classes** for layout, spacing, colors, and design aspects
- **Prefer shadcn/ui components** over custom-styled components when available
- All new components should follow the existing shadcn/ui patterns and Tailwind styling
- Use `lucide-react` icons exclusively - import from `'lucide-react'`

### Supabase Integration
- **Create Supabase client** at `src/integrations/supabase/client.ts`
- **Required environment variables** (must be set in `.env` file):
  - `VITE_SUPABASE_URL` - Supabase project URL
  - `VITE_SUPABASE_ANON_KEY` - Supabase anonymous key
- **Never use `service_role` key** in client-side code - only use the anon key
- **Always supply auth redirect URLs** for OAuth flows using `new URL('/auth/callback', window.location.origin).href`
- **Use `options.redirectTo`** for `signInWithOAuth`, `linkIdentity`, and `signUp` email flows
- **Use `options.emailRedirectTo`** for `signUp`, email `signInWithOtp`, and `resend`

### State & Context
- **Wrap app with SessionContextProvider** for auth state management
- **Import supabase client** from `@/integrations/supabase/client` (or `@/lib/supabaseClient`)
- **Implement auth state monitoring** using `supabase.auth.onAuthStateChange`
- **Add automatic redirects**: authenticated users → main page, unauthenticated → login page

### Error Handling
- **Implement AuthApiError handling utility** for consistent error messages
- **Monitor auth state changes for errors** and clear errors on sign-out
- **Do NOT use the `onError` prop** on Auth UI components (unsupported)

### Database & RLS
- **Enable RLS (Row Level Security) on ALL tables** - mandatory security requirement
- **Grant Data API access explicitly**:
  - `service_role` gets full SELECT, INSERT, UPDATE, DELETE on application tables
  - `authenticated` role gets appropriate CRUD operations based on needs
  - `anon` access only granted when public unauthenticated read is specifically required
- **Create RLS policies** following the principle of least privilege
- **Users can only access their own data** unless public access is specifically required

### Form & Input Handling
- **Use shadcn/ui form components** (Input, Select, Textarea, etc.) for consistent UX
- **Apply Tailwind classes** for form styling and validation states
- **Implement validation** using Zod or similar schema validation library

### Development Workflow
- **Keep routes in `src/App.tsx`** when using React Router
- **Pages go in `src/pages/`** directory
- **Components go in `src/components/`** directory
- **Main/default page is `src/pages/Index.tsx`**
- **Use hot reload** for ordinary source, styling, and asset edits
- **Do NOT restart development server** after ordinary code changes
- **Use `restart_app`** only for dev-server configuration changes or explicit user requests
- **Use `reinstall_and_restart_app`** only for missing/incomplete node_modules or broken dependencies

### Security Best Practices
- **Never expose service_role key** in client-side code or environment files visible to users
- **Always enable RLS** on database tables exposed through Supabase API
- **Follow least privilege** - grant only the operations each role needs
- **Use UUID primary keys** with `gen_random_uuid()` for new tables
- **Grant sequence privileges** only when using SERIAL/identity columns (not with UUID primary keys)