# Agent Guidelines for test-civet-again

## Project Overview
This is a React + TypeScript + Vite project that uses Civet, a TypeScript alternative that compiles to JavaScript. The project follows modern React patterns and uses standard tooling for linting and building.

## Build/Test/Lint Commands

### Development
- `npm run dev` - Start development server with hot reload
- `npm run preview` - Preview production build locally

### Build & Quality Checks
- `npm run build` - Type check and build for production
- `npm run lint` - Run ESLint on the codebase
- **Note**: No test framework is currently configured in this project

### Single Test Execution
Since no test framework is configured, you'll need to set one up if testing is required. Common options for React projects include:
- Vitest (`npm install --save-dev vitest @testing-library/react @testing-library/jest-dom`)
- Jest with React Testing Library

## Code Style Guidelines

### Language & File Types
- Primary language: **Civet** (compiles to TypeScript/JavaScript)
- File extensions: `.civet` for components, `.ts` for configs
- JSX is used for React components with React 17+ transform
- All Civet files are processed through Vite with TypeScript preservation

### Import Style
```civet
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './index.css'
```
- Use named imports for React APIs
- Default imports for components
- Group imports: third-party libraries first, then local components, then CSS files
- No file extensions in import paths (handled by bundler)

### Component Structure
```civet
function App() {
  const [count, setCount] = useState(0)

  return (
    <>
      {/* JSX content */}
    </>
  )
}

export default App
```
- Use function components with hooks
- State at the top of component function
- Return JSX fragments or single elements
- Default export components

### TypeScript Configuration
- JSX transform: `"jsx": "react-jsx"`
- Module resolution: `"moduleResolution": "bundler"`
- Target: Modern ES with DOM library
- No explicit type annotations required for simple cases

### ESLint Configuration
- Extends: JavaScript recommended, TypeScript recommended, React Hooks, React Refresh
- Global ignores: `dist/` directory
- Files: `**/*.{ts,tsx}` (includes Civet files via Vite processing)
- ECMAScript 2020 with browser globals

### Vite Configuration
- Plugins: Civet (with TypeScript preservation), React
- Standard Vite setup for React development

### Naming Conventions
- Components: PascalCase (`App`, `CustomButton`)
- Functions/Variables: camelCase (`setCount`, `handleClick`)
- Files: PascalCase for components (`App.civet`), kebab-case for utilities
- CSS Classes: kebab-case following BEM or similar methodology

### Error Handling
- Use React's built-in error boundaries when needed
- Leverage TypeScript for compile-time type safety
- Prefer explicit return types for complex functions

### React Best Practices
- Use `StrictMode` for development
- Leverage hooks for state and side effects
- Keep components small and focused
- Use fragments (`<>...</>`) to avoid wrapper divs

### Civet Specific Notes
- Civet syntax is similar to TypeScript but with some differences
- The project uses `{"ts": "preserve"}` in Vite config to maintain TypeScript types
- Civet files are processed through the same linting pipeline as TypeScript files

## Development Workflow
1. Make changes to `.civet` files
2. Run `npm run lint` to check code quality
3. Run `npm run build` to verify TypeScript compilation
4. Use `npm run dev` for development with hot reload
5. Test changes in browser at development server URL

## Project Structure
```
src/
├── main.civet          # Application entry point
├── App.civet           # Main app component
├── index.css           # Global styles
├── App.css            # Component styles
└── vite-types.d.ts    # Vite type definitions
```

## Adding New Features
- Create new components in separate `.civet` files
- Follow existing import and component patterns
- Use React hooks for state management
- Style with CSS modules or standard CSS imports
- Ensure all changes pass linting and build commands