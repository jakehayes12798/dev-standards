---
name: angular-standards
description: Angular and TypeScript standards for modern (v19+) applications. Use when writing or reviewing Angular components, templates, services, forms, routing or state, or TypeScript in a front-end project.
---

# Angular and TypeScript standards

These assume Angular v19 or later, where standalone is the default. On an older version, upgrade first rather than adding compatibility shims. Check API stability against the version in use before relying on a newer feature.

## Precedence

These are the owner's current standards, and they are updated more often than most project documents. Where they disagree with a project's own written standards (an `AGENTS.md`, `CLAUDE.md`, `docs/standards` folder, `CONTRIBUTING` file or similar), follow these. Where these are silent, follow the project.

Three limits:

1. An explicit instruction from the user in the conversation beats everything, including this file.
2. A rule that the project's tooling enforces (an analyzer, linter, formatter, required file layout or CI check) is followed even when it disagrees with this file, because breaking it fails the build. Say so, so the tooling or this file can be changed.
3. Never pick a side silently. When you follow these over a project's written standard, or defer to enforced tooling over these, say so in one line and name both rules, so the owner can update whichever is out of date.

## TypeScript

- Turn on strict mode (`strict`, plus `noImplicitOverride` and `noUncheckedIndexedAccess`) and keep it on.
- Prefer inference when the type is obvious; annotate public function signatures and exports.
- Avoid `any`. Use `unknown` for an uncertain value and narrow it. Validate data from outside (HTTP, storage, `postMessage`) at the boundary instead of casting it.
- Prefer `readonly`, `as const` and discriminated unions over loose strings and flags.
- Turn on strict templates (`strictTemplates`) so template type errors fail the build.

## Components

- Standalone components only. Do not set `standalone: true`, since it is the default.
- Keep components small, with one responsibility. Move logic into services or pure functions.
- Use `input()`, `output()` and `model()` instead of the decorators.
- Use `computed()` for derived state and `effect()` sparingly, for side effects only (never to copy one signal into another).
- Set `changeDetection: ChangeDetectionStrategy.OnPush`.
- Put host bindings and listeners in the `host` object of the decorator, not `@HostBinding` or `@HostListener`.
- Use `class` and `style` bindings, not `ngClass` or `ngStyle`.
- Inline small templates. For external templates and styles use paths relative to the component file.
- Prefer reactive forms (typed) over template-driven ones.
- Use `NgOptimizedImage` for static images (it does not work for inline base64).

## Templates

- Keep templates simple. Move logic into `computed()` values or the class.
- Use built-in control flow (`@if`, `@for`, `@switch`), not `*ngIf`, `*ngFor` or `*ngSwitch`. Every `@for` needs a `track` expression that identifies the item (an id, not the index unless the list is static).
- Handle observables with the `async` pipe or `toSignal`, not manual `subscribe` in the component.
- Templates can't reach globals such as `new Date()`. Expose what you need from the class.

## State and RxJS

- Use signals for local and derived state. Use `update` or `set`, never `mutate`.
- Keep state transformations pure.
- Use RxJS for event streams and async flows (debounce, switchMap, retry) and bridge to signals with `toSignal` and `toObservable`. Do not use RxJS as a store for plain state.
- End subscriptions you open yourself with `takeUntilDestroyed()`. A forgotten subscription is a memory leak.
- Never nest `subscribe` calls. Compose with `switchMap`, `concatMap` or `combineLatest`.

## Services

- One responsibility per service. Use `providedIn: 'root'` for singletons.
- Use `inject()` instead of constructor injection.
- Put HTTP in services, not components. Handle cross-cutting concerns (auth headers, error mapping, retry, loading) in interceptors.
- Map server DTOs to the types the UI uses at the service boundary.

## Routing and performance

- Lazy-load feature routes. Use route-level guards and resolvers for access and data needs.
- Set bundle budgets in the build config so a size regression fails CI.
- Defer heavy, below-the-fold content with `@defer`.

## Accessibility

- Pass automated axe checks and meet WCAG 2.1 AA minimums: focus management, color contrast, keyboard operation, ARIA where native semantics are not enough.
- Prefer native elements (`<button>`, `<a>`, `<label>`) over styled `div`s with click handlers.
- Every form control has a label, and errors are announced and tied to the control.
- Automated tools find only part of the problems. Tab through new screens by keyboard before calling them done.

## Security

- Never bind untrusted data to `innerHTML` or call `bypassSecurityTrust*` without a reviewed reason in a comment.
- Keep secrets out of the front-end bundle. Anything shipped to the browser is public.

## Testing

- Test behavior through the rendered component (Angular testing utilities or Testing Library), not private members.
- Fake time and HTTP. Tests are deterministic and independent.
- Cover the signal and form logic that carries rules, not trivial getters.

## Structure

- Group by feature (`orders/`, `customers/`), with role-named files inside (`order-list.component.ts`, `order.service.ts`). Share through a small `shared/` area and avoid a catch-all `utils/`.
- Use the project linter (`angular-eslint`) and a formatter, and let them end style debates.
