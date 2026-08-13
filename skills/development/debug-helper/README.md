# Debug Helper

Systematically identify the root cause of a code error and provide a clear, correct fix.

## What It Does

This skill gives Claude a structured debugging process that goes beyond surface-level fixes. Instead of guessing or proposing multiple possibilities, it traces the error to its actual cause, explains it plainly, and returns a single correct fix.

## Tasks It Handles

- Debugging runtime errors and exceptions
- Explaining why code is not working
- Tracing unexpected behavior back to its source
- Fixing broken functions or logic
- Identifying related issues in the code

## Inputs

| Input | Required | Default |
|---|---|---|
| Error message or behavior description | Yes | — |
| Relevant code block(s) | Yes | — |
| Language and runtime | No | Inferred from code |
| Expected behavior | No | — |
| What was already tried | No | — |

## Example

**Input:**

```javascript
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const data = response.json(); // forgot await
  return data.user;
}
```

Error: `TypeError: Cannot read properties of undefined (reading 'user')`

**Output:**

**Root Cause:** `response.json()` returns a Promise, not the parsed data. Without `await`, `data` is a Promise object — not the JSON response — so `data.user` is undefined.

**Fix:**
```javascript
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const data = await response.json(); // added await
  return data.user;
}
```

**Explanation:** `fetch` is async and so is `.json()`. Both must be awaited. Removing either `await` means you are working with a Promise instead of the resolved value.

**Prevention Tip:** When working with the Fetch API, always remember that both `fetch()` and `.json()` are asynchronous and must be awaited.

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
