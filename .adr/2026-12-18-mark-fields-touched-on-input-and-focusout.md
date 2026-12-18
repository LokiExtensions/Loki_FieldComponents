# Mark fields as touched on input and focusout

- Date: 2026-12-18
- Status: Accepted

## Context
Required errors of empty fields are held back until the visitor has touched the field. The touched state was only set on `focusout`, while validation runs on `change`, which comes before `focusout`. Controls changed without a later blur, such as a checkbox that is unchecked while the server re-renders the component, never became touched. Their required error and `aria-invalid` stayed hidden. The component ID is also not yet known while the component initializes, so the shared touched state cannot be read at that moment.

## Decision
`LokiFieldComponentType::initTouched()` marks a field as touched on both `input` and `focusout`. `isTouched()` reads the shared `window.LokiTouched` state when needed instead of copying it during initialization.

## Consequences
Typing in a field reveals its required error immediately, and untouched empty fields still hide their required errors. No method signatures or templates changed.
