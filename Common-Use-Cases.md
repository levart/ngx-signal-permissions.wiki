# Common Use Cases

This page covers real-world patterns and solutions for common permission management scenarios.

## 1. Loading Permissions After Authentication

### The Challenge

Permissions need to be loaded after the user authenticates, but before protected routes are accessed.

### Solution: Load in Auth Service

```typescript
// auth.service.ts
import { inject, Injectable } from '@angular/core';
import { Router } from '@angular/router';
import { PermissionsStore } from 'ngx-signal-permissions';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private store = inject(PermissionsStore);
  private router = inject(Router);

  async login(credentials: LoginCredentials) {
    const response = await this.api.login(credentials);

    // Load permissions from API response
    this.store.loadPermissions(response.user.permissions);
    this.store.loadRoles(response.user.roles);

    // Navigate to protected route
    await this.router.navigate(['/dashboard']);
  }

  async logout() {
    await this.api.logout();

    // Clear permissions
    this.store.flush();

    await this.router.navigate(['/login']);
  }
}
```

### Solution: Using APP_INITIALIZER

Load permissions before the app starts:

```typescript
// app.config.ts
import { APP_INITIALIZER, inject } from '@angular/core';
import { PermissionsStore } from 'ngx-signal-permissions';

function initializeAuth() {
  const store = inject(PermissionsStore);

  return async () => {
    try {
      const response = await fetch('/api/auth/me', {
        credentials: 'include',
      });

      if (response.ok) {
        const user = await response.json();
        store.loadPermissions(user.permissions);
        store.loadRoles(user.roles);
      }
    } catch {
      // Not authenticated - permissions stay empty
    }
  };
}

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(),
    {
      provide: APP_INITIALIZER,
      useFactory: () => initializeAuth(),
      multi: true,
    },
  ],
};
```

---

## 2. Persisting Permissions After Page Refresh

### The Challenge

When users refresh the page, permissions are lost because they're only stored in memory.

### Solution: LocalStorage Persistence

```typescript
// auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private store = inject(PermissionsStore);

  async login(credentials: LoginCredentials) {
    const response = await this.api.login(credentials);
    const { permissions, roles } = response.user;

    // Store in memory
    this.store.loadPermissions(permissions);
    this.store.loadRoles(roles);

    // Persist to localStorage
    localStorage.setItem('user_permissions', JSON.stringify(permissions));
    localStorage.setItem('user_roles', JSON.stringify(roles));
  }

  restorePermissions() {
    const permissionsJson = localStorage.getItem('user_permissions');
    const rolesJson = localStorage.getItem('user_roles');

    if (permissionsJson) {
      this.store.loadPermissions(JSON.parse(permissionsJson));
    }

    if (rolesJson) {
      this.store.loadRoles(JSON.parse(rolesJson));
    }
  }

  logout() {
    this.store.flush();
    localStorage.removeItem('user_permissions');
    localStorage.removeItem('user_roles');
  }
}
```

```typescript
// app.config.ts
function restorePermissions() {
  const authService = inject(AuthService);
  return () => authService.restorePermissions();
}

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(),
    {
      provide: APP_INITIALIZER,
      useFactory: () => restorePermissions(),
      multi: true,
    },
  ],
};
```

---

## 3. Chaining Auth and Permission Guards

### The Challenge

You need to first check if user is authenticated, then check permissions.

### Solution: Guard Ordering

```typescript
// guards/auth.guard.ts
export const authGuard: CanActivateFn = async () => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (!authService.isAuthenticated()) {
    await router.navigate(['/login']);
    return false;
  }

  return true;
};

// app.routes.ts
import { authGuard } from './guards/auth.guard';
import { permissionGuard } from 'ngx-signal-permissions';

export const routes: Routes = [
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component'),
    canActivate: [
      authGuard,  // First: check authentication
      permissionGuard({ only: 'admin' }),  // Then: check permissions
    ],
  },
];
```

### Solution: Combined Guard

```typescript
// guards/protected.guard.ts
export function protectedGuard(config: { only?: string | string[] }) {
  return async () => {
    const authService = inject(AuthService);
    const store = inject(PermissionsStore);
    const router = inject(Router);

    // Check authentication
    if (!authService.isAuthenticated()) {
      await router.navigate(['/login']);
      return false;
    }

    // Check permissions
    if (config.only) {
      const perms = Array.isArray(config.only) ? config.only : [config.only];
      if (!store.hasAnyPermission(perms)) {
        await router.navigate(['/unauthorized']);
        return false;
      }
    }

    return true;
  };
}

// Usage
{
  path: 'admin',
  canActivate: [protectedGuard({ only: 'admin' })],
}
```

---

## 4. Disabling UI Elements Based on Permissions

### The Challenge

You want to disable (not hide) buttons or form elements based on permissions.

### Solution: Using Pipes

```html
<button [disabled]="!('posts:edit' | hasPermission)">
  Edit Post
</button>

<input
  type="text"
  [disabled]="!('settings:edit' | hasPermission)"
  [(ngModel)]="settingValue"
/>
```

### Solution: Using Signals in Component

```typescript
@Component({
  template: `
    <button [disabled]="!canEdit()">Edit</button>
    <button [disabled]="!canDelete()" [class.hidden]="!canDelete()">Delete</button>
  `,
})
export class PostActionsComponent {
  canEdit = hasPermission('posts:edit');
  canDelete = hasPermission('posts:delete');
}
```

### Solution: Custom Directive (Advanced)

```typescript
@Directive({
  selector: '[disableIfNoPermission]',
  standalone: true,
})
export class DisableIfNoPermissionDirective {
  private store = inject(PermissionsStore);
  private el = inject(ElementRef);

  permission = input.required<string>({ alias: 'disableIfNoPermission' });

  constructor() {
    effect(() => {
      const hasPermission = this.store.hasPermission(this.permission());
      this.el.nativeElement.disabled = !hasPermission;
    });
  }
}

// Usage
<button disableIfNoPermission="posts:edit">Edit</button>
```

---

## 5. Role-Based Navigation Menu

### The Challenge

Show different navigation items based on user roles.

### Solution

```typescript
@Component({
  selector: 'app-nav',
  template: `
    <nav>
      <a routerLink="/dashboard">Dashboard</a>

      @if (isAdmin()) {
        <a routerLink="/admin">Admin Panel</a>
        <a routerLink="/admin/users">User Management</a>
      }

      @if (isEditor()) {
        <a routerLink="/posts">Posts</a>
        <a routerLink="/posts/new">New Post</a>
      }

      @if (isModerator()) {
        <a routerLink="/moderation">Moderation Queue</a>
      }

      <a routerLink="/profile">My Profile</a>
    </nav>
  `,
})
export class NavComponent {
  isAdmin = hasRole('admin');
  isEditor = hasAnyRole(['admin', 'editor']);
  isModerator = hasAnyRole(['admin', 'moderator']);
}
```

---

## 6. Feature Flags with Permissions

### The Challenge

Combine feature flags with permission checks.

### Solution: Custom Policy

```typescript
// feature-flag.service.ts
@Injectable({ providedIn: 'root' })
export class FeatureFlagService {
  private flags = signal<Record<string, boolean>>({});

  isEnabled(flag: string): boolean {
    return this.flags()[flag] ?? false;
  }

  async loadFlags() {
    const response = await fetch('/api/feature-flags');
    this.flags.set(await response.json());
  }
}

// Register policy
const policyService = inject(PolicyService);
const featureFlags = inject(FeatureFlagService);

const newFeaturePolicy: Policy = {
  name: 'canUseNewFeature',
  check: (permissions) => {
    const hasPermission = permissions.has('new-feature:access');
    const flagEnabled = featureFlags.isEnabled('new-feature');
    return hasPermission && flagEnabled;
  },
};

policyService.register(newFeaturePolicy);
```

---

## 7. Resource-Based Permissions

### The Challenge

Check permissions for specific resources (e.g., "can user edit THIS post?").

### Solution: Dynamic Permission Check

```typescript
@Component({
  template: `
    @if (canEdit()) {
      <button (click)="edit()">Edit</button>
    }
  `,
})
export class PostDetailComponent {
  post = input.required<Post>();

  private store = inject(PermissionsStore);

  canEdit = computed(() => {
    const post = this.post();

    // Admin can edit any post
    if (this.store.hasRole('admin')) {
      return true;
    }

    // Author can edit their own posts
    if (this.store.hasPermission('posts:edit:own')) {
      return post.authorId === this.currentUserId;
    }

    // General edit permission
    return this.store.hasPermission('posts:edit');
  });
}
```

### Solution: Backend-Driven Permissions

```typescript
// Load resource-specific permissions from API
async loadPostPermissions(postId: string) {
  const response = await fetch(`/api/posts/${postId}/permissions`);
  const permissions = await response.json();

  // permissions = { canEdit: true, canDelete: false, canPublish: true }
  return permissions;
}

@Component({
  template: `
    @if (permissions()?.canEdit) {
      <button>Edit</button>
    }
  `,
})
export class PostDetailComponent {
  permissions = signal<PostPermissions | null>(null);

  async ngOnInit() {
    const perms = await this.loadPostPermissions(this.postId);
    this.permissions.set(perms);
  }
}
```

---

## 8. Multi-Tenant Permissions

### The Challenge

Different permission sets based on the current tenant/organization.

### Solution

```typescript
@Injectable({ providedIn: 'root' })
export class TenantService {
  private store = inject(PermissionsStore);
  currentTenant = signal<Tenant | null>(null);

  async switchTenant(tenantId: string) {
    // Clear existing permissions
    this.store.flush();

    // Load tenant-specific permissions
    const response = await fetch(`/api/tenants/${tenantId}/permissions`);
    const data = await response.json();

    this.store.loadPermissions(data.permissions);
    this.store.loadRoles(data.roles);

    this.currentTenant.set(data.tenant);
  }
}
```

---

## 9. Permission Debugging

### The Challenge

Debug why a user can or cannot access something.

### Solution: Logging Events

```typescript
// app.config.ts or service
const store = inject(PermissionsStore);

store.events$.subscribe((event) => {
  console.log('[Permissions]', event.type, event);
});

// Logs:
// [Permissions] PERMISSIONS_LOADED { permissions: [...] }
// [Permissions] ROLE_ADDED { role: 'admin' }
// [Permissions] PERMISSION_REMOVED { permission: 'temp' }
```

### Solution: Debug Component

```typescript
@Component({
  selector: 'app-permission-debug',
  template: `
    <details>
      <summary>Permission Debug</summary>
      <h4>Permissions ({{ permCount() }})</h4>
      <ul>
        @for (perm of permissions(); track perm) {
          <li>{{ perm }}</li>
        }
      </ul>

      <h4>Roles ({{ roleCount() }})</h4>
      <ul>
        @for (role of roles(); track role) {
          <li>{{ role }}</li>
        }
      </ul>

      <h4>Effective Permissions</h4>
      <pre>{{ effectivePerms() | json }}</pre>
    </details>
  `,
})
export class PermissionDebugComponent {
  private store = inject(PermissionsStore);

  permissions = this.store.permissionsList;
  roles = this.store.rolesList;
  permCount = this.store.permissionsCount;
  roleCount = this.store.rolesCount;
  effectivePerms = computed(() => Array.from(this.store.effectivePermissions()));
}
```

---

## 10. Async Permission Validation

### The Challenge

Some permissions need server-side validation before allowing access.

### Solution: Custom Policy with Async Check

```typescript
// For route guards
permissionGuard({
  custom: async (permissions, roles) => {
    // Quick client-side check first
    if (!permissions.has('premium:feature')) {
      return false;
    }

    // Server-side validation
    const response = await fetch('/api/validate-premium-access');
    return response.ok;
  },
  redirectTo: '/upgrade',
})
```

---

**Previous:** [Policies](./Policies.md)
**Next:** [Testing](./Testing.md)