# Example: Product Launch Thread

**Skill:** X Post Writer
**Input:** Announcing a new developer tool — a CLI that auto-generates TypeScript types from API responses.

---

## Input

```
Idea: Announcing a new open-source CLI tool — TypeSnap. It auto-generates TypeScript types from any API response in seconds. No more writing types by hand.
Tone: Excited but technical. Speak to developers.
Type: Thread (5 posts)
Audience: TypeScript developers
```

---

## Output

```
1/
I spent months manually writing TypeScript types from API responses.

Then I got tired of it and built a tool instead.

Introducing TypeSnap — it generates your types in seconds. 🧵

2/
The problem:

You call an API.
You get a response.
Now you have to write 30 lines of TypeScript types by hand.

Every. Single. Time.

It's slow. It's error-prone. It shouldn't exist as a job.

3/
TypeSnap fixes this in one command:

typesnap generate --url https://api.example.com/users

Output:

interface User {
  id: string;
  email: string;
  createdAt: string;
  role: "admin" | "user";
}

Instant. Accurate. Editable.

4/
What TypeSnap does:

— Fetches the API response
— Infers the structure
— Generates clean TypeScript interfaces
— Handles nested objects and arrays
— Writes the file directly into your project

Works with REST APIs out of the box.

5/
TypeSnap is open source and free.

GitHub: github.com/yourusername/typesnap

If this saves you time, star the repo.

If you find a bug, open an issue.

If you have a feature idea, I'm reading every PR.
```
