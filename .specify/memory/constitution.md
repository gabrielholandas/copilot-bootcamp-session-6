<!--
Sync Impact Report - v1.0.0 (Initial Constitution)
─────────────────────────────────────────────────
Version Change: Initial → 1.0.0
Created: 2026-03-19

Principles Defined:
  1. Test-First Development (NON-NEGOTIABLE)
  2. Code Quality & Consistency
  3. Simplicity & Single Responsibility
  4. UI/UX Consistency
  5. Modular Architecture

Sections Added:
  - Core Principles (5 principles)
  - Technology Stack Constraints
  - Development Workflow
  - Governance

Template Validation:
  ✅ spec-template.md - Reviewed, aligned with principles
  ✅ plan-template.md - Reviewed, has constitution check section
  ✅ tasks-template.md - UPDATED: Changed tests from OPTIONAL to MANDATORY to align with Test-First principle
  ✅ copilot-instructions.md - UPDATED: Added constitution reference as authoritative source
  ✅ Project documentation - Source of principles

Follow-up Items: None
─────────────────────────────────────────────────
-->

# Todo App Constitution

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)

Test-Driven Development is mandatory for all features and changes. Tests MUST be written before or alongside implementation. All code changes require verification through automated tests before being merged.

**Non-negotiable requirements:**
- 80%+ code coverage across all packages (frontend and backend)
- Tests MUST be independent and isolated - no shared state between tests
- Mock external dependencies (API calls, timers, etc.) in unit tests
- Test files MUST be colocated with source files in `__tests__/` directories
- All tests MUST pass before creating pull requests

**Rationale:** Testing ensures reliability, prevents regressions, and serves as living documentation. The colocated test structure keeps related code and tests together for easier navigation and maintenance.

### II. Code Quality & Consistency

All code MUST follow established formatting, naming, and organizational standards enforced through ESLint and documented guidelines. Consistency enables readability, maintainability, and team collaboration.

**Non-negotiable requirements:**
- Use 2 spaces for indentation (JavaScript, JSON, CSS, Markdown)
- camelCase for variables/functions, PascalCase for components/classes, UPPER_SNAKE_CASE for constants
- Import order: external libraries → internal modules → styles (with blank lines between groups)
- No unused variables, proper error handling, no console statements in production
- DRY principle - extract common code into shared functions/components
- SOLID principles applied to component and module design
- All linting errors and warnings MUST be addressed before committing

**Rationale:** Consistent code quality reduces cognitive load, makes code reviews more effective, and prevents common errors. Enforcing standards through tooling ensures compliance.

### III. Simplicity & Single Responsibility

Every module, component, and function MUST have a single, well-defined responsibility. Prefer simple, straightforward implementations over complex ones. Avoid premature optimization.

**Non-negotiable requirements:**
- Each component/function does ONE thing well
- Code MUST be readable and understandable at first glance
- Break complex logic into smaller, understandable functions
- Optimize only when necessary and after profiling
- Clear separation of concerns - components display, services handle business logic

**Rationale:** Simple code is easier to test, debug, and maintain. Single-responsibility prevents cascading changes and makes code more reusable. Premature optimization adds complexity without proven benefit.

### IV. UI/UX Consistency

All user interface elements MUST follow the established design system with Material Design inspiration, consistent spacing, and theming. The interface MUST support both light and dark modes.

**Non-negotiable requirements:**
- Color palette strictly defined for light/dark modes (Halloween theme: orange primary, purple accent)
- 8px grid system for ALL spacing (xs=8px, sm=16px, md=24px, lg=32px, xl=48px)
- Component specifications MUST be followed: card shadows, border radius (8px), hover effects
- Typography scale enforced: system fonts, defined sizes for heading/body/caption
- Single-column layout, max-width 600px, responsive margins
- Theme toggle functionality available and working

**Rationale:** Consistent UI/UX creates a professional, polished user experience. The design system ensures visual harmony and reduces decision fatigue during development.

### V. Modular Architecture

The application MUST maintain clear separation between frontend (React) and backend (Express.js) with well-defined API contracts. Use monorepo structure with npm workspaces for dependency management.

**Non-negotiable requirements:**
- Frontend and backend remain independent packages under `packages/` directory
- API contracts clearly defined and versioned
- No direct database access from frontend
- Services encapsulate API communication
- Shared code extracted to workspace packages when needed
- Each package has its own package.json with explicit dependencies

**Rationale:** Modular architecture enables independent development, testing, and deployment. Clear boundaries prevent tight coupling and make the system more maintainable.

## Technology Stack Constraints

**Frontend:**
- React for UI components
- CSS for styling (no CSS-in-JS libraries)
- Jest with @testing-library/react for testing
- No state management libraries required (use React hooks)

**Backend:**
- Node.js runtime (v16 or higher)
- Express.js for API server
- Jest for testing
- RESTful API design

**Repository:**
- npm workspaces for monorepo management
- npm (v7 or higher) for package management
- Colocated tests in `__tests__/` directories

**Rationale:** Technology choices are intentionally minimal to reduce complexity and focus on fundamentals. This stack is well-supported, widely understood, and suitable for the application scope.

## Development Workflow

**Pre-Development:**
1. Review functional requirements and acceptance criteria
2. Plan implementation approach
3. Identify components and modules needed

**Development Cycle:**
1. Write/update tests for new functionality (TDD)
2. Implement minimal code to pass tests
3. Run linter and fix all issues
4. Verify tests pass locally
5. Refactor while keeping tests green
6. Commit with clear, descriptive messages

**Pre-Commit Requirements:**
- All tests passing
- No linting errors or warnings
- Code follows documented guidelines
- Related tests updated for any modified code

**Code Review:**
- Verify compliance with all principles
- Check test coverage meets 80%+ requirement
- Validate error handling is present and appropriate
- Ensure UI changes match design system

## Governance

This constitution supersedes all other development practices and serves as the authoritative source for project standards. All team members MUST adhere to these principles.

**Amendment Process:**
- Constitution changes require documentation of rationale and impact
- Version bumping follows semantic versioning:
  - MAJOR: Backward-incompatible principle removals or redefinitions
  - MINOR: New principles or materially expanded guidance
  - PATCH: Clarifications, wording fixes, non-semantic refinements
- Last Amended date updated with any changes
- Sync Impact Report prepended to document for each amendment

**Compliance:**
- All pull requests MUST demonstrate compliance with these principles
- Non-compliance issues MUST be addressed before merge
- Exceptions require explicit justification and documentation
- Regular reviews to ensure principles remain relevant and practical

**Documentation:**
- Detailed guidelines available in `docs/` directory:
  - `docs/coding-guidelines.md` - Code style and quality principles
  - `docs/functional-requirements.md` - Feature requirements and scope
  - `docs/testing-guidelines.md` - Testing strategy and best practices
  - `docs/ui-guidelines.md` - Design system and component specifications
  - `docs/project-overview.md` - Architecture and technology overview

**Version**: 1.0.0 | **Ratified**: 2026-03-19 | **Last Amended**: 2026-03-19
