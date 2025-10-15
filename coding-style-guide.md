# React TypeScript - Coding Style Guide

This guide serves as the foundation for maintaining consistency and quality
across React TypeScript applications. All contributors should familiarize
themselves with these patterns and conventions.

A comprehensive guide to the architecture, patterns, and conventions for
building modern, scalable React applications with TypeScript and Next.js.

## Table of Contents

1. [Overall Folder Structure](#overall-folder-structure)
2. [CORE / UI Pattern](#core--ui-pattern)
3. [State Management & Store Structure](#state-management--store-structure)
4. [Styling](#styling)

---

## Overall Folder Structure

The project follows a modular architecture with clear separation of concerns:

```
app/
├── app/                    # Next.js App Router pages and layouts
├── components/             # Shared React components
├── core/                   # Business logic, state, and utilities
├── ui/                     # Presentational components and UI library
├── lib/                    # External service integrations
├── hooks/                  # Custom React hooks
├── providers/              # React context providers
├── stores/                 # Additional Zustand stores
├── types/                  # TypeScript type definitions
└── public/                 # Static assets
```

### Key Architectural Principles

- **Domain-driven structure**: Code is organized by feature/domain
- **Separation of concerns**: business logic (`core`) and presentation (`ui`)
- **Modular design**: Each module has its own types, hooks, and utilities
- **Single responsibility**: Each module has a clear, focused purpose

---

## CORE / UI Pattern

Strict separation between business logic and presentation:

### CORE (`/core`)

**Purpose**: Contains all business logic, state management, and domain-specific
code

**Structure**:

- `constants/` - Application constants and configuration
- `hooks/` - Business logic hooks (data fetching, calculations, business rules)
- `lib/` - Utility functions and external service wrappers
- `providers/` - Context providers for state management
- `services/` - API clients and external service integrations
- `stores/` - Zustand state stores
- `types/` - TypeScript type definitions
- `utils/` - Pure utility functions

### UI (`/ui`)

**Purpose**: Pure React components focused on presentation and user interaction

**Structure**:

- `components/` - Reusable UI components
- `styles/` - CSS and styling files
- Re-exports commonly used core functionality for convenience

### Usage Pattern

```typescript
// ✅ Good: UI component using core logic
import { useAppStore } from '@/core/stores/app';
import { useBusinessLogic } from '@/core/hooks/business/logic';

export function AppComponent() {
  const selectedItem = useAppStore((state) => state.selectedItem);
  const calculations = useBusinessLogic(); // Business logic hook

  return (
    <div className="flex flex-col gap-4 p-4">
      {/* Pure presentation logic */}
    </div>
  );
}
```

### Module Paths

```json
{
  "paths": {
    "@/core": ["./core"],
    "@/core/*": ["./core/*"],
    "@/ui": ["./ui"],
    "@/ui/*": ["./ui/*"]
  }
}
```

---

## State Management & Store Structure

**Zustand** for state management with a domain-driven store architecture.

### Store Architecture

All stores follow a consistent pattern with:

- **State**: Data and loading states
- **Actions**: Functions to modify state
- **Selectors**: Computed values and data access patterns
- **Types**: TypeScript interfaces for type safety

### When to Use Zustand vs useState

Understanding when to use global state (Zustand) versus local component state
(useState) is crucial for maintainable architecture.

#### Use Zustand When:

**1. State Needs to be Shared Across Multiple Components**

```typescript
// ✅ Good: App state used across multiple components
const useAppStore = create(set => ({
  selectedItem: null,
  viewMode: "list",
  filterType: "all",
  setSelectedItem: item => set({ selectedItem: item }),
}));

// Used in: Header, Sidebar, MainContent, etc.
```

**2. State Should Persist Across Component Unmounts**

```typescript
// ✅ Good: User preferences that should survive navigation
const useUserPreferencesStore = create(
  persist(
    set => ({
      theme: "dark",
      defaultView: "grid",
      appSettings: {
        /* ... */
      },
    }),
    { name: "user-preferences" }
  )
);
```

**3. Complex State Logic with Multiple Related Values**

```typescript
// ✅ Good: Complex app state with interdependent values
const useAppStore = create((set, get) => ({
  // State
  filters: {},
  sortBy: "name",
  sortOrder: "asc",
  pagination: { page: 1, pageSize: 25 },

  // Complex actions that update multiple related values
  setFilters: newFilters => {
    const { filters } = get();
    const updatedFilters = { ...filters, ...newFilters };

    set({
      filters: updatedFilters,
      pagination: { ...get().pagination, page: 1 }, // Reset pagination
      isDataStale: true,
    });
  },
}));
```

**4. State Accessed by Deeply Nested Components**

```typescript
// ✅ Good: Avoid prop drilling for deeply nested state
// Instead of passing through 5+ component levels:
function DeepNestedComponent() {
  const activeItem = useAppStore(state => state.activeItem);
  // Direct access without prop drilling
}
```

**5. State That Needs to Survive Route Changes**

```typescript
// ✅ Good: App state persists when navigating between pages
const useAppStore = create(
  persist(
    set => ({
      selectedWorkspace: null,
      appLayout: [],
      // State survives navigation between /home, /settings, /profile
    }),
    { name: "app-session" }
  )
);
```

#### Use useState When:

**1. Purely Local Component State**

```typescript
// ✅ Good: Modal open/close state only relevant to this component
function ConfirmModal() {
  const [isOpen, setIsOpen] = useState(false);
  const [isLoading, setIsLoading] = useState(false);

  return (
    <Modal open={isOpen} onOpenChange={setIsOpen}>
      {/* Modal content */}
    </Modal>
  );
}
```

**2. Form Input State (Before Submission)**

```typescript
// ✅ Good: Temporary form state before committing to global store
function CreateItemForm() {
  const [itemName, setItemName] = useState("");
  const [description, setDescription] = useState("");
  const [errors, setErrors] = useState({});

  const submitItem = () => {
    // Validate and then commit to global store
    if (isValid) {
      useItemsStore.getState().createItem({
        name: itemName,
        description: description,
      });
    }
  };
}
```

**3. UI State (Animations, Hover, Focus)**

```typescript
// ✅ Good: Hover state for visual feedback
function ItemCard({ item }) {
  const [isHovered, setIsHovered] = useState(false);

  return (
    <div
      onMouseEnter={() => setIsHovered(true)}
      onMouseLeave={() => setIsHovered(false)}
      className={isHovered ? 'shadow-lg' : ''}
    >
      {item.title}
    </div>
  );
}
```

**4. Computed State Derived from Props**

```typescript
// ✅ Good: State derived from props, no need for global store
function ContentRenderer({ rawData, renderType }) {
  const [processedData, setProcessedData] = useState([]);

  useEffect(() => {
    setProcessedData(transformData(rawData, renderType));
  }, [rawData, renderType]);

  return <Display data={processedData} />;
}
```

**5. Component-Specific Loading/Error States**

```typescript
// ✅ Good: Loading state specific to this component's operation
function ItemSelector() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  const loadItems = async () => {
    setIsLoading(true);
    try {
      const items = await fetchItems();
      // Update global store with results
      useItemsStore.getState().setItems(items);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };
}
```

#### Decision Framework

Ask these questions to decide between Zustand and useState:

1. **Scope**: Is this state used by multiple components? → **Zustand**
2. **Lifetime**: Should this state survive component unmounts? → **Zustand**
3. **Complexity**: Does this state have complex interdependencies? → **Zustand**
4. **Persistence**: Should this state be saved/restored? → **Zustand**
5. **Performance**: Is this state updated frequently and only affects one
   component? → **useState**

#### Anti-Patterns to Avoid

```typescript
// ❌ Bad: Using Zustand for purely local UI state
const useModalStore = create((set) => ({
  isConfirmModalOpen: false,
  isDeleteModalOpen: false,
  isEditModalOpen: false,
  // This should be local useState in each component
}));

// ❌ Bad: Using useState for shared state (prop drilling)
function App() {
  const [selectedItem, setSelectedItem] = useState(null);
  return (
    <Layout>
      <Sidebar item={selectedItem} />
      <MainContent item={selectedItem} setItem={setSelectedItem} />
    </Layout>
  );
}

// ❌ Bad: Mixing concerns in a single store
const useMixedStore = create((set) => ({
  // Global state
  user: null,
  activeItem: null,

  // Should be local state
  isModalOpen: false,
  inputValue: '',
}));
```

### Store Directory Structure

```
core/stores/
├── app/                  # App-specific stores
│   ├── filters/          # Filter state management
│   ├── layout/           # Layout configuration
│   └── navigation/       # Navigation state
├── data/                 # Data management stores
│   ├── items/            # Item metadata and state
│   ├── queries/          # Query state and caching
│   └── cache/            # Data caching layer
├── ui/                   # UI state stores
│   ├── theme/            # Theme and appearance
│   ├── preferences/      # User preferences
│   └── modals/           # Modal state management
├── session/              # Session management
└── index.ts              # Store exports
```

### Store Catalog Example

| Store                | Purpose                            | Persistence    | Key Features                               |
| -------------------- | ---------------------------------- | -------------- | ------------------------------------------ |
| **App Store**        | App configuration and state        | ✅ Persisted   | Filters, layout, active views              |
| **Data Store**       | Data fetching and caching          | ❌ Memory only | Query results, cache management            |
| **Items Store**      | Item metadata and configuration    | ✅ Persisted   | Item lists, metadata, user preferences     |
| **User Preferences** | User settings and customizations   | ✅ Persisted   | Theme, defaults, UI preferences            |
| **Navigation Store** | Current route and navigation state | ❌ Memory only | Active page, breadcrumbs                   |
| **Session Store**    | User session data                  | ✅ Persisted   | Authentication, session management         |
| **UI Store**         | UI component configurations        | ✅ Persisted   | Component layout, settings, customizations |

### Store Pattern Example

```typescript
// store.ts - Zustand store with devtools and optional persistence
export const useAppStore = create<AppStore>()(
  devtools(
    persist(
      (set, get) => ({
        // State
        viewMode: "grid",
        selectedItems: [],
        filters: {},

        // Actions
        setViewMode: mode => set({ viewMode: mode }),
        setSelectedItems: items => set({ selectedItems: items }),
        updateFilter: (key, value) =>
          set(state => ({
            filters: { ...state.filters, [key]: value },
          })),

        // Complex actions
        resetApp: () =>
          set({
            viewMode: "grid",
            selectedItems: [],
            filters: {},
          }),
      }),
      {
        name: "app-store",
        partialize: state => ({
          viewMode: state.viewMode,
          selectedItems: state.selectedItems,
        }),
      }
    )
  )
);

// selectors.ts - Computed values and complex selectors
export const selectFilteredData = (state: AppStore) => {
  const { data, filters } = state;
  return applyFilters(data, filters);
};

// types.ts - TypeScript interfaces
export interface AppStore extends AppState, AppActions {}

export interface AppState {
  viewMode: string;
  selectedItems: string[];
  filters: Record<string, any>;
}

export interface AppActions {
  setViewMode: (mode: string) => void;
  setSelectedItems: (items: string[]) => void;
  updateFilter: (key: string, value: any) => void;
  resetApp: () => void;
}
```

### Store Usage Patterns

```typescript
// ✅ Direct store access
const viewMode = useAppStore(state => state.viewMode);

// ✅ Multiple values with useShallow for performance
const { viewMode, filters } = useAppStore(
  useShallow(state => ({
    viewMode: state.viewMode,
    filters: state.filters,
  }))
);

// ✅ Actions
const { setViewMode, updateFilter } = useAppStore();

// ✅ Computed selectors
const filteredData = useAppStore(selectFilteredData);
```

---

## Styling

Tailwind CSS and CSS custom properties for theming and customization.

### Styling Stack

- **Tailwind CSS**: Utility-first CSS framework
- **CSS Custom Properties**: Theme variables and design tokens
- **Class Variance Authority (CVA)**: Component variants

### Theme System

#### CSS Custom Properties Structure

```css
:root {
  /* Core brand colors */
  --primary: rgb(59, 130, 246);
  --primary-light: rgb(147, 197, 253);
  --secondary: rgb(99, 102, 241);

  /* Semantic colors */
  --success: rgb(34, 197, 94);
  --warning: rgb(251, 146, 60);
  --error: rgb(239, 68, 68);
  --info: rgb(14, 165, 233);

  /* Status colors */
  --accent-primary: rgb(59, 130, 246);
  --accent-secondary: rgb(168, 85, 247);
  --accent-tertiary: rgb(236, 72, 153);
  --status-active: rgb(34, 197, 94);
  --status-inactive: rgb(239, 68, 68);

  /* Background and surfaces */
  --background: rgb(255, 255, 255);
  --surface: rgb(249, 250, 251);
  --card: rgb(255, 255, 255);

  /* Text colors */
  --text-primary: rgb(17, 24, 39);
  --text-secondary: rgb(107, 114, 128);
  --text-muted: rgb(156, 163, 175);
}

.dark {
  /* Dark mode overrides */
  --background: rgb(9, 9, 11);
  --surface: rgb(24, 24, 27);
  --card: rgb(39, 39, 42);
  --text-primary: rgb(250, 250, 250);
  --text-secondary: rgb(161, 161, 170);
  /* ... */
}
```

#### Tailwind Configuration

```typescript
// tailwind.config.ts
const config: Config = {
  content: [
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
    "./ui/**/*.{js,ts,jsx,tsx,mdx}",
    "./core/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  darkMode: "class",
  theme: {
    extend: {
      colors: {
        // CSS custom properties integration
        background: "var(--background)",
        surface: "var(--surface)",
        primary: {
          DEFAULT: "var(--primary)",
          light: "var(--primary-light)",
        },
        // Status colors
        "accent-primary": "var(--accent-primary)",
        "accent-secondary": "var(--accent-secondary)",
        "status-active": "var(--status-active)",
        "status-inactive": "var(--status-inactive)",
      },
    },
  },
};
```

### Component Styling Patterns

#### 1. Utility Classes with Semantic Naming

```typescript
// ✅ Good: Semantic utility classes
<div className="flex flex-col h-full bg-surface rounded-lg p-4">
  <div className="text-status-active font-mono tabular-nums">
    {formatNumber(value)}
  </div>
</div>
```

#### 2. Responsive Design

```typescript
// ✅ Good: Mobile-first responsive design
<div className="
  grid
  grid-cols-1
  md:grid-cols-2
  lg:grid-cols-3
  xl:grid-cols-4
  gap-4
  p-4
">
  {/* Grid items */}
</div>
```

#### 3. Dark Mode Support

```typescript
// ✅ Good: Dark mode variants
<div className="border-gray-200 dark:border-gray-700">
  <div className="bg-gray-50 dark:bg-gray-900">
    <span className="text-gray-900 dark:text-gray-100">
      Content
    </span>
  </div>
</div>
```

#### 4. Component Variants with CVA

```typescript
import { cva, type VariantProps } from 'class-variance-authority';

const cardVariants = cva(
  'rounded-lg border transition-all duration-200',
  {
    variants: {
      variant: {
        default: 'bg-card border-gray-200 dark:border-gray-800',
        elevated: 'bg-card border-gray-200 shadow-lg dark:border-gray-800',
        outlined: 'bg-transparent border-2 border-primary',
      },
      size: {
        sm: 'p-3',
        default: 'p-4',
        lg: 'p-6',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
);

export interface CardProps extends VariantProps<typeof cardVariants> {
  children: React.ReactNode;
}

export function Card({ variant, size, children }: CardProps) {
  return <div className={cardVariants({ variant, size })}>{children}</div>;
}
```

### Content Display Styling

```typescript
// ✅ Good: Consistent content display styling
<div className="space-y-4">
  {/* Content cards */}
  <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
    <div className="bg-card rounded-lg p-6">
      <div className="text-text-secondary text-sm mb-2">Total Items</div>
      <div className="text-2xl font-bold text-status-active font-mono tabular-nums">
        1,234
      </div>
    </div>
  </div>

  {/* Content with consistent spacing */}
  <div className="bg-card rounded-lg p-6">
    <h3 className="text-lg font-semibold mb-4">Content Overview</h3>
    <ContentDisplay data={data} />
  </div>
</div>
```

### File Organization

```
ui/styles/
├── index.css          # Main styles entry point
└── theme.css          # Theme variables and overrides

app/
└── globals.css        # Global styles and Tailwind imports
```

### Styling Best Practices

1. **Use semantic color names**: `text-status-active` instead of
   `text-green-500`
2. **Leverage CSS custom properties**: Enable easy theming and dark mode
3. **Mobile-first responsive**: Start with mobile styles, add larger breakpoints
4. **Consistent spacing**: Use Tailwind's spacing scale consistently
5. **Typography scale**: Use consistent font sizes and line heights
6. **Component variants**: Use CVA for complex component styling logic
7. **Tabular numbers**: Use `font-mono tabular-nums` for numerical data
8. **Accessible colors**: Ensure proper contrast ratios for accessibility

---

## Development Guidelines

### Code Organization

- Keep business logic in `core/`
- Keep presentation logic in `ui/`
- Use TypeScript path aliases consistently
- Follow domain-driven folder structure
- Group related functionality together

### State Management

- Use Zustand for shared/persistent state
- Use useState for local component state
- Implement proper TypeScript typing
- Use selectors for computed values
- Persist only necessary state
- Avoid prop drilling with appropriate Zustand stores

### Styling

- Use Tailwind utility classes
- Leverage CSS custom properties for theming
- Implement proper dark mode support
- Use semantic color naming
- Ensure responsive design for all screen sizes
- Maintain consistent spacing and typography

### Performance

- Use `useShallow` for multiple Zustand selections
- Implement proper React memoization where needed
- Optimize bundle size with proper imports
- Use proper TypeScript for better tree shaking
- Lazy load components when appropriate
- Implement virtual scrolling for large data lists

### Data Handling

- Centralize data fetching in core services
- Implement proper error handling
- Use loading states for async operations
- Cache data appropriately
- Validate data at boundaries
- Transform data in core hooks, not in UI components

### TypeScript Best Practices

- Use strict TypeScript settings
- Define interfaces for all data structures
- Avoid `any` types
- Use proper type exports and imports
- Leverage TypeScript for better IDE support
- Document complex types with JSDoc comments

---

## Component Patterns

### Container/Presenter Pattern

```typescript
// Container: Handles business logic and data fetching
// core/hooks/useItemsData.ts
export function useItemsData() {
  const filterType = useAppStore((state) => state.filterType);
  const [data, setData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    fetchItems(filterType).then(setData).finally(() => setIsLoading(false));
  }, [filterType]);

  return { data, isLoading };
}

// Presenter: Pure UI component
// ui/components/ItemsDisplay.tsx
export function ItemsDisplay({ data, isLoading }) {
  if (isLoading) return <Skeleton />;

  return (
    <div className="grid grid-cols-3 gap-4">
      {data.map((item) => (
        <ItemCard key={item.id} item={item} />
      ))}
    </div>
  );
}

// Usage: Combining container and presenter
export function ItemsContainer() {
  const { data, isLoading } = useItemsData();
  return <ItemsDisplay data={data} isLoading={isLoading} />;
}
```

### Compound Components Pattern

```typescript
// Flexible, composable components
export function Table({ children }) {
  return <div className="overflow-x-auto">{children}</div>;
}

Table.Header = function Header({ children }) {
  return <thead className="bg-surface">{children}</thead>;
};

Table.Body = function Body({ children }) {
  return <tbody>{children}</tbody>;
};

Table.Row = function Row({ children }) {
  return <tr className="border-b hover:bg-surface">{children}</tr>;
};

// Usage
<Table>
  <Table.Header>
    <Table.Row>
      <th>Name</th>
      <th>Value</th>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {data.map((row) => (
      <Table.Row key={row.id}>
        <td>{row.name}</td>
        <td>{row.value}</td>
      </Table.Row>
    ))}
  </Table.Body>
</Table>;
```

---

## Testing Considerations

### Unit Testing

- Test business logic in isolation (core functions)
- Test component rendering and user interactions
- Use React Testing Library for component tests
- Mock external dependencies

### Integration Testing

- Test feature workflows end-to-end
- Test store interactions
- Test data fetching and error handling

### Best Practices

- Write tests alongside implementation
- Aim for high coverage of critical paths
- Keep tests simple and focused
- Use descriptive test names

---

## Common Patterns & Recipes

### Data Fetching Pattern

```typescript
// core/hooks/data/useFetchData.ts
export function useFetchData(endpoint: string) {
  const [data, setData] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    setIsLoading(true);
    fetch(endpoint)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setIsLoading(false));
  }, [endpoint]);

  return { data, isLoading, error };
}
```

### Debounced Search Pattern

```typescript
// core/hooks/ui/useDebounce.ts
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage in search component
function SearchInput() {
  const [searchTerm, setSearchTerm] = useState("");
  const debouncedSearch = useDebounce(searchTerm, 500);

  useEffect(() => {
    if (debouncedSearch) {
      performSearch(debouncedSearch);
    }
  }, [debouncedSearch]);
}
```

### Error Boundary Pattern

```typescript
// components/ErrorBoundary.tsx
export class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="p-8 text-center">
          <h2 className="text-xl font-bold text-error">
            Something went wrong
          </h2>
          <button
            onClick={() => this.setState({ hasError: false })}
            className="mt-4 px-4 py-2 bg-primary text-white rounded"
          >
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

When writing code, always follow these patterns and conventions. Prioritize
clean, maintainable code that follows the established architecture patterns.
Remember that consistency across the codebase is more valuable than individual
preferences.
