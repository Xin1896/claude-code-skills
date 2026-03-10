---
name: web-development
description: Full-stack web development with React, Next.js, TypeScript, Tailwind CSS, and modern best practices. Use when building web applications, components, or pages.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(npm *), Bash(npx *), Bash(node *), Bash(pnpm *), Bash(yarn *)
---

# Web Development Skill

Build modern, production-ready web applications using React ecosystem and best practices.

## Tech Stack

### Frontend
- **React 18+**: Hooks, Server Components, Suspense, Concurrent Features
- **Next.js 14+**: App Router, Server Actions, RSC, SSR/SSG/ISR
- **TypeScript**: Strict mode, proper typing, generics
- **Tailwind CSS**: Utility-first, responsive design, dark mode
- **shadcn/ui**: Accessible components built on Radix UI

### State Management
- **React Query / TanStack Query**: Server state
- **Zustand**: Client state (simple)
- **Jotai**: Atomic state management

### Styling
- **Tailwind CSS**: Primary styling approach
- **CSS Modules**: When component isolation needed
- **Framer Motion**: Animations and transitions

## Project Structure (Next.js App Router)

```
src/
├── app/                    # App Router pages
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Home page
│   ├── globals.css        # Global styles
│   └── [route]/           # Dynamic routes
├── components/
│   ├── ui/                # shadcn/ui components
│   └── [feature]/         # Feature components
├── lib/
│   ├── utils.ts           # Utility functions
│   └── api.ts             # API helpers
├── hooks/                 # Custom React hooks
├── types/                 # TypeScript types
└── styles/                # Additional styles
```

## React Best Practices

### Component Patterns
```tsx
// Prefer function components with TypeScript
interface ButtonProps {
  variant?: 'primary' | 'secondary';
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  onClick?: () => void;
}

export function Button({
  variant = 'primary',
  size = 'md',
  children,
  onClick
}: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded-lg font-medium transition-colors',
        variants[variant],
        sizes[size]
      )}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

### Hooks Best Practices
```tsx
// Custom hook pattern
function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = (value: T | ((val: T) => T)) => {
    const valueToStore = value instanceof Function ? value(storedValue) : value;
    setStoredValue(valueToStore);
    window.localStorage.setItem(key, JSON.stringify(valueToStore));
  };

  return [storedValue, setValue] as const;
}
```

### Server Components (Next.js)
```tsx
// app/posts/page.tsx - Server Component (default)
async function PostsPage() {
  const posts = await fetchPosts(); // Direct data fetching

  return (
    <div>
      {posts.map(post => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  );
}

// Client Component when needed
'use client';
function InteractiveComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

## Tailwind CSS Patterns

### Responsive Design
```tsx
<div className="
  grid
  grid-cols-1
  md:grid-cols-2
  lg:grid-cols-3
  gap-4
  p-4
  md:p-6
  lg:p-8
">
```

### Dark Mode
```tsx
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
```

### Custom Animations
```tsx
<div className="
  transform
  transition-all
  duration-300
  hover:scale-105
  hover:shadow-lg
">
```

## Performance Optimization

### Code Splitting
```tsx
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <Skeleton />,
  ssr: false
});
```

### Image Optimization
```tsx
import Image from 'next/image';

<Image
  src="/hero.jpg"
  alt="Hero"
  width={1200}
  height={600}
  priority
  className="object-cover"
/>
```

### Memoization
```tsx
const MemoizedComponent = memo(({ data }: Props) => {
  return <ExpensiveRender data={data} />;
});

const expensiveValue = useMemo(() => computeExpensive(data), [data]);
const stableCallback = useCallback(() => handleClick(id), [id]);
```

## Error Handling

```tsx
// Error Boundary (app/error.tsx)
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen">
      <h2 className="text-xl font-semibold">Something went wrong!</h2>
      <button onClick={() => reset()} className="mt-4 btn-primary">
        Try again
      </button>
    </div>
  );
}
```

## API Routes (Next.js)

```tsx
// app/api/posts/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const posts = await db.post.findMany();
  return NextResponse.json(posts);
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  const post = await db.post.create({ data: body });
  return NextResponse.json(post, { status: 201 });
}
```

## Testing

```tsx
// Component test with React Testing Library
import { render, screen, fireEvent } from '@testing-library/react';

describe('Button', () => {
  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);

    fireEvent.click(screen.getByText('Click me'));

    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

## Common Commands

```bash
# Create Next.js project
npx create-next-app@latest my-app --typescript --tailwind --eslint --app

# Add shadcn/ui
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card dialog

# Development
npm run dev

# Build
npm run build

# Type check
npx tsc --noEmit

# Lint
npm run lint
```

## Anti-Patterns to Avoid

- Don't use `any` type - use proper TypeScript types
- Don't fetch in useEffect for initial data - use Server Components or React Query
- Don't put business logic in components - extract to hooks or utils
- Don't use inline styles - use Tailwind classes
- Don't ignore accessibility - use semantic HTML and ARIA
- Don't skip error boundaries - handle errors gracefully
