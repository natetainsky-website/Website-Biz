# /form — Build or Fix a Form

Create a new form or fix issues in an existing one.

## Process

1. **Clarify requirements** (if not given): What fields are needed? What does submission do (API call, email, redirect)?
2. **Read existing form patterns**: Check how other forms in the project handle state, validation, and submission (controlled inputs, React Hook Form, Formik, native form, etc.).
3. **Implement**:
   - Use the project's existing form library/pattern.
   - Each input must have an associated `<label>` (via `for`/`htmlFor` or wrapping).
   - Mark required fields with `required` attribute AND visual indicator.
   - Add client-side validation with clear, inline error messages.
   - Handle the three form states: idle, submitting (disable submit, show loading), success/error feedback.
4. **Submission**: Wire to the appropriate handler (API route, server action, fetch call). Never expose API keys in client-side code.
5. **Accessibility**: Ensure error messages are announced via `aria-describedby` or `aria-live`. Group related fields with `<fieldset>`/`<legend>`.

## Rules

- Never use `<table>` for form layout.
- Always prevent double-submission (disable button on submit).
- Never store raw passwords. If auth is involved, use the project's auth system.
- Validate on the server too — client-side validation is UX only, not security.
- `autocomplete` attributes improve UX — add them for name, email, tel, address fields.

## Output

Form component/file only. Include the validation logic and submission handler.
