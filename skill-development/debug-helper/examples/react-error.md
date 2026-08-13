# Example: React Error

**Skill:** Debug Helper
**Language:** TypeScript / React
**Error:** Too many re-renders

---

## Input

```
Error: Uncaught Error: Too many re-renders. React limits the number of renders to prevent an infinite loop.

Code:
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

Expected behavior: A button that increments a counter when clicked.

---

## Output

---

**Root Cause:**

`onClick={setCount(count + 1)}` immediately **calls** `setCount` during the render phase instead of passing it as a handler to be called on click. This triggers a state update, which causes a re-render, which calls `setCount` again — resulting in an infinite loop.

**Fix:**

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

**Explanation:**

The fix wraps `setCount(count + 1)` in an arrow function: `() => setCount(count + 1)`. This passes a **function reference** to `onClick`, so `setCount` is only called when the user clicks the button — not during every render. This is one of the most common React mistakes, especially when transitioning from vanilla JavaScript event handling.

**Related Issues:**

- Using `count + 1` directly (rather than the functional form `setCount(prev => prev + 1)`) can cause stale state bugs in situations where state updates are batched. Consider using `setCount(prev => prev + 1)` as a habit, especially in event handlers that may be called in rapid succession.

**Prevention Tip:**

When passing a function call to a React event handler (`onClick`, `onChange`, etc.), always wrap it in an arrow function unless you are passing a pre-defined handler function by reference. The pattern `onClick={() => doSomething()}` is always safe; `onClick={doSomething()}` always executes immediately.

---
