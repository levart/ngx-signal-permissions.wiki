# Managing Permissions

Permissions are the most atomic abilities that a user can have in your application. They represent individual actions users can perform, such as `posts:read`, `users:delete`, or `settings:edit`.

## Overview

The `PermissionsStore` service is the central hub for managing all permissions. You can:
- Load permissions from an API or static configuration
- Add/remove individual permissions
- Check if user has specific permissions
- React to permission changes via Signals

## Injecting the Store

```typescript
import { inject } from '@angular/core';
import { PermissionsStore } from 'ngx-signal-permissions';

export class MyService {
  private store = inject(PermissionsStore);
}
```

## Loading Permissions

### Replace All Permissions

Use `loadPermissions()` to replace all existing permissions with a new set. This is typically used after user authentication:

```typescript
// After login, load user's permissions from API response
this.store.loadPermissions(['posts:read', 'posts:write', 'comments:read']);
```

### Load from API

```typescript
// Simple async loading
await this.store.loadPermissionsAsync(async () => {
  const response = await fetch('/api/user/permissions');
  return response.json();
});

// Full source configuration with mapping
await this.store.loadFromSource({
  loader: () => fetch('/api/user').then(r => r.json()),
  mapper: (user) => ({
    permissions: user.permissions,
    roles: user.roles,
  }),
});
```

### Using APP_INITIALIZER

Load permissions before the application starts:

```typescript
// app.config.ts
import { APP_INITIALIZER } from '@angular/core';
import { PermissionsStore } from 'ngx-signal-permissions';

function initializePermissions(store: PermissionsStore) {
  return async () => {
    const response = await fetch('/api/auth/me');
    const user = await response.json();
    store.loadPermissions(user.permissions);
  };
}

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(),
    {
      provide: APP_INITIALIZER,
      useFactory: (store: PermissionsStore) => initializePermissions(store),
      deps: [PermissionsStore],
      multi: true,
    },
  ],
};
```

## Adding Permissions

### Single Permission

```typescript
this.store.addPermission('posts:delete');
```

### Multiple Permissions

```typescript
this.store.addPermissions(['posts:edit', 'posts:publish', 'posts:archive']);
```

## Removing Permissions

### Single Permission

```typescript
this.store.removePermission('posts:delete');
```

### Multiple Permissions

```typescript
this.store.removePermissions(['posts:edit', 'posts:publish']);
```

### Clear All Permissions

```typescript
this.store.flush(); // Removes all permissions AND roles
```

## Checking Permissions

### Immediate Check (Boolean)

Returns a boolean value immediately:

```typescript
if (this.store.hasPermission('admin')) {
  // User has admin permission
}

// Check any of multiple permissions
if (this.store.hasAnyPermission(['posts:edit', 'posts:delete'])) {
  // User has at least one of these
}

// Check all permissions
if (this.store.hasAllPermissions(['posts:read', 'posts:write'])) {
  // User has both permissions
}
```

### Reactive Check (Signal)

Returns a `Signal<boolean>` that updates automatically when permissions change:

```typescript
// In a component
canEdit = this.store.hasPermissionSignal('posts:edit');

// In template
@if (canEdit()) {
  <button>Edit</button>
}
```

```typescript
// Multiple permission signals
canManage = this.store.hasAnyPermissionSignal(['posts:edit', 'posts:delete']);
canPublish = this.store.hasAllPermissionsSignal(['posts:write', 'posts:publish']);
```

## Functional Helpers

For cleaner component code, use the functional helpers instead of injecting the store:

```typescript
import {
  hasPermission,
  hasAnyPermission,
  hasAllPermissions,
  lacksPermission,
} from 'ngx-signal-permissions';

@Component({
  template: `
    @if (canRead()) {
      <article-list />
    }

    @if (canManage()) {
      <admin-toolbar />
    }

    @if (isGuest()) {
      <login-prompt />
    }
  `,
})
export class ArticlesComponent {
  // All return Signal<boolean>
  canRead = hasPermission('articles:read');
  canManage = hasAnyPermission(['articles:edit', 'articles:delete']);
  needsAll = hasAllPermissions(['articles:read', 'articles:write']);
  isGuest = lacksPermission('authenticated');
}
```

## Wildcard Permissions

The library supports hierarchical permission matching with wildcards:

```typescript
// Grant wildcard permission
this.store.loadPermissions(['admin:*']);

// All these checks return true
this.store.hasPermission('admin:read');      // true
this.store.hasPermission('admin:write');     // true
this.store.hasPermission('admin:users:delete'); // true

// This returns false (different hierarchy)
this.store.hasPermission('posts:read');      // false
```

### Custom Separator

```typescript
// Use dot separator instead of colon
this.store.configure({ hierarchySeparator: '.' });

this.store.loadPermissions(['admin.*']);
this.store.hasPermission('admin.users.read'); // true
```

## Retrieving Permissions

### Get Current Permissions List

```typescript
// As Signal
const permissions = this.store.permissionsList; // Signal<string[]>

// In template
<ul>
  @for (perm of permissions(); track perm) {
    <li>{{ perm }}</li>
  }
</ul>
```

### Get Permissions Count

```typescript
const count = this.store.permissionsCount; // Signal<number>
```

### Check if Empty

```typescript
const isEmpty = this.store.isEmpty; // Signal<boolean>
```

## Observing Permission Changes

### Using Events

```typescript
import { PermissionEvent } from 'ngx-signal-permissions';

this.store.events$.subscribe((event: PermissionEvent) => {
  switch (event.type) {
    case 'PERMISSIONS_LOADED':
      console.log('Permissions loaded:', event.permissions);
      break;
    case 'PERMISSION_ADDED':
      console.log('Permission added:', event.permission);
      break;
    case 'PERMISSION_REMOVED':
      console.log('Permission removed:', event.permission);
      break;
  }
});
```

## Loading State

Check if permissions are being loaded asynchronously:

```typescript
const isLoading = this.store.isLoading; // Signal<boolean>

// In template
@if (store.isLoading()) {
  <loading-spinner />
} @else {
  <app-content />
}
```

## API Reference

### Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `loadPermissions` | `permissions: string[]` | `void` | Replace all permissions |
| `addPermission` | `permission: string` | `void` | Add single permission |
| `addPermissions` | `permissions: string[]` | `void` | Add multiple permissions |
| `removePermission` | `permission: string` | `void` | Remove single permission |
| `removePermissions` | `permissions: string[]` | `void` | Remove multiple permissions |
| `hasPermission` | `permission: string` | `boolean` | Check permission (immediate) |
| `hasPermissionSignal` | `permission: string` | `Signal<boolean>` | Check permission (reactive) |
| `hasAnyPermission` | `permissions: string[]` | `boolean` | Check any (immediate) |
| `hasAnyPermissionSignal` | `permissions: string[]` | `Signal<boolean>` | Check any (reactive) |
| `hasAllPermissions` | `permissions: string[]` | `boolean` | Check all (immediate) |
| `hasAllPermissionsSignal` | `permissions: string[]` | `Signal<boolean>` | Check all (reactive) |
| `flush` | - | `void` | Clear all permissions and roles |
| `loadPermissionsAsync` | `loader: () => Promise<string[]>` | `Promise<void>` | Load async |
| `loadFromSource` | `source: PermissionSource` | `Promise<void>` | Load from source |

### Properties (Signals)

| Property | Type | Description |
|----------|------|-------------|
| `permissionsList` | `Signal<string[]>` | Current permissions array |
| `permissionsCount` | `Signal<number>` | Number of permissions |
| `isEmpty` | `Signal<boolean>` | Whether store is empty |
| `isLoading` | `Signal<boolean>` | Loading state |
| `effectivePermissions` | `Signal<Set<string>>` | Combined direct + role permissions |

---

**Next:** [Managing Roles](./Managing-Roles.md)