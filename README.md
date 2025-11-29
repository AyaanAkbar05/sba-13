Separation of routes, models, and DB connection keeps the project organized, easier to maintain, and scalable. Each part has a clear role, making it simpler to read, update, and work in teams.

PUT vs PATCH: PUT replaces the entire resource, PATCH updates only specified fields. If your /id endpoint updates some fields without replacing the whole object, it behaves more like PATCH.

DELETE response: Best practice is to return a simple success message or 204 No Content. Sending the deleted object isn’t necessary and can risk exposing sensitive data.
