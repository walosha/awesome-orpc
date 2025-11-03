# Awesome ORPC [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of amazing libraries, tools, tutorials, and resources for building type-safe APIs with oRPC.

[oRPC](https://github.com/unnoq/orpc) is a powerful combination of RPC and OpenAPI that makes it easy to build APIs that are end-to-end type-safe and adhere to OpenAPI standards. No code generation required—just pure TypeScript magic! ✨

**Contributions are very welcome!** Please read the [Contributing Guidelines](#contributing) before submitting a PR.

Inspired by [awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs), [awesome-trpc](https://github.com/trpc/awesome-trpc), and the [awesome](https://github.com/sindresorhus/awesome) manifesto.

## Contents

- [Official Resources](#official-resources)
- [Core Packages](#core-packages)
- [Framework Integrations](#framework-integrations)
- [Schema Validators](#schema-validators)
- [Client Libraries](#client-libraries)
- [Developer Tools](#developer-tools)
- [Examples & Playgrounds](#examples--playgrounds)
- [Starter Templates & Boilerplates](#starter-templates--boilerplates)
- [Tutorials & Articles](#tutorials--articles)
- [Videos & Courses](#videos--courses)
- [Community Projects](#community-projects)
- [Plugins & Extensions](#plugins--extensions)
- [Comparisons](#comparisons)
- [Community](#community)
- [Related Projects](#related-projects)

## Official Resources

- [Official Documentation](https://orpc.unnoq.com) - Comprehensive docs with guides and API references
- [GitHub Repository](https://github.com/unnoq/orpc) - Main repository with source code
- [NPM Organization](https://www.npmjs.com/org/orpc) - All official oRPC packages
- [Official Benchmarks](https://github.com/unnoq/orpc-benchmarks) - Performance comparisons with similar libraries
- [Release Notes](https://github.com/unnoq/orpc/releases) - Latest updates and changelogs

## Core Packages

### Server

- [@orpc/server](https://www.npmjs.com/package/@orpc/server) - Core server package for building APIs and implementing contracts
- [@orpc/contract](https://www.npmjs.com/package/@orpc/contract) - Contract-first API development
- [@orpc/openapi](https://www.npmjs.com/package/@orpc/openapi) - Generate OpenAPI specs and handle OpenAPI requests

### Client

- [@orpc/client](https://www.npmjs.com/package/@orpc/client) - Type-safe client for consuming oRPC APIs

### Observability

- [@orpc/otel](https://www.npmjs.com/package/@orpc/otel) - OpenTelemetry integration for monitoring and tracing

## Framework Integrations

### Backend Frameworks

- [@orpc/nest](https://www.npmjs.com/package/@orpc/nest) - Deep integration with NestJS framework
- Server adapters available for:
  - Node.js (built-in)
  - Cloudflare Workers (built-in)
  - Bun (built-in)
  - Deno (built-in)
  - Fastify (native adapter)

### Frontend Frameworks

- [@orpc/react](https://www.npmjs.com/package/@orpc/react) - React utilities and Server Actions integration
- [@orpc/tanstack-query](https://www.npmjs.com/package/@orpc/tanstack-query) - TanStack Query integration (React, Vue, Solid, Svelte, Angular)
- [@orpc/experimental-react-swr](https://www.npmjs.com/package/@orpc/experimental-react-swr) - SWR integration for React
- [@orpc/vue-colada](https://www.npmjs.com/package/@orpc/vue-colada) - Pinia Colada integration for Vue

### Full-Stack Frameworks

- Next.js - Works with App Router and Pages Router, Server Actions support
- TanStack Start - Full integration support
- Nuxt - SSR and client-side support
- SvelteKit - Full-stack TypeScript support
- SolidStart - Reactive full-stack support
- Astro - Static and server-rendered support

## Schema Validators

- [@orpc/zod](https://www.npmjs.com/package/@orpc/zod) - Extended Zod schemas for oRPC
- [@orpc/valibot](https://www.npmjs.com/package/@orpc/valibot) - Valibot schema support with OpenAPI generation
- [@orpc/arktype](https://www.npmjs.com/package/@orpc/arktype) - ArkType schema support with OpenAPI generation
- Standard Schema Support - Works with any standard schema validator out of the box

## Client Libraries

- [@orpc/hey-api](https://www.npmjs.com/package/@orpc/hey-api) - Hey API integration for OpenAPI-based clients
- [MSW oRPC Mock](https://github.com/topics/orpc) - Type-safe mocking with Mock Service Worker

## Developer Tools

### CLI Tools

- Multiple scaffolding tools available in the ecosystem for project setup
- Template generators for various frameworks

### Plugins

- CORSPlugin - Built-in CORS support
- Custom middleware and interceptors support
- Request/response transformation plugins

## Examples & Playgrounds

Official interactive playgrounds (available on StackBlitz or local setup):

- [Next.js Playground](https://orpc.unnoq.com/docs/playgrounds) - Full Next.js integration
- [TanStack Start Playground](https://orpc.unnoq.com/docs/playgrounds) - TanStack Start example
- [Nuxt Playground](https://orpc.unnoq.com/docs/playgrounds) - Vue/Nuxt integration
- [SolidStart Playground](https://orpc.unnoq.com/docs/playgrounds) - SolidJS integration
- [SvelteKit Playground](https://orpc.unnoq.com/docs/playgrounds) - Svelte integration
- [Astro Playground](https://orpc.unnoq.com/docs/playgrounds) - Astro static/SSR example
- [Contract-First Playground](https://orpc.unnoq.com/docs/playgrounds) - Contract-driven development
- [NestJS Playground](https://orpc.unnoq.com/docs/playgrounds) - NestJS integration
- [Cloudflare Worker Playground](https://orpc.unnoq.com/docs/playgrounds) - Edge deployment example
- [Bun WebSocket + OTEL](https://orpc.unnoq.com/docs/playgrounds) - Bun runtime with OpenTelemetry
- [Electron Playground](https://orpc.unnoq.com/docs/playgrounds) - Desktop app integration
- [Browser Extension Playground](https://orpc.unnoq.com/docs/playgrounds) - Chrome/Firefox extension example
- [Vue + Bun Monorepo](https://orpc.unnoq.com/docs/playgrounds) - Community-contributed Vue example

## Starter Templates & Boilerplates
- [orpc hono drissle orm,scalar,postgres turborepo](https://github.com/walosha/orpc-starter-boilerplate) -Production-ready project
- [supastarter Next.js + oRPC](https://supastarter.dev/nextjs-orpc-boilerplate) - Production-ready SaaS boilerplate with auth, billing, and more
- [O3 Stack](https://github.com/topics/orpc) - Fast CLI for creating bleeding-edge Next.js apps with oRPC
- [Full-Stack TypeScript Chat](https://github.com/topics/orpc) - Modern chat application showcase
- [TypeScript Monorepo Template](https://github.com/topics/orpc) - Contract-driven development template
- Community templates for various frameworks and use cases

## Tutorials & Articles

### Getting Started

- [Official Getting Started Guide](https://orpc.unnoq.com/docs/getting-started) - Official tutorial covering basics
- [Typesafe APIs Made Simple with oRPC](https://zuplo.com/learning-center/typesafe-apis-made-simple-with-orpc) - Comprehensive introduction by the creator
- [oRPC: OpenAPI Remote Procedure Call for Type-Safe APIs](https://workos.com/blog/orpc-openapi-remote-procedure-call-for-type-safe-apis) - Deep dive into contract-first development

### Advanced Topics

- [Understanding Contract-First Development](https://orpc.unnoq.com/docs/contract/contract-first) - Official guide on contract-driven APIs
- [OpenAPI Integration Guide](https://orpc.unnoq.com/docs/openapi/openapi-handler) - Working with OpenAPI specs
- [Error Handling Patterns](https://orpc.unnoq.com/docs/server/error-handling) - Type-safe error handling strategies

### Comparisons

- [Understanding the Power of Typesafe APIs](https://www.wisp.blog/blog/understanding-the-power-of-typesafe-apis-in-modern-development) - oRPC vs tRPC comparison

## Videos & Courses

> 📹 *This section is waiting for community contributions! If you've created or found video content about oRPC, please submit a PR.*

## Community Projects

### Open Source Applications

- Full-stack applications built with oRPC (see GitHub topics)
- SaaS starters and templates
- Real-world production examples

### Tools & Utilities

- Schema generators and validators
- Testing utilities with MSW integration
- Development tools and extensions

### Integrations

- Database integrations (Drizzle, Prisma)
- Auth solutions (Better Auth, NextAuth)
- AI SDK integrations for streaming responses

## Plugins & Extensions

### Official Plugins

- **CORSPlugin** - Cross-origin resource sharing support
- **Middleware System** - Custom request/response processing
- **Interceptors** - Client-side request/response interception

### Community Plugins

> 🔌 *This section is waiting for community contributions! Have you built a plugin for oRPC? Share it here!*

## Comparisons

### oRPC vs tRPC

- **OpenAPI Support**: oRPC has first-class OpenAPI support, tRPC requires additional tools
- **Contract-First**: oRPC offers optional contract-first development
- **Performance**: Benchmarks show competitive performance
- **File Handling**: Both support file uploads/downloads with different approaches
- **Server Actions**: Both support React Server Actions

### oRPC vs REST

- **Type Safety**: oRPC provides end-to-end type safety without codegen
- **Documentation**: Automatic OpenAPI spec generation
- **Developer Experience**: Function-like API calls vs manual HTTP requests
- **Standards**: Adheres to OpenAPI standards while providing RPC ergonomics

### oRPC vs GraphQL

- **Complexity**: Simpler mental model than GraphQL schema language
- **Type Safety**: Leverages TypeScript directly without additional schema language
- **Tooling**: Uses standard TypeScript tooling
- **Learning Curve**: Easier for TypeScript developers to adopt

## Community

### Discussion & Support

- [GitHub Discussions](https://github.com/unnoq/orpc/discussions) - Ask questions and share ideas
- [GitHub Issues](https://github.com/unnoq/orpc/issues) - Bug reports and feature requests
- [NPM](https://www.npmjs.com/org/orpc) - Package downloads and versions

### Stay Updated

- [GitHub Releases](https://github.com/unnoq/orpc/releases) - Latest releases and changelogs
- [GitHub Stars](https://github.com/unnoq/orpc/stargazers) - Show your support!
- Follow [@unnoq](https://github.com/unnoq) on GitHub

### Contributing to oRPC

- [Contributing Guide](https://github.com/unnoq/orpc/blob/main/CONTRIBUTING.md) - How to contribute to oRPC
- [Code of Conduct](https://github.com/unnoq/orpc/blob/main/CODE_OF_CONDUCT.md) - Community guidelines

## Related Projects

### Inspiration & Similar Projects

- [tRPC](https://trpc.io) - End-to-end typesafe APIs, inspired oRPC's RPC approach
- [ts-rest](https://ts-rest.com) - Contract-first development, inspired oRPC's contract features
- [Hono](https://hono.dev) - Fast web framework with great TypeScript support
- [Elysia](https://elysiajs.com) - Fast and friendly Bun web framework

### Complementary Tools

- [Zod](https://zod.dev) - TypeScript-first schema validation
- [Valibot](https://valibot.dev) - Modular schema library
- [ArkType](https://arktype.io) - TypeScript runtime validation
- [TanStack Query](https://tanstack.com/query) - Powerful data synchronization
- [OpenTelemetry](https://opentelemetry.io) - Observability framework
- [Drizzle ORM](https://orm.drizzle.team) - TypeScript ORM
- [Better Auth](https://www.better-auth.com) - TypeScript authentication

## Contributing

Contributions are welcome and encouraged! Here's how you can help:

### Adding New Items

1. **Check for duplicates** - Search existing items first
2. **Follow the format** - Use the existing structure and style
3. **Provide context** - Include a brief, clear description
4. **Keep it awesome** - Only add high-quality, maintained resources

### Inclusion Criteria

Items should meet these standards:

- **Quality**: Well-maintained, documented, and useful
- **Relevance**: Directly related to oRPC or its ecosystem
- **Activity**: Active maintenance (updated within the last year for libraries/tools)
- **License**: Open source with clear licensing
- **Completeness**: Working examples, not just concepts or placeholders

### Submission Process

1. Fork this repository
2. Add your item in the appropriate section
3. Use this format: `- [Name](link) - Brief description of what it does`
4. Submit a pull request with a clear description
5. Respond to any feedback from maintainers

### What NOT to Submit

- Closed-source or proprietary tools (unless official)
- Unmaintained or abandoned projects
- Duplicates of existing entries
- Self-promotion without clear value to the community
- Incomplete or placeholder projects

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). By participating, you agree to uphold this code. Please report unacceptable behavior to the repository maintainers.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. See [LICENSE](LICENSE) for details.

---

**[⬆ back to top](#contents)**

*Missing something? Help make this list better by [contributing](https://github.com/yourusername/awesome-orpc)!*
