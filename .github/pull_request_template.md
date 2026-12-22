## What and why

<!-- What does this change, and why? Link the ticket. -->

## Type of change

- [ ] Feature
- [ ] Bug fix
- [ ] Config, workflow or infrastructure
- [ ] Documentation only

## Checklist

### Access control (any backend route change)
- [ ] Every new or changed route has `Depends(requires("<permission>"))`
- [ ] Handlers acting on a business unit or environment call `assert_can(...)`
- [ ] List queries are scoped with `visible_bus(request)`
- [ ] Cross-business-unit reads answer 404 via `assert_visible`, not 403
- [ ] `tests/test_route_coverage.py` passes
- [ ] No access control change, or the change is described above

### MCP server (any API change)
- [ ] `core-api/mcp_server/` updated for new, changed or removed endpoints, or the API change does not affect it
- [ ] `python validate-mcp.py` run if MCP tools changed

### Frontend
- [ ] `cd frontend && npm run lint` exits 0 (check the exit code, not the output)
- [ ] Any new route is in `src/App.jsx` and names the same permission its endpoint checks

### Tests
- [ ] Tests added or updated, or a note below on why none is needed
- [ ] Failing test ids compared before and after, not only the count (baseline has pre-existing failures)

### Production and deploy
- [ ] No change to `environment/prod-accounts.json`, workflows or Terraform, or the change is explained above
- [ ] No secrets, tokens or credentials in the diff

## Testing notes

<!-- What you ran and what you saw. If no tests were added, say why. -->

## Left behind

<!-- For deletes: what stays in GitHub or AWS that this change does not remove. -->
