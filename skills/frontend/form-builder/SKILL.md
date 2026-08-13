# Form Builder

## Purpose

Build a complete, accessible, and validated HTML or React form — including all fields, client-side validation, error messages, and submission handling.

## When to Use

Use this skill when the user asks Claude to:

- Build a form (login, signup, contact, checkout, settings, etc.)
- Add validation to an existing form
- Handle form submission with loading and error states
- Implement a form with React Hook Form, Formik, or native controlled inputs
- Make a form fully accessible

## Inputs

- Form purpose and list of fields required
- Validation rules per field (optional)
- Library: React Hook Form, Formik, native (optional, default: React Hook Form with Zod)
- Submit action: API call, console log, custom handler (optional)
- Styling approach: Tailwind, CSS Modules, plain CSS (optional)

## Workflow

1. Define all form fields with their types, labels, and validation rules.
2. Choose the form implementation approach:
   - **React Hook Form + Zod**: recommended for most React forms (performant, typed)
   - **Native controlled inputs**: for simple forms without a library
   - **Formik**: if the user's project already uses it
3. Write the Zod schema (if using React Hook Form + Zod) defining all validation rules.
4. Build the form component:
   - Each field: `<label>`, `<input>`, error message
   - All labels properly associated with inputs (`htmlFor` / `id`)
   - Error messages linked to inputs via `aria-describedby`
5. Implement submit handler:
   - Show loading state during submission
   - Handle success (clear form or show success message)
   - Handle error (show error message)
6. Return the complete form component.

## Rules

- Every input must have a `<label>` — not just a `placeholder`.
- Required fields must be marked (`required` attribute + visual indicator).
- Error messages must be associated with their input via `aria-describedby`.
- The submit button must show a loading state during submission.
- Do not disable the submit button for empty fields — show inline errors on submit.
- Validate on submit first, then on change after the first submit attempt.
- Never store passwords in state beyond what is needed for the form.

## Output

Return the complete form component in a TypeScript code block, including:
- Zod schema (if applicable)
- All form fields with labels and error messages
- Submit handler with loading and error states
- Type definitions
