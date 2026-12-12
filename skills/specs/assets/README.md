# Specs

<!-- Describe whose goals this project serves, its areas and the surfaces it supports. -->

Each entry describes one behaviour. Keep the main path, boundaries and failure cases for the same goal together. Applying a discount code includes accepting an exact match and refusing a near miss. Sending a confirmation email has its own goal.

## Write and publish

1. Check the index and [work list](../../Plans/SPECS.md) for existing work. Use [SPEC_TEMPLATE.md](SPEC_TEMPLATE.md) to create one file per spec in `Plans/specs/`. Give it a permanent name such as `SPEC-001-short-name.md`. Choose the next number above all planned, published and retired IDs. Start the heading with the ID and link the file from the work list. Use British spelling, fictional data and exact interface labels and identifiers.
2. Describe the starting point, action and observable result. Distinguish missing, empty and invalid inputs. Map every step and edge case to a test in the specification. Start each behaviour change with a failing automated test.
3. Include a tailored inline SVG for a screen or TUI. The [desktop](TEMPLATE.svg) and [mobile](MOBILE.svg) templates are starting points. For a plain CLI show commands, output and exit codes.
4. Move the finished file here under the same name. Move any linked sketches with it and check the links. Link each test row to its test file and tag each corresponding automated test with the spec ID and scenario ID.
5. Add an index row linking the ID to the file. Run the checker, tagged tests and normal project checks before removing the work-list entry.

The feature status describes the behaviour. The work list tracks documentation still to finish, including specs for features already implemented.

## Diagrams

When a diagram helps, add it to **The Flow** in a fenced `mermaid` block. Use a flowchart to trace decisions or a sequence diagram to show who does what in which order.

## Orwell’s six rules for readable specs

Read the title and each step of the flow aloud. Apply these six rules, adapted from George Orwell’s [Politics and the English Language](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/).

1. Replace tired figures of speech with what happens. “Checkout hits a snag” becomes “The payment fails”.
2. Choose a short word when it carries the meaning. “Start” works for “commence”.
3. Cut words that add nothing. “The basket is currently empty” becomes “The basket is empty”.
4. Use the active voice when you know who acts. “The shopper selects Pay” names the actor and the action.
5. Use everyday English where it is equally precise. “Every day” works for “per diem”.
6. Set a rule aside if following it makes the sentence awkward or changes its meaning. Keep exact field names and quoted screen text.

## Index

| ID | Spec | Area | Surface |
| --- | --- | --- | --- |
