# Routing and Restrictions

Complete guide to API Dock routing syntax and route restrictions.

## Bracket Notation

API Dock uses two types of double-bracket notation with distinct purposes:

- **`{{variable}}`** - Route URL variables (path parameters in REST endpoints)
  - Example: `users/{{user_id}}` matches `/users/123`
  - Used in route definitions and SQL WHERE clauses

- **`[[reference]]`** - Configuration value references (table names, named queries)
  - Example: `[[users]]` expands to table file path
  - Used only in SQL queries to reference tables/queries from config

## Route Patterns

Routes use double curly braces `{{}}` for variable placeholders:

- `users` - Matches exactly "users"
- `users/{{user_id}}` - Matches "users/123", "users/abc", etc.
- `users/{{user_id}}/profile` - Matches "users/123/profile"
- `{{}}` - Anonymous variable (matches any single path segment)

## Unified Routes Structure

The `routes` section in remote configuration files supports two formats:

### 1. String Routes (Simple GET Routes)

```yaml
routes:
  - users                          # GET /users
  - users/{{user_id}}              # GET /users/123
  - users/{{user_id}}/profile      # GET /users/123/profile
  - posts/{{post_id}}              # GET /posts/456
```

### 2. Dictionary Routes (Custom Methods and Mappings)

```yaml
routes:
  - route: users/{{user_id}}/permissions
    method: GET
    remote_route: user-permissions/{{user_id}}

  - route: users/{{user_id}}/delete
    method: DELETE
    remote_route: users/{{user_id}}
```

### 3. Mixed Configuration

```yaml
routes:
  # Simple string routes (GET only)
  - users
  - posts/{{post_id}}

  # Dictionary routes with custom mapping
  - route: {{route_name}}/{{user_id}}/permissions
    method: GET
    remote_route: user-permissions/{{user_id}}
```

## Variable Naming

Use descriptive variable names:

**Good:**
```yaml
- users/{{user_id}}/posts/{{post_id}}
- teams/{{team_id}}/members/{{member_id}}
```

**Bad:**
```yaml
- users/{{}}/posts/{{}}  # Anonymous variables
```

## Route Restrictions

Control access to routes with whitelist or blacklist approaches.

### Global Restrictions (Blacklist)

Block specific routes across all remotes:

```yaml
# config.yaml
restricted:
  - users/{{user_id}}/delete
  - admin/{{admin_id}}/dangerous
```

### Remote-Specific Restrictions

Override global restrictions per remote:

```yaml
# remotes/restricted_remote.yaml
restricted:
  - users/{{user_id}}/permissions
  - admin/{{}}
```

Remote-specific restrictions **replace** global restrictions (they don't merge).

### Allowed Routes (Whitelist)

Define explicit whitelist of allowed routes:

```yaml
# remotes/allowed_routes_remote.yaml
routes:
  - users
  - users/{{user_id}}
  - users/{{user_id}}/profile
  - posts
  - posts/{{post_id}}
```

When `routes` is defined, **only** those routes are allowed.

### Restriction Priority

1. **Allowed routes** (if defined) - Whitelist takes precedence
2. **Remote-specific restrictions** - Overrides global
3. **Global restrictions** - Default fallback
4. **No restrictions** - Allow all (if none defined)

### Example Configuration

```yaml
# Main config
name: api-gateway
restricted:
  - users/{{user_id}}/delete

remotes:
  - public_api        # Uses global restrictions
  - admin_api         # Has its own restrictions
  - allowed_only      # Uses whitelist approach
```

```yaml
# remotes/admin_api.yaml
name: admin_api
url: http://localhost:8001
restricted:
  - users/{{user_id}}/permissions  # Remote-specific
  - admin/{{}}                       # More restrictive than global
```

```yaml
# remotes/allowed_only.yaml
name: allowed_only
url: http://localhost:8002
routes:
  - users              # Only these routes allowed
  - users/{{user_id}}
  - health
```

## Custom Route Mapping

Map incoming routes to different remote endpoints:

```yaml
routes:
  - route: {{route_name}}/{{user_id}}/permissions
    method: GET
    remote_route: user-permissions/{{user_id}}
```

This maps:
- `/allowed_only/123/permissions` → `http://localhost:8002/user-permissions/123`

### Special Variables

- `{{route_name}}` - The remote name from the URL

## Complete Example

```yaml
name: comprehensive-api
url: http://localhost:8080

# Whitelist approach
routes:
  # Simple routes
  - users
  - posts
  - health

  # Parameterized routes
  - users/{{user_id}}
  - users/{{user_id}}/profile
  - posts/{{post_id}}

  # Custom mappings
  - route: {{route_name}}/{{user_id}}/permissions
    method: GET
    remote_route: user-permissions/{{user_id}}

  - route: users/{{user_id}}/settings
    method: GET
    remote_route: user-config/{{user_id}}

# Alternative: Blacklist approach
# restricted:
#   - users/{{user_id}}/delete
#   - admin/{{}}
```

## Testing Route Restrictions

```bash
# Allowed route
curl http://localhost:8000/public_api/users
# Returns: 200 OK

# Restricted route
curl http://localhost:8000/public_api/users/123/delete
# Returns: 403 Forbidden

# Not in whitelist
curl http://localhost:8000/allowed_only/admin/dashboard
# Returns: 403 Forbidden
```

## Best Practices

1. **Use whitelist for security-critical APIs** - Explicit allow is safer than deny
2. **Use descriptive variable names** - `{{user_id}}` not `{{}}`
3. **Document restrictions** - Comment why routes are restricted
4. **Test both allowed and blocked routes** - Verify restrictions work
5. **Remote restrictions replace global** - Don't assume they merge

## See Also

- [SQL Database Support](SQL-Database-Support) - Database routing and SQL syntax
- [Versioning](Versioning) - Version-specific routing
- [Configuration](Configuration) - Main and remote configuration
- [Main README](https://github.com/yourusername/api_dock) - Quick start guide
