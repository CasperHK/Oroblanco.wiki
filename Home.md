Oroblanco is a full-stack web development framework built in Ballerina, designed to merge Laravel’s developer-friendly philosophy with Ballerina’s performance and concurrency strengths. It natively integrates with leading JavaScript frontend frameworks—Next.js, Nuxt.js, and SvelteKit—enabling seamless full-stack development, while using TOML for lightweight, human-readable configuration. Oroblanco aims to deliver a high-performance, cloud-native solution for building modern web applications.

## Goals
1. **Unified Full-Stack Experience:** Bridge backend (Ballerina) and frontend (Next.js, Nuxt.js, SvelteKit) with native interoperability.
2. **Performance:** Leverage Ballerina’s compiled execution and concurrency for fast, scalable backends.
3. **Cloud-Native:** Optimize for microservices, serverless, and distributed systems.
4. **Developer Productivity:** Provide intuitive tools and TOML-based configuration for rapid development.
5. **Ecosystem Growth:** Foster a modular, extensible framework with community contributions.

## Key Features
1. **Routing:**
   * Backend routing in Ballerina for APIs and server-side logic.
   * Native integration with frontend routing from Next.js (file-based), Nuxt.js (file-based), and SvelteKit (file-based or endpoint-driven).
   * Example: route.get("/api/users", (req) => userService.listUsers());
2. **ORM (Object-Relational Mapping):**
   * Eloquent-inspired ORM for Ballerina, supporting SQL (PostgreSQL, MySQL) and NoSQL (MongoDB).
   * Prebuilt API endpoints for frontend consumption.
3. **Frontend Integration:**
   * Next.js: SSR/SSG support with Ballerina APIs, leveraging Next’s API routes or Oroblanco’s backend.
   * Nuxt.js: Seamless Vue.js integration with Ballerina-powered server middleware and APIs.
   * SvelteKit: SvelteKit endpoint compatibility with Ballerina services, supporting server-side rendering and static generation.
   * Auto-generated TypeScript definitions for Ballerina APIs to ensure type safety in frontend code.
4. **Templating Engine:**
   * Optional server-side templating for traditional web apps (Blade-like).
   * Preference for frontend rendering via integrated JS frameworks.
5. **Authentication & Authorization:**
   * Built-in auth modules (JWT, OAuth2) with frontend-compatible token management.
   * Preconfigured hooks for Next.js/Nuxt.js/SvelteKit auth libraries (e.g., NextAuth, Nuxt Auth).
6. **Concurrency:**
   * Ballerina’s strands and workers for non-blocking I/O and parallel tasks.
   * Optimized for real-time apps and high-concurrency API backends.
7. **CLI Tooling:**
   * Unified CLI (oroblanco) for backend and frontend scaffolding.
   * Commands like `oroblanco init --frontend next` to set up Next.js integration.