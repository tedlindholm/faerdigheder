---
name: specs
description: Write or review a test-first Markdown specification for one feature. Use when asked to set up specs, take the next spec, split or retire a spec, link tests to behaviour, sketch an interface or specify an API contract.
---

# Specs

Write one Markdown file per goal. “Feature” and “behaviour” mean the same thing here. A shopper who enters a discount code may see a lower total or an error. Both outcomes belong in **Apply a discount code**. Sending a receipt serves a separate goal.

## Find the spec

Read the project's instructions and specs README. Check the index and work list before you start.

- **Next spec** — Resume the first unfinished write-up. Otherwise take the first undocumented behaviour that already works. If neither exists, report that the queue is empty.
- **Review** — Compare the flow with the tests, interface and contract. Cite the files and lines where they disagree. Leave the files as found.
- **Setup, test tags, publication, splits and retirement** — Follow the [repository guide](references/repository.md).

## Write the spec

1. Identify who needs the feature, what gets in their way and what they want to achieve. Check which interfaces and network calls the feature uses. Ask if the target surface or REST boundary remains unclear.
2. Use the [template](assets/SPEC_TEMPLATE.md) and [example](references/example.md). Describe the starting state, action and result. Quote the exact message, value or field that proves the result. Use British spelling and fictional data. Keep product labels and identifiers verbatim.
3. Describe what happens at limits and when things go wrong. Distinguish missing, empty and invalid inputs. On mobile, check unreliable connections, granted and previously denied permissions, the on-screen keyboard, interruptions, resuming the app and deep links.
4. Put **Feature Tests** directly after **The Flow**. Give each test a stable local ID such as `UNIT-01`, `API-01` or `UI-01`. Cite at least one test ID beside each step and edge case. Name the runner, input and expected result. Link each row to its test files as you add them.
5. Show the interface and contract where they apply. State what the feature includes and what falls outside its scope. Remove unused sections and prompts.

## Add a diagram when it helps

If a reader might lose track of a decision or the order of events, add a fenced `mermaid` block under **The Flow** in the same file.

- Use a **flowchart** (`flowchart TD`) to show where paths split, rejoin or loop. Label each branch with the condition that leads to it.
- Use a **sequence diagram** (`sequenceDiagram`) to show who sends each message, who responds and when. Show retries or delays when the order matters.

Use both only if they answer different questions. Give each diagram a short heading and check it against the written steps and tests. Skip diagrams for flows that are already clear.

## Test first

When asked to implement a change, start with a test. A request to draft or review a spec covers the specification alone.

1. **Red** — Write and run the automated tests for the change. Before touching production code, confirm that the tests fail because the behaviour is missing or wrong. Fix any build, fixture or setup errors and run the tests again.
2. **Green** — Make the smallest change that passes the tests.
3. **Refactor** — Improve the code and rerun the tests. Record what failed and what passed. Repeat for each change.

For existing behaviour, search the tests for example inputs and messages. Read the assertions and run the tests to check what they prove.

| Test | When to use it | What to check |
| --- | --- | --- |
| Unit | Whenever you can isolate logic, including validation, state changes and argument parsing | Aim for high branch coverage. Test success, limits, null and empty inputs, and every error branch without a screen, terminal or network. |
| API integration | Whenever the feature crosses a network boundary | Send real protocol messages. Check status, payload shape, authentication and isolation between tenants where applicable. |
| Interface | For each user-facing surface | Check the main path, empty state, errors and, where relevant, offline behaviour. |

Use the project's runner for each surface.

| Surface | Runner |
| --- | --- |
| Web | Playwright |
| iOS or macOS | XCUITest |
| Android | Compose UI Test or Espresso |
| React Native, Expo or Flutter | Maestro, Detox for React Native, or `flutter_test` for Flutter |
| Text interface (TUI) | Send keystrokes through a pseudo-terminal (PTY) and check the screen buffer. |
| Command line (CLI) | Run the command as a subprocess. Check the exit code, stdout and stderr. |

## Show the interface and contract

- **Screen or TUI** — Inspect the existing screen if available. Draw the feature as inline SVG. Choose a [landscape layout](references/example.md#4-interface-wireframe), [desktop table](assets/TEMPLATE.svg) or [mobile portrait](assets/MOBILE.svg). Use real labels and a short callout. Show mobile safe areas, pull-to-refresh and offline banners where relevant. Add a title and description. Render the SVG and check that all text fits.
- **GitHub** — If the viewer strips inline SVG, save each layout under `./assets/` and embed it with descriptive alt text, for example `![Basket after applying a discount](./assets/basket.svg)`.
- **Plain CLI** — Show sample commands, exit codes, stdout and stderr. Omit the interface section for a headless service.
- **REST** — Show the HTTP request, required credentials and concrete JSON responses for success and invalid input. Use the actual status codes, such as `200` and `422`. For other protocols show the equivalent messages and errors.

## Track feature status

- **New** — Someone has proposed the feature.
- **Planned** — The team has agreed on the behaviour and scope.
- **In progress** — Work on the feature has begun.
- **Implemented** — The feature works as specified and its tests pass.

## Keep one file per spec

Create each spec in `Plans/specs/` with its [permanent ID and filename](references/repository.md#start-a-spec). Link to it from the [work list](assets/SPECS.md). Keep the full text, test rows and wireframes in the spec file.

A feature can already work while its spec still needs a sketch. Once the spec meets the [publication checks](references/repository.md#publish-a-spec), move the same file to `Docs/specs/`. Keep its name and ID.
