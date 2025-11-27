# Usage with Routes

ngx-signal-permissions provides functional route guards to protect routes based on permissions and roles.

## Available Guards

| Guard | Interface | Description |
|-------|-----------|-------------|
| `permissionGuard` | `CanActivateFn` | Main guard with inline configuration |
| `permissionMatcher` | `CanMatchFn` | Prevents lazy loading if unauthorized |
| `routePermissionGuard` | `CanActivateFn` | Reads config from route data |
| `permissionGuardChild` | `CanActivateChildFn` | For child routes |
| `roleGuard` | `CanActivateFn` | Role-only convenience guard |
| `roleMatcher` | `CanMatchFn` | Role-based route matcher |
| `defaultRouteRedirectGuard` | `CanActivateFn` | Role-based default routing |

## Basic Usage

### permissionGuard

The primary guard for route protection:

```typescript
import { Routes } from '@angular/router';
import { permissionGuard } from 'ngx-signal-permissions';

export const routes: Routes = [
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
];
```

## Guard Configuration Options

### `only` - Required Permissions

Specify permission(s) the user must have:

```typescript
// Single permission
permissionGuard({ only: 'admin' })

// Multiple permissions (any)
permissionGuard({
  only: ['posts:write', 'posts:edit'],
  strategy: 'any', // User needs at least ONE (default)
})

// Multiple permissions (all)
permissionGuard({
  only: ['posts:write', 'posts:publish'],
  strategy: 'all', // User needs ALL
})
```

### `except` - Forbidden Permissions

Specify permission(s) the user must NOT have:

```typescript
permissionGuard({
  except: 'banned',
  redirectTo: '/account-suspended',
})

// Multiple
permissionGuard({
  except: ['suspended', 'banned', 'trial-expired'],
})
```

### `roles` - Required Roles

Specify role(s) the user must have:

```typescript
permissionGuard({
  roles: 'admin',
  redirectTo: '/unauthorized',
})

// Multiple roles
permissionGuard({
  roles: ['admin', 'editor', 'moderator'],
  strategy: 'any',
})
```

### `redirectTo` - Redirect Path

Where to redirect unauthorized users:

```typescript
// Simple path
permissionGuard({
  only: 'admin',
  redirectTo: '/login',
})

// With query params
permissionGuard({
  only: 'premium',
  redirectTo: '/upgrade?from=premium-feature',
})
```

### `custom` - Custom Validation

For complex authorization logic:

```typescript
permissionGuard({
  custom: (permissions, roles) => {
    // permissions: Set<string>
    // roles: Map<string, string[]>

    const isAdmin = roles.has('admin');
    const isPremium = permissions.has('premium');
    const hasSpecialAccess = permissions.has('special:access');

    return isAdmin || (isPremium && hasSpecialAccess);
  },
  redirectTo: '/access-denied',
})
```

### Combined Configuration

```typescript
permissionGuard({
  only: 'users:manage',           // Required permission
  roles: ['admin', 'hr'],         // OR required role
  except: 'suspended',            // Must NOT have
  strategy: 'any',                // Any condition passes
  redirectTo: '/unauthorized',
})
```

## Route Matcher (Lazy Loading Protection)

Use `permissionMatcher` to prevent lazy-loaded modules from loading if the user lacks permission:

```typescript
{
  path: 'premium',
  loadChildren: () => import('./premium/routes'),
  canMatch: [
    permissionMatcher({
      only: 'premium',
    }),
  ],
}
```

This is more efficient than `canActivate` because it prevents the bundle from being downloaded at all.

## Route Data-Based Guard

Use `routePermissionGuard` to read configuration from route data:

```typescript
import { routePermissionGuard } from 'ngx-signal-permissions';

export const routes: Routes = [
  {
    path: 'settings',
    loadComponent: () => import('./settings/settings.component'),
    canActivate: [routePermissionGuard],
    data: {
      permissions: {
        only: ['settings:view'],
        except: ['banned'],
        redirectTo: '/home',
      },
    },
  },
  {
    path: 'admin/users',
    loadComponent: () => import('./admin/users.component'),
    canActivate: [routePermissionGuard],
    data: {
      permissions: {
        only: 'users:manage',
        roles: 'admin',
        strategy: 'all',
      },
    },
  },
];
```

## Child Route Protection

Use `permissionGuardChild` to protect all child routes:

```typescript
import { permissionGuardChild } from 'ngx-signal-permissions';

{
  path: 'dashboard',
  component: DashboardComponent,
  canActivateChild: [permissionGuardChild],
  children: [
    {
      path: 'analytics',
      component: AnalyticsComponent,
      data: {
        permissions: { only: 'analytics:view' },
      },
    },
    {
      path: 'reports',
      component: ReportsComponent,
      data: {
        permissions: { only: 'reports:view' },
      },
    },
  ],
}
```

## Role Guards

Convenience guards for role-only checks:

```typescript
import { roleGuard, roleMatcher } from 'ngx-signal-permissions';

// Role-based canActivate
{
  path: 'admin',
  canActivate: [
    roleGuard({
      only: 'admin',
      redirectTo: '/unauthorized',
    }),
  ],
}

// Role-based canMatch (lazy loading)
{
  path: 'staff',
  loadChildren: () => import('./staff/routes'),
  canMatch: [
    roleMatcher({
      only: ['admin', 'editor', 'moderator'],
    }),
  ],
}
```

## Role-Based Default Routing

Redirect users to different routes based on their role:

### Configuration

```typescript
// app.config.ts
import { providePermissions, withDefaultRoutes } from 'ngx-signal-permissions';

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(
      withDefaultRoutes({
        routes: [
          { role: 'admin', route: '/admin/dashboard', priority: 1 },
          { role: 'editor', route: '/editor/posts', priority: 2 },
          { role: 'user', route: '/dashboard', priority: 3 },
        ],
        fallback: '/home',
      })
    ),
  ],
};
```

### Using the Guard

```typescript
import { defaultRouteRedirectGuard } from 'ngx-signal-permissions';

export const routes: Routes = [
  {
    path: '',
    canActivate: [defaultRouteRedirectGuard],
    children: [],
  },
];
```

### Programmatic Navigation

```typescript
import { inject } from '@angular/core';
import { RoleRedirectService } from 'ngx-signal-permissions';

export class LoginComponent {
  private roleRedirect = inject(RoleRedirectService);

  async onLoginSuccess() {
    // Navigate to user's default route based on role
    await this.roleRedirect.navigateToDefault();
  }

  // Or get the route without navigating
  getDefaultRoute(): string | null {
    return this.roleRedirect.getDefaultRoute();
  }

  // Reactive version
  defaultRoute = this.roleRedirect.getDefaultRouteSignal();
}
```

## Async Loading Considerations

Guards automatically wait for permissions to finish loading:

```typescript
// Guards wait for isLoading to be false before checking
{
  path: 'protected',
  canActivate: [
    permissionGuard({
      only: 'access',
    }),
  ],
}
```

### After Login Navigation

```typescript
export class AuthService {
  private store = inject(PermissionsStore);
  private router = inject(Router);

  async login(credentials: Credentials) {
    const response = await this.api.login(credentials);

    // Load permissions first
    this.store.loadPermissions(response.permissions);
    this.store.loadRoles(response.roles);

    // Then navigate - guards will allow access
    await this.router.navigate(['/dashboard']);
  }
}
```

## Dynamic Permission Functions

Both `only` and `except` can accept functions that receive route snapshots:

```typescript
{
  path: 'resource/:id',
  canActivate: [
    permissionGuard({
      only: (route, state) => {
        const resourceId = route.paramMap.get('id');
        return `resource:${resourceId}:view`;
      },
      redirectTo: '/unauthorized',
    }),
  ],
}
```

## Complete Example

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import {
  permissionGuard,
  permissionMatcher,
  routePermissionGuard,
  roleGuard,
  defaultRouteRedirectGuard,
} from 'ngx-signal-permissions';

export const routes: Routes = [
  // Default route redirect based on role
  {
    path: '',
    pathMatch: 'full',
    canActivate: [defaultRouteRedirectGuard],
    children: [],
  },

  // Public routes
  {
    path: 'login',
    loadComponent: () => import('./login/login.component'),
  },

  // Permission-protected route
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard/dashboard.component'),
    canActivate: [
      permissionGuard({
        only: 'dashboard:view',
        redirectTo: '/login',
      }),
    ],
  },

  // Role-protected route
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component'),
    canActivate: [
      roleGuard({
        only: 'admin',
        redirectTo: '/unauthorized',
      }),
    ],
  },

  // Lazy module with matcher
  {
    path: 'premium',
    loadChildren: () => import('./premium/routes'),
    canMatch: [
      permissionMatcher({
        only: 'premium',
      }),
    ],
  },

  // Route data-based protection
  {
    path: 'settings',
    loadComponent: () => import('./settings/settings.component'),
    canActivate: [routePermissionGuard],
    data: {
      permissions: {
        only: ['settings:view'],
        redirectTo: '/dashboard',
      },
    },
  },

  // Unauthorized page
  {
    path: 'unauthorized',
    loadComponent: () => import('./unauthorized/unauthorized.component'),
  },
];
```

## API Reference

### permissionGuard(config)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `only` | `string \| string[] \| Function` | - | Required permission(s) |
| `except` | `string \| string[] \| Function` | - | Forbidden permission(s) |
| `roles` | `string \| string[]` | - | Required role(s) |
| `strategy` | `'any' \| 'all'` | `'any'` | Evaluation strategy |
| `redirectTo` | `string \| Function` | - | Redirect path on failure |
| `custom` | `(perms, roles) => boolean` | - | Custom check function |

---

**Previous:** [Controlling Access in Views](./Controlling-Access-in-Views.md)
**Next:** [Policies](./Policies.md)