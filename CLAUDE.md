# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React + TypeScript + Vite starter template using React 19.2.0. The project uses **rolldown-vite** (a Rolldown-powered Vite variant) instead of standard Vite, which is specified in package.json as an override.

## Development Commands

- `npm run dev` - Start development server with HMR
- `npm run build` - Type-check with TypeScript and build for production
- `npm run lint` - Run ESLint on the codebase
- `npm run preview` - Preview production build locally

## Tech Stack

- **React 19.2.0** with React DOM

- **TypeScript 5.9.3**
- **Vite** (rolldown-vite@7.2.2) - Build tool using Rolldown instead of Rollup
- **SWC** - Used via @vitejs/plugin-react-swc for Fast Refresh
- **ESLint** with TypeScript support, React Hooks rules, and React Refresh rules

## Project Structure

Simple single-component application:

- [src/main.tsx](src/main.tsx) - Entry point, renders App component in StrictMode
- [src/App.tsx](src/App.tsx) - Main application component
- [src/assets/](src/assets/) - Static assets (images, etc.)
- [public/](public/) - Public static files served at root

## Key Configuration Files

- [vite.config.ts](vite.config.ts) - Minimal Vite config with React SWC plugin
- [eslint.config.js](eslint.config.js) - ESLint v9 flat config with TypeScript and React rules
- [tsconfig.json](tsconfig.json) - Base TypeScript configuration
- [tsconfig.app.json](tsconfig.app.json) - App-specific TypeScript config
- [tsconfig.node.json](tsconfig.node.json) - Node/build-specific TypeScript config

## Important Notes

- **Rolldown-Vite**: This project uses `rolldown-vite` instead of standard Vite. Rolldown is a Rust-based bundler that's compatible with Vite's plugin ecosystem but may have some behavioral differences from standard Vite.
- **React Compiler**: Not currently compatible with SWC plugin (tracked in vitejs/vite-plugin-react#428)
- **ESLint**: Uses flat config format (ESLint v9+) with recommended rules for JavaScript, TypeScript, React Hooks, and React Refresh

## Coding Standards & Conventions

### TypeScript

- Always use TypeScript for all `.tsx` and `.ts` files
- Enable strict mode (already configured in tsconfig)
- Define explicit types for props, state, and function parameters
- Use interfaces for object types and type aliases for unions/primitives
- Avoid `any` type - use `unknown` if type is truly unknown

### Naming Conventions

- **Components**: PascalCase (e.g., `UserProfile.tsx`)
- **Files**: Match component name for component files, camelCase for utilities
- **Functions**: camelCase (e.g., `handleSubmit`, `fetchUserData`)
- **Constants**: UPPER_SNAKE_CASE for true constants (e.g., `API_BASE_URL`)
- **Interfaces/Types**: PascalCase with descriptive names (e.g., `UserProfileProps`)

### File Organization

```
src/
├── components/       # Reusable UI components
├── pages/           # Page-level components
├── hooks/           # Custom React hooks
├── utils/           # Utility functions
├── types/           # Shared TypeScript types
├── constants/       # Application constants
├── services/        # API and external service integrations
├── contexts/        # React Context providers
├── assets/          # Static assets (images, fonts, etc.)
└── styles/          # Global styles and theme
```

### Code Style

- Use functional components with hooks (no class components)
- Prefer arrow functions for component definitions
- Use destructuring for props
- Keep components small and focused (single responsibility)
- Extract complex logic into custom hooks
- Use early returns to avoid nested conditionals

## Component Patterns

### Component Structure

```tsx
// 1. Imports
import { useState, useEffect } from "react";
import type { ComponentProps } from "./types";

// 2. Types/Interfaces
interface MyComponentProps {
  title: string;
  onSubmit: (data: FormData) => void;
}

// 3. Component
export function MyComponent({ title, onSubmit }: MyComponentProps) {
  // 4. Hooks
  const [state, setState] = useState("");

  // 5. Event handlers
  const handleClick = () => {
    // handler logic
  };

  // 6. Effects
  useEffect(() => {
    // effect logic
  }, []);

  // 7. Render
  return <div>{/* JSX */}</div>;
}
```

### Props Patterns

- Always define prop types with TypeScript interfaces
- Use optional props sparingly - prefer required props with sensible defaults
- Destructure props in function signature
- For many props, consider using a configuration object

### Event Handlers

- Prefix event handler functions with `handle` (e.g., `handleClick`)
- Prefix callback props with `on` (e.g., `onClick`, `onSubmit`)
- Use inline functions sparingly - extract to named handlers for better readability

## State Management

### Local State

- Use `useState` for component-local state
- Use `useReducer` for complex state logic with multiple sub-values
- Keep state as local as possible - lift up only when necessary

### Global State

- Use React Context for app-wide state that doesn't change frequently
- For frequent updates, consider using a state management library (Redux, Zustand, Jotai)
- Avoid prop drilling - use Context or composition patterns

### State Best Practices

- Initialize state with the correct type
- Don't store derived data in state - compute it during render
- Keep state normalized - avoid duplication
- Use state setters with updater functions when new state depends on old state

## Styling Guidelines

### CSS Modules (Recommended)

- Use CSS Modules for component-specific styles
- Name files as `ComponentName.module.css`
- Import and use: `import styles from './Component.module.css'`

### Inline Styles

- Use inline styles sparingly, only for dynamic values
- Prefer CSS classes for static styles

### Styling Best Practices

- Use CSS custom properties (variables) for theming
- Follow BEM or similar naming convention for CSS classes
- Keep styles co-located with components
- Use responsive design patterns (mobile-first approach)
- Ensure accessibility (proper contrast, focus states, etc.)

## Development Workflow

### Git Workflow

- **Main Branch**: `main` - production-ready code
- **Feature Branches**: `feature/description` or `feat/description`
- **Bug Fix Branches**: `fix/description` or `bugfix/description`
- **Hotfix Branches**: `hotfix/description`

### Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:

```
feat(auth): add user login functionality
fix(button): resolve click handler not firing
docs(readme): update installation instructions
```

### Before Committing

1. Run `npm run lint` to check for linting errors
2. Run `npm run build` to ensure code compiles
3. Test your changes locally
4. Write clear, descriptive commit messages

## Testing Guidelines

### Testing Setup

- Testing framework: (To be configured - consider Vitest for Vite projects)
- Testing library: (Consider @testing-library/react for component testing)

### Testing Best Practices

- Write tests for complex business logic
- Test user interactions, not implementation details
- Use meaningful test descriptions
- Follow AAA pattern: Arrange, Act, Assert
- Mock external dependencies
- Aim for good coverage but focus on critical paths

### Test File Organization

- Place test files next to the components they test
- Name test files: `ComponentName.test.tsx` or `ComponentName.spec.tsx`

## Performance Considerations

### React Performance

- Use `React.memo()` for expensive components that re-render frequently
- Use `useMemo()` for expensive calculations
- Use `useCallback()` for functions passed to memoized children
- Lazy load routes and heavy components with `React.lazy()` and `Suspense`
- Avoid inline object/array creation in render (causes unnecessary re-renders)

### Build Performance

- Keep dependencies minimal - audit regularly with `npm ls`
- Use dynamic imports for code splitting
- Optimize images and assets
- Enable tree-shaking by using ES modules

### Bundle Size

- Monitor bundle size with build output
- Use production builds for deployment
- Consider bundle analysis tools (e.g., rollup-plugin-visualizer)

## Troubleshooting

### Common Issues

#### HMR Not Working

- Check if Vite dev server is running
- Verify file changes are saved
- Try restarting the dev server
- Check for syntax errors in the code

#### TypeScript Errors

- Ensure all dependencies have type definitions
- Check tsconfig settings
- Run `npm install` to ensure all packages are installed
- Restart TypeScript language server in your IDE

#### Build Failures

- Clear node_modules and reinstall: `rm -rf node_modules package-lock.json && npm install`
- Check for TypeScript errors: `npm run build`
- Verify all imports are correct
- Check for circular dependencies

#### ESLint Errors

- Run `npm run lint` to see all errors
- Fix auto-fixable issues: `npm run lint -- --fix`
- Check eslint.config.js for rule configuration
- Ensure ESLint plugins are installed

### Rolldown-Vite Specific Issues

- If you encounter bundling issues, check Rolldown documentation
- Some Vite plugins may not be fully compatible with Rolldown
- Report issues to the rolldown-vite project

## Deployment

### Production Build

```bash
npm run build
```

- Output directory: `dist/`
- Optimized and minified production bundle
- Type-checked with TypeScript

### Preview Production Build

```bash
npm run preview
```

- Test production build locally before deployment
- Serves the `dist/` directory

### Deployment Platforms

#### Vercel

```bash
vercel deploy
```

- Automatic detection of Vite project
- Zero configuration needed

#### Netlify

```bash
netlify deploy --prod
```

- Build command: `npm run build`
- Publish directory: `dist`

#### GitHub Pages

- Build the project
- Deploy `dist/` folder to `gh-pages` branch
- Configure base path in vite.config.ts if needed

#### Docker

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
RUN npm install -g serve
CMD ["serve", "-s", "dist", "-l", "3000"]
```

### Environment Variables

- Create `.env` files for different environments
- Prefix with `VITE_` to expose to client: `VITE_API_URL`
- Never commit `.env` files with secrets
- Use platform-specific environment variable management in production

## Contributing Guidelines

### Getting Started

1. Fork the repository
2. Clone your fork: `git clone <your-fork-url>`
3. Install dependencies: `npm install`
4. Create a feature branch: `git checkout -b feature/your-feature`
5. Make your changes
6. Test your changes thoroughly
7. Commit with clear messages
8. Push to your fork
9. Create a Pull Request

### Pull Request Process

1. Ensure all tests pass and code builds successfully
2. Update documentation if needed
3. Follow the code style and conventions
4. Write clear PR description explaining changes
5. Request review from maintainers
6. Address review feedback promptly

### Code Review Guidelines

- Be respectful and constructive
- Focus on code quality, not personal preferences
- Suggest improvements with examples
- Approve when code meets standards

### What to Contribute

- Bug fixes
- New features (discuss in issues first for large features)
- Documentation improvements
- Performance optimizations
- Test coverage improvements

## Additional Resources

### Documentation

- [React Documentation](https://react.dev)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Vite Documentation](https://vitejs.dev)
- [Rolldown Documentation](https://rolldown.rs)

### Learning Resources

- React patterns and best practices
- TypeScript advanced types
- Performance optimization techniques
- Accessibility guidelines (WCAG)

## Project Maintenance

### Dependency Updates

- Review and update dependencies regularly
- Test thoroughly after updates
- Use `npm outdated` to check for updates
- Use `npm audit` to check for security vulnerabilities

### Code Quality

- Run linting regularly
- Maintain consistent code style
- Refactor when code becomes complex
- Keep dependencies minimal and up-to-date

### Documentation

- Keep CLAUDE.md updated with project changes
- Document complex logic and decisions
- Update README.md for user-facing changes
- Add JSDoc comments for utility functions
