# Project guide

Web app with a Node.js API and a React client. Follow this file when adding features, fixing bugs, or changing structure.

## Stack

- **Client:** React (functional components, hooks), Vite
- **Server:** Node.js, Express
- **Language:** TypeScript on both sides
- **Data:** start with a clear data layer; add a database only when a feature needs persistence
- **API:** JSON over HTTP, REST-style routes

## Layout

```
client/          React app (Vite)
  src/
    components/  UI pieces
    pages/       route screens
    hooks/       shared client logic
    api/         fetch wrappers for the server
server/          Node API
  src/
    routes/      HTTP handlers
    services/    business logic
    types/       shared request/response shapes
```

Keep UI, HTTP handlers, and business logic in separate files. Do not put database or external calls inside React components.

## Client

- Functional components only. One main component per file.
- Fetch data in a hook or `client/src/api`, then pass it into the component.
- Handle loading, empty, and error states on every screen that loads data.
- Validate user input in the form before sending it, and show the server error when a request fails.

```tsx
// Good: data access stays out of the component
const { items, error, loading } = useItems();

if (loading) return <p>Loading…</p>;
if (error) return <p>{error}</p>;
return <ItemList items={items} />;
```

## Server

- Routes parse the request, call a service, and send the response.
- Services own the logic. Routes stay thin.
- Validate body, query, and params before use. Return `400` with a short message when input is invalid.
- Return JSON errors as `{ "error": "message" }` with the right status code (`400`, `404`, `500`).
- Do not leak stack traces or internal details in responses.

```ts
// Good: route delegates, service does the work
router.post("/items", async (req, res) => {
  const parsed = createItemSchema.safeParse(req.body);
  if (!parsed.success) {
    res.status(400).json({ error: "Invalid item" });
    return;
  }
  const item = await itemService.create(parsed.data);
  res.status(201).json(item);
});
```

## API contract

- Prefix routes with `/api`.
- Use nouns and HTTP verbs: `GET /api/items`, `POST /api/items`, `GET /api/items/:id`, `PATCH /api/items/:id`, `DELETE /api/items/:id`.
- Send and accept JSON. Name fields in camelCase.
- The React `api` module is the only place that knows URLs and status codes.

## Working rules

- Match existing names and file layout before adding a new pattern.
- Change only the files a task needs.
- Add a test when you fix a bug or add a behavior that is easy to get wrong.
- Run the client and server typechecks after substantive edits.
- Do not commit secrets. Keep credentials in environment variables, never in source.
