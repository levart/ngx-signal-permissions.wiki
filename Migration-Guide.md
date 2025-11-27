# Migration Guide

This guide helps you migrate from ngx-permissions to ngx-signal-permissions.

## Overview of Changes

| ngx-permissions | ngx-signal-permissions |
|-----------------|------------------------|
| Module-based | Standalone-first |
| Observable-based | Signal-based |
| `NgxPermissionsService` | `PermissionsStore` |
| `NgxRolesService` | `PermissionsStore` (unified) |
| `*ngxPermissionsOnly` | `*hasPermission` or `@if` + `hasPermission()` |
| `*ngxPermissionsExcept` | `*exceptPermission` |

## Step 1: Update Installation

```bash
# Remove old package
npm uninstall ngx-permissions

# Install new package
npm install ngx-signal-permissions
```

## Step 2: Update Module Configuration

### Before (ngx-permissions)

```typescript
// app.module.ts
import { NgxPermissionsModule } from 'ngx-permissions';

@NgModule({
  imports: [
    NgxPermissionsModule.forRoot(),
  ],
})
export class AppModule {}
```

### After (ngx-signal-permissions)

```typescript
// app.config.ts
import { providePermissions, withPermissions, withRoles } from 'ngx-signal-permissions';

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(
      withPermissions(['posts:read', 'posts:write']),
      withRoles({
        admin: ['users:manage'],
        editor: ['posts:publish'],
      })
    ),
  ],
};
```

## Step 3: Update Service Injection

### Before (ngx-permissions)

```typescript
import { NgxPermissionsService, NgxRolesService } from 'ngx-permissions';

export class AuthService {
  constructor(
    private permissionsService: NgxPermissionsService,
    private rolesService: NgxRolesService
  ) {}

  loadPermissions(permissions: string[]) {
    this.permissionsService.loadPermissions(permissions);
  }

  loadRoles(roles: any) {
    this.rolesService.loadRoles(roles);
  }
}
```

### After (ngx-signal-permissions)

```typescript
import { inject } from '@angular/core';
import { PermissionsStore } from 'ngx-signal-permissions';

export class AuthService {
  private store = inject(PermissionsStore);

  loadPermissions(permissions: string[]) {
    this.store.loadPermissions(permissions);
  }

  loadRoles(roles: Record<string, string[]>) {
    this.store.loadRoles(roles);
  }
}
```

## Step 4: Update Templates

### Directive Syntax

#### Before (ngx-permissions)

```html
<!-- Single permission -->
<div *ngxPermissionsOnly="['admin']">Admin content</div>

<!-- Multiple permissions -->
<div *ngxPermissionsOnly="['admin', 'editor']">Staff content</div>

<!-- Except -->
<div *ngxPermissionsExcept="['guest']">Logged in content</div>

<!-- With else -->
<div *ngxPermissionsOnly="['premium']; else freeTemplate">
  Premium content
</div>
<ng-template #freeTemplate>Free content</ng-template>
```

#### After (ngx-signal-permissions) - Using Directives

```html
<!-- Single permission -->
<div *hasPermission="'admin'">Admin content</div>

<!-- Multiple permissions -->
<div *hasPermission="['admin', 'editor']">Staff content</div>

<!-- Except -->
<div *exceptPermission="'guest'">Logged in content</div>

<!-- With else -->
<div *hasPermission="'premium'; else freeTemplate">
  Premium content
</div>
<ng-template #freeTemplate>Free content</ng-template>
```

#### After (ngx-signal-permissions) - Using @if (Recommended)

```typescript
import { hasPermission, hasRole, hasAnyPermission } from 'ngx-signal-permissions';

@Component({
  template: `
    @if (isAdmin()) {
      <div>Admin content</div>
    }

    @if (isStaff()) {
      <div>Staff content</div>
    }

    @if (notGuest()) {
      <div>Logged in content</div>
    }

    @if (isPremium()) {
      <div>Premium content</div>
    } @else {
      <div>Free content</div>
    }
  `,
})
export class MyComponent {
  isAdmin = hasPermission('admin');
  isStaff = hasAnyPermission(['admin', 'editor']);
  notGuest = lacksPermission('guest');
  isPremium = hasPermission('premium');
}
```

### Import Changes

#### Before

```typescript
import { NgxPermissionsModule } from 'ngx-permissions';

@Component({
  imports: [NgxPermissionsModule],
})
```

#### After

```typescript
import { HasPermissionDirective, ExceptPermissionDirective } from 'ngx-signal-permissions';
// Or use PERMISSION_DIRECTIVES for all directives

@Component({
  imports: [HasPermissionDirective, ExceptPermissionDirective],
  // Or: imports: [PERMISSION_DIRECTIVES],
})
```

## Step 5: Update Permission Checks in Code

### Before (ngx-permissions)

```typescript
// Check permission
this.permissionsService.hasPermission('admin').then(hasPermission => {
  if (hasPermission) {
    // ...
  }
});

// Get permissions
this.permissionsService.getPermissions();

// Observable
this.permissionsService.permissions$.subscribe(permissions => {
  // ...
});
```

### After (ngx-signal-permissions)

```typescript
// Check permission - immediate
if (this.store.hasPermission('admin')) {
  // ...
}

// Check permission - reactive (Signal)
const isAdmin = this.store.hasPermissionSignal('admin');
// Use in template: @if (isAdmin()) { ... }

// Get permissions (Signal)
const permissions = this.store.permissionsList; // Signal<string[]>

// React to changes with effect
effect(() => {
  const perms = this.store.permissionsList();
  console.log('Permissions changed:', perms);
});
```

## Step 6: Update Route Guards

### Before (ngx-permissions)

```typescript
import { NgxPermissionsGuard } from 'ngx-permissions';

const routes: Routes = [
  {
    path: 'admin',
    component: AdminComponent,
    canActivate: [NgxPermissionsGuard],
    data: {
      permissions: {
        only: ['ADMIN'],
        redirectTo: '/unauthorized',
      },
    },
  },
];
```

### After (ngx-signal-permissions)

```typescript
import { permissionGuard } from 'ngx-signal-permissions';

const routes: Routes = [
  // Option 1: Inline configuration (recommended)
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component'),
    canActivate: [
      permissionGuard({
        only: 'admin',
        redirectTo: '/unauthorized',
      }),
    ],
  },

  // Option 2: Route data (similar to ngx-permissions)
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component'),
    canActivate: [routePermissionGuard],
    data: {
      permissions: {
        only: ['admin'],
        redirectTo: '/unauthorized',
      },
    },
  },
];
```

## Step 7: Update Role Management

### Before (ngx-permissions)

```typescript
// Add role
this.rolesService.addRole('ADMIN', ['delete', 'edit']);

// Add roles
this.rolesService.addRoles({
  ADMIN: ['delete', 'edit'],
  EDITOR: ['edit'],
});

// Check role
<div *ngxPermissionsOnly="['ADMIN']">Admin only</div>
```

### After (ngx-signal-permissions)

```typescript
// Add role
this.store.addRole('admin', ['delete', 'edit']);

// Add roles
this.store.loadRoles({
  admin: ['delete', 'edit'],
  editor: ['edit'],
});

// Check role in template
<div *hasRole="'admin'">Admin only</div>

// Or with @if (recommended)
isAdmin = hasRole('admin');
// @if (isAdmin()) { ... }
```

## API Mapping Reference

### NgxPermissionsService → PermissionsStore

| ngx-permissions | ngx-signal-permissions |
|-----------------|------------------------|
| `loadPermissions(perms)` | `loadPermissions(perms)` |
| `addPermission(perm)` | `addPermission(perm)` |
| `removePermission(perm)` | `removePermission(perm)` |
| `flushPermissions()` | `flush()` |
| `getPermissions()` | `permissionsList()` (Signal) |
| `hasPermission(perm)` | `hasPermission(perm)` or `hasPermissionSignal(perm)` |
| `permissions$` | `permissionsList` (Signal) |

### NgxRolesService → PermissionsStore

| ngx-permissions | ngx-signal-permissions |
|-----------------|------------------------|
| `addRole(name, perms)` | `addRole(name, perms)` |
| `addRoles(roles)` | `loadRoles(roles)` |
| `removeRole(name)` | `removeRole(name)` |
| `flushRoles()` | `flush()` |
| `getRoles()` | `rolesList()` (Signal) |
| `hasRole(role)` | `hasRole(role)` or `hasRoleSignal(role)` |
| `roles$` | `rolesList` (Signal) |

### Directives

| ngx-permissions | ngx-signal-permissions |
|-----------------|------------------------|
| `*ngxPermissionsOnly` | `*hasPermission` |
| `*ngxPermissionsExcept` | `*exceptPermission` |
| - | `*hasRole` |
| - | `*exceptRole` |

### Guards

| ngx-permissions | ngx-signal-permissions |
|-----------------|------------------------|
| `NgxPermissionsGuard` (canActivate) | `permissionGuard()` |
| `NgxPermissionsGuard` (canLoad) | `permissionMatcher()` |
| `NgxPermissionsGuard` (canActivateChild) | `permissionGuardChild` |

## New Features in ngx-signal-permissions

Features not available in ngx-permissions:

1. **Signal-based Reactivity** - Better performance with Angular Signals
2. **Functional Helpers** - `hasPermission()`, `hasRole()`, `authorize()`, etc.
3. **Policies** - Complex permission rules as reusable entities
4. **Wildcard Permissions** - Hierarchical matching like `admin:*`
5. **Role-based Routing** - Automatic redirects based on user role
6. **Built-in Testing Utilities** - `providePermissionsTesting()`, `createTestStore()`
7. **Renderless Components** - `<when-permitted>`, `<unless-permitted>`

## Troubleshooting

### "Cannot find module 'ngx-signal-permissions'"

Make sure you've installed the package:
```bash
npm install ngx-signal-permissions
```

### Permissions not working after migration

1. Ensure you've added `providePermissions()` to your app config
2. Check that you're loading permissions after authentication
3. Verify the permission names match (case-sensitive)

### Templates not updating

Signals update automatically, but ensure you're:
1. Using the reactive variants (`hasPermissionSignal`, etc.) in components
2. Calling the signal in templates: `@if (isAdmin())` not `@if (isAdmin)`

### Guards not redirecting

Check that:
1. You've specified `redirectTo` in guard config
2. The redirect route exists
3. There are no conflicting guards

---

**Previous:** [Testing](./Testing.md)