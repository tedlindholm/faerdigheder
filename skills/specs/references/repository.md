# Manage specs in a repository

## Set up the repository

1. Check the project's paths, test roots, naming rules and usual check command. Keep existing specs and conventions. Add only what is missing.
2. Copy the [README and index](../assets/README.md), [spec template](../assets/SPEC_TEMPLATE.md), [desktop SVG](../assets/TEMPLATE.svg) and [mobile SVG](../assets/MOBILE.svg) to `Docs/specs/`. Describe the project's users, areas and interfaces in the README.
3. Create `Plans/specs/` for individual drafts. Copy the [work list](../assets/SPECS.md) to `Plans/SPECS.md`. Adjust links if the project uses other paths. List existing behaviours that the project documents elsewhere but that lack a spec.
4. Build the checker in the project's language and test framework. Run it as part of the normal test or check command. A mismatch must fail the command and name the file and ID.

## Start a spec

Check both folders and the retirement record or version history. Start at `SPEC-001` or choose the next number above the highest ID ever used. Reserve it by creating the file, for example `Plans/specs/SPEC-007-apply-discount-code.md`. Start the heading with the ID.

Use the same spec template throughout. Link the file from `Plans/SPECS.md`. Keep any external sketches in `Plans/specs/assets/` so their relative paths still work after the move.

## Check the links

Check for duplicate IDs across both folders. Apply the full publication checks only to specs in `Docs/specs/`. Allow test tags for IDs in `Plans/specs/` while work continues. Flag tags whose spec is missing from both folders. Scan all test roots. Skip templates, generated output, the checker and its fixtures. Follow the project's test syntax. Ignore comments, disabled tests and placeholders.

- Each spec must have a unique ID. Check that the filename, heading and index link agree. Flag missing specs, duplicate entries and broken links.
- Check both directions. Each test row must link to the files that carry its spec and scenario IDs. Each tagged test must point back to a row that lists its file.
- Check that screen and TUI specs include an inline SVG or an embedded SVG file. Flag missing images and unused spec sketches.

Run the checker on the repository. Test each failure separately with fixtures, including a missing spec, a skipped test as the only coverage, an unlisted test file, a missing sketch and a broken index link.

## Tag the tests

A spec ID such as `SPEC-007` identifies the feature across the repository. A scenario ID such as `UI-01` identifies one test row within that spec. Use the project's naming rules.

| Framework | Example |
| --- | --- |
| Vitest or Playwright | `test("SPEC-007 UI-01: applying a code updates the total", …)` |
| xUnit | `[Trait("Spec", "SPEC-007")]` and `[Trait("Scenario", "UNIT-01")]` |
| Rust | `fn spec_007_unit_01_matches_exact_code()` |
| Swift Testing | `@Test("SPEC-007 UNIT-01: exact code matches")` |
| XCTest | `func testSPEC007UI01AppliesCode()` |

Tag only the tests that prove the outcome. If a parameterised test covers several specs, group its rows by outcome before tagging them. Tag a suite only when every test in it proves the same claim. Run the tests and read their assertions. A tag alone cannot show whether a test ran.

## Publish a spec

1. Check that the feature works, the tests pass and the draft includes the required sketches and contract. Check that the destination filename and ID are free.
2. Move the same file from `Plans/specs/` to `Docs/specs/`. Keep its filename and ID. Move linked sketches, fix relative links, tag the tests and add the index row.
3. Run the tagged suites, checker, lint and format checks. Remove the work-list entry only after they pass. If you stop before the checks pass, move the file and sketches back to Plans. Restore the draft links, remove the provisional index row and record what remains in the work list.

## Maintain published specs

- **Update** — Keep the ID and update the links, test rows and assertions together.
- **Split** — Keep the original ID for the original goal. Give each new goal its own file and ID when you draft it. Update incoming links, index rows and test tags.
- **Retire** — Remove the spec, its index row, its tags and any sketches it alone used. Fix incoming links. Keep the number in the project's retirement record or version history. Never reuse it.
