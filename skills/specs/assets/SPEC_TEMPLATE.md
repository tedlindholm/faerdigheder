# SPEC-000: [Feature name]

**Status** — [New | Planned | In progress | Implemented]

## 1. The Why (Problem & Goal)

- **Who is this for?** [Who needs this feature?]
- **Problem** — [What is broken, slow or missing today?]
- **Goal** — [What will the user be able to do or observe?]

## 2. The Flow (How It Works)

**Main Path**

1. **Trigger** — [What starts the flow?] [Test IDs]
2. **Action** — [What the user or system does.] [Test IDs]
3. **System Response** — [What the system validates, changes or shows.] [Test IDs]
4. **Completion** — [What does the user see? What has the system saved?] [Test IDs]

**When Things Go Off-Script (Edge & Error Cases)**

- **Empty / First-time state** — [What happens before there is data?] [Test IDs]
- **Invalid input / Failure** — [What happens on invalid data, a timeout or another relevant error?] [Test IDs]
- **Permissions / Limits** — [What happens when a permission is denied or a limit is reached?] [Test IDs]
- **Mobile / Lifecycle** — [What changes offline, when the keyboard opens, when the app is interrupted, or on deep-link entry?] [Test IDs]

<!-- Optional: add a fenced Mermaid diagram here if it makes the flow easier to follow. Use a flowchart for decisions or a sequence diagram for exchanges between people and systems. -->

## 3. Feature Tests (Red → Green → Refactor)

> Give each step and edge case a test ID. Before changing production code, run the tests and check that they fail for the expected reason. Make them pass, then refactor.

### 3.1 Unit Tests

| ID | Unit / Function | Scenario | Input | Expected return or behaviour |
| --- | --- | --- | --- | --- |
| `UNIT-01` | [Unit under test] | [Scenario] | [Concrete input] | [Exact result or error] |

### 3.2 API Integration Tests

| ID | Scenario | Input / Setup | Expected outcome |
| --- | --- | --- | --- |
| `API-01` | [Contract scenario] | [Request, credentials and test data] | [Status, payload and any data change] |

### 3.3 Interface Tests

| ID | Surface & Runner | Test case | User action / Input / Fixture | Expected result |
| --- | --- | --- | --- | --- |
| `UI-01` | [Surface and actual runner] | [Interaction or state] | [Exact action, command or input] | [Visible state or process result] |

<!-- Delete edge-case bullets and test layers that do not apply. Add a row per scenario with a distinct assertion. Cover successful and failing branches, boundaries and empty inputs where applicable. Keep Unit Tests wherever logic can be isolated. Keep API Integration Tests for network boundaries and Interface Tests for user-facing surfaces. Link the IDs or runner entries to their test files once they exist. -->

**Verification** — [Which tests failed before the change? Which passed afterwards?]

## 4. Interface Wireframe

**Surface** — [Web | iOS | Android | macOS | TUI | CLI]

<!-- Insert a tailored inline SVG for screen-based interfaces. Where inline SVG is stripped, embed a relative SVG image. For plain CLI, show actual commands and expected exit codes, stdout and stderr. Omit this section for headless features. -->

## 5. API Contract

### `[METHOD] /[resource]`

[What this endpoint does and which identity or permissions it requires.]

**Request**

```http
[METHOD] /[resource] HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{}
```

**Success response** — [Actual status, for example `200 OK`]

```json
{}
```

**Validation error response** — [Actual status, for example `400 Bad Request` or `422 Unprocessable Content`]

```json
{}
```

<!-- Replace the empty example bodies with concrete payloads or omit bodies where the contract has none. For other network protocols, use equivalent messages and outcomes. Omit this section without a network boundary. -->

## 6. Boundaries (Scope)

- **In scope** — [What does this feature cover?]
- **Out of scope** — [What have we left out?]
