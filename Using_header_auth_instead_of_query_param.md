curl -X POST "http://10.0.0.100:3101/my-endpoint" \
  -H "Content-Type: application/json" \
  -H "X-Track-Key: YOUR_TRACK_KEY" \
  -d '{"param": "value"}'
```

**Checking API Logs:**

```bash
# View live logs
pm2 logs api

# View last 50 lines
pm2 logs api --lines 50

# Restart and view logs
pm2 restart api --update-env && pm2 logs api --lines 20
```

**Sources:** [moode-nowplaying-api.mjs:18](), [moode-nowplaying-api.mjs:2046-2054]()

---

## Best Practices

**Input Validation:**
- Always validate and sanitize inputs
- Use `String().trim()` for string parameters
- Use `Number.isFinite()` to validate numeric inputs
- Clamp numeric values to reasonable ranges

**Sources:** [src/routes/config.diagnostics.routes.mjs:254-256](), [src/routes/config.diagnostics.routes.mjs:827-828]()

**Error Messages:**
- Be specific about what's wrong ("album is required" not "bad request")
- Don't expose internal details in production error messages
- Use `e?.message || String(e)` for exception messages

**Sources:** [src/routes/config.diagnostics.routes.mjs:256](), [src/routes/config.diagnostics.routes.mjs:290]()

**Resource Limits:**
- Set `maxBuffer` on exec operations to prevent memory issues
- Set `timeout` on SSH and long-running commands
- Limit result set sizes (e.g., max 100 playlists)

**Sources:** [src/routes/config.diagnostics.routes.mjs:263](), [src/routes/config.diagnostics.routes.mjs:131]()

**Async/Await:**
- Always use `async` handlers for routes with I/O
- Use `try/catch` to handle promise rejections
- Early return on validation failures

**Sources:** [src/routes/config.diagnostics.routes.mjs:242-249]()

**HTTP Methods:**
- Use GET for read-only operations
- Use POST for operations with side effects
- Use appropriate status codes (400, 403, 404, 500, 501)

**Sources:** [src/routes/config.diagnostics.routes.mjs:242](), [src/routes/config.diagnostics.routes.mjs:337]()