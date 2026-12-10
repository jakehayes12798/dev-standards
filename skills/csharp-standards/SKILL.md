---
name: csharp-standards
description: C# and .NET standards for writing or reviewing code. Use when creating or changing C# classes, methods, async code, exception handling, dependency injection, DTOs, JSON, SQL access, logging or tests in a .NET project.
---

# C# standards

Each rule gives its reason. Enforce style rules with an `.editorconfig`, analyzers and a formatter (for example StyleCop.Analyzers and CSharpier) so review time goes to design, not spacing. Rules below with no tooling behind them are enforced in review.

## Precedence

These are the owner's current standards, and they are updated more often than most project documents. Where they disagree with a project's own written standards (an `AGENTS.md`, `CLAUDE.md`, `docs/standards` folder, `CONTRIBUTING` file or similar), follow these. Where these are silent, follow the project.

Three limits:

1. An explicit instruction from the user in the conversation beats everything, including this file.
2. A rule that the project's tooling enforces (an analyzer, linter, formatter, required file layout or CI check) is followed even when it disagrees with this file, because breaking it fails the build. Say so, so the tooling or this file can be changed.
3. Never pick a side silently. When you follow these over a project's written standard, or defer to enforced tooling over these, say so in one line and name both rules, so the owner can update whichever is out of date.

## Project setup

- Enable nullable reference types and treat nullable warnings as errors, in a shared `Directory.Build.props`:

  ```xml
  <PropertyGroup>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
    <WarningsAsErrors>nullable</WarningsAsErrors>
    <ImplicitUsings>enable</ImplicitUsings>
    <AnalysisMode>Recommended</AnalysisMode>
  </PropertyGroup>
  ```

- Use file-scoped namespaces. Keep `using` directives sorted, `System` first.
- Braces are always required, even for one-line bodies.
- Add XML doc comments to every public and protected member. Write `<see cref="Foo">Foo</see>` in full rather than the self-closing form.
- Keep a `CHANGELOG.md` and a README that describe what the program does and how it is laid out, and update both with each change.

## Naming and layout

- Types, methods and properties are PascalCase. Parameters and locals are camelCase. Private fields are `_camelCase`. Interfaces start with `I`.
- Suffix every method that returns `Task`, `ValueTask` or `IAsyncEnumerable<T>` with `Async`. `Main` is the exception.
- Member order: constants and fields, constructors, properties, methods; public before private; static before instance within a group. Fields are private; expose data through properties.
- Make a class `sealed` unless it is designed for inheritance.
- Name for the role, never `Helper`, `Manager` or `Utility`. See the `engineering-conventions` skill.

## Types and `var`

- Use `var` only when the type is evident from the right-hand side (`var list = new List<Customer>();`). Otherwise write the type. Where the type is obvious and the declaration is explicit, a target-typed `new()` also works (`List<Customer> list = new();`).
- Use the built-in aliases (`string`, `int`), not `String` or `Int32`.
- Use `decimal` for money and never `double` or `float`. Use `DateTimeOffset` (or UTC `DateTime`) for moments, and `DateOnly` for a calendar day.
- Prefer returning `IReadOnlyList<T>` or `IEnumerable<T>` over exposing `List<T>`.
- Use `required` and `init` for properties that must be set at construction.
- Use records for DTOs and other value-like data. Keep them immutable (positional or `init`). Do not use records for persisted entities that a data layer mutates.

```csharp
public sealed record OrderDto(int OrderId, string CustomerName, decimal Total);
```

## Null handling and pattern matching

- Validate arguments at the boundary: `ArgumentNullException.ThrowIfNull(value);`.
- Prefer pattern matching for null, type and constant checks: `is null`, `is not null`, `is string s`, `is > 0 and < 100`. A relational pattern needs compile-time constants; use ordinary operators when a bound is a runtime value.
- Declare optionality at the point of declaration (`string?`), not at the point of use.

## Strings

- Pass an explicit `StringComparison` or `StringComparer` to every comparison, search and sort. Default to `OrdinalIgnoreCase`; use `Ordinal` where case matters (IDs, hashes, tokens). `==` cannot take one, so use `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)`. Use culture-aware comparison only for text shown to people.
- Parse and format numbers and dates with an explicit culture (usually `CultureInfo.InvariantCulture`).
- Use interpolation (`$"..."`) for formatting. Do not concatenate with `+` in a loop; use `StringBuilder` or `string.Join`.

## Async

- Accept a `CancellationToken` as the last parameter of every method that does I/O, and forward it to every awaited call that takes one. A caller without a token passes `CancellationToken.None` explicitly.
- Never block on async code (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`). Never write `async void` except an event handler.
- Do not wrap async work in `Task.Run` to make it "async". In a server, it only moves work between threads.
- `ConfigureAwait(false)`: do not add it in console apps or ASP.NET Core, which have no synchronization context. Do add it in a reusable library that could be called from a UI framework.
- Await tasks started together with `Task.WhenAll`. Dispose what you create (`await using` for async disposables).

## Exceptions

- Catch the most specific exception you can handle. Do not catch `Exception` except at a terminal boundary (the outermost handler of a request pipeline or worker loop, which logs and translates the failure), for best-effort cleanup that must not mask the original error, or in a filter on specific types that share identical handling (`catch (Exception ex) when (ex is A or B)`). Each use carries a `// why:` comment.
- After logging an exception you cannot recover from, rethrow with `throw;`. Never `throw ex;`, which resets the stack trace.
- Do not use exceptions for ordinary control flow. Use `TryParse`-style APIs and result values for expected failures.
- Do not swallow an exception silently. A `catch` that logs and continues is a decision; say why.

## Logging

- Use structured logging with message templates, not interpolation: `logger.LogInformation("Loaded {Count} records from {Source}", count, source);`. Each named hole becomes a searchable property; interpolation flattens it into a string.
- Log at the start and end of significant operations, row counts after bulk work, and every meaningful branch decision. Log inside every `catch`.
- Never log secrets, tokens or personal data.

## Dependency injection

- Inject dependencies through the constructor into `private readonly` fields, or primary-constructor parameters that are never reassigned (the compiler can't enforce that for you). No property injection, no service locator (`GetService` in business code).
- Depend on an interface where there is a real seam: a second implementation, a test boundary or an external system. Do not create an interface for every class. An interface with exactly one implementation and no test double is noise.
- Use `IHttpClientFactory` for HTTP clients and `IOptions<T>` for configuration. Do not read configuration or environment variables from deep inside classes.
- Inject `TimeProvider` rather than calling `DateTime.UtcNow` in logic you need to test.

## LINQ and loops

- Use LINQ for pure transformations and filters. Use `foreach` when the body has side effects (logging, I/O, writes). Never put side effects in `Select` or `Where`.
- Materialize (`ToList`, `ToArray`) a query you enumerate more than once, or it runs more than once.

## Methods and design

- A method is one self-contained piece of work. When it has several distinct steps, extract each into a named method and let the parent read as an orchestrator. There is no line limit: a coherent 60-line method beats a 15-line one that does three things.
- Apply SOLID as a guide, not a quota. A class has one reason to change; extend through an existing extension point when one fits; prefer composition to inheritance; keep interfaces small. Do not add an abstraction only to avoid editing a class.
- Public APIs take the narrowest type they need and return the most useful one.

## Data and SQL access

- Pass every value to SQL as a parameter. Never build query text by concatenating or interpolating a value, even one that "can only" come from config. A table or column name that must vary is chosen from a fixed list in code, never from input.
- Use `await using` for connections, commands and readers. Keep connections short-lived and let the pool manage them.
- Store money as `decimal`. Do not map a text column to a number type and convert in code. Fix the column.

## JSON

- Use `System.Text.Json`. Do not add `Newtonsoft.Json` to new code.
- Map wire names that differ from C# names with `[JsonPropertyName("access_token")]`, and keep C# properties PascalCase.
- Create one shared `JsonSerializerOptions` and reuse it. Set `PropertyNameCaseInsensitive = true` when a vendor's casing is inconsistent. Consider source generation for hot paths.
- Migrate existing Newtonsoft code one logical unit at a time (a model and everything that reads it), so a class is never annotated for one library and read by the other.

## Tests

- Name tests for the behavior: `Method_Scenario_ExpectedResult`, or a sentence.
- Arrange, act, assert, with one concept per test. No logic (loops, conditionals) in a test.
- Tests are deterministic and independent: fake time, randomness, the network and the file system.
- Test behavior through the public surface. A test that breaks on every refactor is testing structure.
- A bug fix starts with a test that fails for the bug.

## Security

- No secrets, connection strings or keys in source control. Use a secret store or environment configuration.
- Do not use `BinaryFormatter` or deserialize untrusted data into arbitrary types.
- Validate input at the boundary and encode output for where it lands.
