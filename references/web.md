# Web and frontend projects

For React, Vue, Svelte, Next.js, Remix, and other web frameworks, contextualize both component behavior and build/runtime evidence.

## Consider

- component tree, data flow, state ownership, props drilling vs context;
- rendering strategy: SSR, SSG, ISR, CSR, streaming, edge;
- routing: file-based, config-based, dynamic params, middleware;
- client state: React Query, SWR, Zustand, Redux, signals;
- server state: API routes, server actions, loaders, actions;
- bundling: code splitting, chunking, tree shaking, module federation;
- performance: Core Web Vitals, hydration, suspense boundaries;
- accessibility: semantic HTML, ARIA, focus management, testing.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended component logic | runtime behavior, hydration |
| TypeScript / type checking | type safety at compile time | runtime type correctness |
| Unit tests (Vitest, Jest) | isolated component behavior | integration, browser behavior |
| Component tests (RTL, Testing Library) | user-facing behavior in JSDOM | real browser, network, perf |
| E2E tests (Playwright, Cypress) | full user flows in browser | all environments, all users |
| Lighthouse / WebPageTest | lab performance metrics | real user conditions |
| RUM / field data | real user experience | why it's slow |
| Bundle analysis | chunk sizes, duplicates | runtime performance |

State which class each claim rests on. Never infer real-user performance from bundle size alone. Never claim accessibility compliance from automated checks alone.

## Framework-specific notes

- **Next.js**: distinguish server/client components, inspect `next.config.js`, middleware, `generateStaticParams`.
- **React Server Components**: track what crosses the network boundary; serialization limits.
- **Remix**: loaders/actions, resource routes, progressive enhancement.
- **TanStack Query / SWR**: cache keys, invalidation, deduping, stale-while-revalidate.
