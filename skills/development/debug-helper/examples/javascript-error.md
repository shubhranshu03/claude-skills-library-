# Example: JavaScript Error

**Skill:** Debug Helper
**Language:** JavaScript (Node.js)
**Error:** Cannot read properties of undefined

---

## Input

```
Error: TypeError: Cannot read properties of undefined (reading 'name')

Code:
function getUserGreeting(users, userId) {
  const user = users.find(u => u.id === userId);
  return `Hello, ${user.name}`;
}

const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" }
];

console.log(getUserGreeting(users, 5)); // Error here
```

Expected behavior: Return a greeting string for the user with the given ID.

---

## Output

---

**Root Cause:**

`Array.find()` returns `undefined` when no element matches the condition. When `userId` is `5` and no user with that ID exists in the array, `user` is `undefined`. Accessing `user.name` on `undefined` throws a `TypeError`.

**Fix:**

```javascript
function getUserGreeting(users, userId) {
  const user = users.find(u => u.id === userId);

  if (!user) {
    return `User with ID ${userId} not found.`;
  }

  return `Hello, ${user.name}`;
}
```

**Explanation:**

The fix adds a guard clause that checks whether `user` is defined before accessing its properties. If no user is found, the function returns a descriptive fallback message instead of crashing. This is the standard pattern for handling `Array.find()` results when the element may not exist.

**Related Issues:**

- The `userId` parameter has no type validation. If a non-number is passed (e.g. `"5"` instead of `5`), `u.id === userId` would fail due to strict equality between a number and a string. Consider using `u.id == userId` or adding input validation.

**Prevention Tip:**

Always handle the `undefined` case when using `Array.find()`. A simple guard clause (`if (!result) { ... }`) before accessing properties is the most readable pattern.

---
