# Managing Roles

A role is a named set of permissions by which a specific group of users is identified. Roles provide a convenient way to group permissions together, such as "admin", "editor", or "viewer".

## Overview

Roles in ngx-signal-permissions:
- Can have associated permissions that are automatically granted to role holders
- Are checked independently of permissions (you can check for role membership directly)
- Can be combined with permission checks for flexible access control

## Defining Roles

### At Application Startup

```typescript
// app.config.ts
import { providePermissions, withRoles } from 'ngx-signal-permissions';

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(
      withRoles({
        admin: ['users:manage', 'settings:edit', 'posts:*'],
        editor: ['posts:write', 'posts:publish', 'posts:delete'],
        viewer: ['posts:read', 'comments:read'],
        moderator: ['comments:moderate', 'posts:hide'],
      })
    ),
  ],
};
```

### Dynamically via Store

```typescript
import { inject } from '@angular/core';
import { PermissionsStore } from 'ngx-signal-permissions';

export class AuthService {
  private store = inject(PermissionsStore);

  loadUserRoles(user: User) {
    // Load all roles at once
    this.store.loadRoles({
      admin: ['users:manage', 'settings:edit'],
      editor: ['posts:write', 'posts:publish'],
    });
  }
}
```

## Adding Roles

### Single Role with Permissions

```typescript
// Add role with associated permissions
this.store.addRole('moderator', ['comments:moderate', 'posts:hide']);

// Add role without permissions (membership-only role)
this.store.addRole('premium');
```

### Multiple Roles

```typescript
this.store.loadRoles({
  admin: ['users:*', 'settings:*'],
  editor: ['posts:write', 'posts:publish'],
  viewer: ['posts:read'],
});
```

## Removing Roles

### Single Role

```typescript
this.store.removeRole('moderator');
```

### Clear All

```typescript
this.store.flush(); // Removes all roles AND permissions
```

## Checking Roles

### Immediate Check (Boolean)

```typescript
if (this.store.hasRole('admin')) {
  // User has admin role
}

// Check any of multiple roles
if (this.store.hasAnyRole(['admin', 'editor', 'moderator'])) {
  // User has at least one of these roles
}

// Check all roles
if (this.store.hasAllRoles(['editor', 'reviewer'])) {
  // User has both roles
}
```

### Reactive Check (Signal)

```typescript
// In a component
isAdmin = this.store.hasRoleSignal('admin');
isStaff = this.store.hasAnyRoleSignal(['admin', 'editor', 'moderator']);

// In template
@if (isAdmin()) {
  <admin-panel />
}
```

## Functional Helpers

Use functional helpers for cleaner component code:

```typescript
import {
  hasRole,
  hasAnyRole,
  hasAllRoles,
  lacksRole,
} from 'ngx-signal-permissions';

@Component({
  template: `
    @if (isAdmin()) {
      <admin-dashboard />
    }

    @if (isStaff()) {
      <staff-tools />
    }

    @if (notBanned()) {
      <user-content />
    }
  `,
})
export class DashboardComponent {
  // All return Signal<boolean>
  isAdmin = hasRole('admin');
  isStaff = hasAnyRole(['admin', 'editor', 'moderator']);
  isFullAdmin = hasAllRoles(['admin', 'superuser']);
  notBanned = lacksRole('banned');
}
```

## Combined Authorization

Use the `authorize` helper to combine permission and role checks:

```typescript
import { authorize } from 'ngx-signal-permissions';

@Component({
  template: `
    @if (canPublish()) {
      <publish-button />
    }
  `,
})
export class PostEditorComponent {
  // User needs the permission AND one of the roles
  canPublish = authorize({
    permissions: ['posts:publish'],
    roles: ['editor', 'admin'],
    strategy: 'all', // 'any' or 'all'
  });
}
```

### Strategy Options

- `'any'` (default) - User needs to pass ANY of the conditions (permission OR role)
- `'all'` - User needs to pass ALL conditions (permission AND role)

## Getting Role Permissions

Retrieve the permissions associated with a role:

```typescript
// Immediate
const adminPermissions = this.store.getRolePermissions('admin');
// Returns: ['users:manage', 'settings:edit', ...]

// Reactive
const adminPerms = this.store.getRolePermissionsSignal('admin');
// Returns: Signal<string[]>
```

## Effective Permissions

When a user has roles, their effective permissions include both direct permissions and role-based permissions:

```typescript
// Load direct permissions
this.store.loadPermissions(['posts:read']);

// Load roles with their permissions
this.store.loadRoles({
  editor: ['posts:write', 'posts:publish'],
});

// Add the editor role to the user
this.store.addRole('editor');

// User's effective permissions now include:
// - posts:read (direct)
// - posts:write (from editor role)
// - posts:publish (from editor role)

// Access as computed signal
const effective = this.store.effectivePermissions; // Signal<Set<string>>
```

## Retrieving Roles

### Get Current Roles List

```typescript
const roles = this.store.rolesList; // Signal<string[]>
```

### Get Roles Count

```typescript
const count = this.store.rolesCount; // Signal<number>
```

## Roles vs Permissions in Templates

When checking access in templates, consider:

- **Use role checks** when you want to check group membership regardless of specific permissions
- **Use permission checks** when you want to check specific abilities

```typescript
@Component({
  template: `
    <!-- Role-based: "Is this user an admin?" -->
    @if (isAdmin()) {
      <admin-badge />
    }

    <!-- Permission-based: "Can this user edit posts?" -->
    @if (canEditPosts()) {
      <edit-button />
    }
  `,
})
export class UserComponent {
  isAdmin = hasRole('admin');
  canEditPosts = hasPermission('posts:edit');
}
```

## API Reference

### Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `loadRoles` | `roles: Record<string, string[]>` | `void` | Replace all roles |
| `addRole` | `role: string, permissions?: string[]` | `void` | Add single role |
| `removeRole` | `role: string` | `void` | Remove single role |
| `hasRole` | `role: string` | `boolean` | Check role (immediate) |
| `hasRoleSignal` | `role: string` | `Signal<boolean>` | Check role (reactive) |
| `hasAnyRole` | `roles: string[]` | `boolean` | Check any (immediate) |
| `hasAnyRoleSignal` | `roles: string[]` | `Signal<boolean>` | Check any (reactive) |
| `hasAllRoles` | `roles: string[]` | `boolean` | Check all (immediate) |
| `hasAllRolesSignal` | `roles: string[]` | `Signal<boolean>` | Check all (reactive) |
| `getRolePermissions` | `role: string` | `string[]` | Get role's permissions |
| `getRolePermissionsSignal` | `role: string` | `Signal<string[]>` | Get role's permissions (reactive) |

### Properties (Signals)

| Property | Type | Description |
|----------|------|-------------|
| `rolesList` | `Signal<string[]>` | Current roles array |
| `rolesCount` | `Signal<number>` | Number of roles |
| `effectivePermissions` | `Signal<Set<string>>` | Combined direct + role permissions |

---

**Previous:** [Managing Permissions](./Managing-Permissions.md)
**Next:** [Controlling Access in Views](./Controlling-Access-in-Views.md)