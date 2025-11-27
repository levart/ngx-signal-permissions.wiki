# Testing

ngx-signal-permissions provides utilities to make testing permission-dependent code straightforward.

## Setup

Import testing utilities:

```typescript
import {
  providePermissionsTesting,
  createTestStore,
  expectPermissions,
  expectRoles,
  MockPermissionsStore,
} from 'ngx-signal-permissions/testing';
```

## Testing Components

### Basic Component Test

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

describe('DashboardComponent', () => {
  let fixture: ComponentFixture<DashboardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DashboardComponent],
      providers: [
        providePermissionsTesting({
          permissions: ['posts:read', 'posts:write'],
          roles: {
            editor: ['posts:publish'],
          },
        }),
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
  });

  it('should show edit button for users with write permission', () => {
    fixture.detectChanges();

    const editButton = fixture.nativeElement.querySelector('.edit-btn');
    expect(editButton).toBeTruthy();
  });

  it('should hide delete button without delete permission', () => {
    fixture.detectChanges();

    const deleteButton = fixture.nativeElement.querySelector('.delete-btn');
    expect(deleteButton).toBeFalsy();
  });
});
```

### Testing Permission Changes

```typescript
import { PermissionsStore } from 'ngx-signal-permissions';

describe('DashboardComponent', () => {
  let store: PermissionsStore;
  let fixture: ComponentFixture<DashboardComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DashboardComponent],
      providers: [
        providePermissionsTesting({
          permissions: ['read'],
        }),
      ],
    });

    store = TestBed.inject(PermissionsStore);
    fixture = TestBed.createComponent(DashboardComponent);
  });

  it('should react to permission changes', () => {
    fixture.detectChanges();

    // Initially no edit button
    expect(fixture.nativeElement.querySelector('.edit-btn')).toBeFalsy();

    // Add permission
    store.addPermission('write');
    fixture.detectChanges();

    // Now edit button appears
    expect(fixture.nativeElement.querySelector('.edit-btn')).toBeTruthy();
  });

  it('should react to permission removal', () => {
    store.addPermission('write');
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.edit-btn')).toBeTruthy();

    // Remove permission
    store.removePermission('write');
    fixture.detectChanges();

    expect(fixture.nativeElement.querySelector('.edit-btn')).toBeFalsy();
  });
});
```

### Testing with Policies

```typescript
import { PolicyBuilder } from 'ngx-signal-permissions';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

const canManageUsers = new PolicyBuilder()
  .hasPermission('users:manage')
  .hasRole('admin')
  .build('canManageUsers');

describe('AdminComponent', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [AdminComponent],
      providers: [
        providePermissionsTesting({
          permissions: ['users:manage'],
          roles: { admin: [] },
          policies: [canManageUsers],
        }),
      ],
    });
  });

  it('should show admin panel when policy passes', () => {
    const fixture = TestBed.createComponent(AdminComponent);
    fixture.detectChanges();

    expect(fixture.nativeElement.querySelector('.admin-panel')).toBeTruthy();
  });
});
```

## Testing Services

```typescript
import { TestBed } from '@angular/core/testing';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

describe('MyService', () => {
  let service: MyService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        MyService,
        providePermissionsTesting({
          permissions: ['feature:access'],
        }),
      ],
    });

    service = TestBed.inject(MyService);
  });

  it('should allow access when user has permission', () => {
    expect(service.canAccessFeature()).toBeTrue();
  });

  it('should deny access without permission', () => {
    const store = TestBed.inject(PermissionsStore);
    store.removePermission('feature:access');

    expect(service.canAccessFeature()).toBeFalse();
  });
});
```

## Testing Route Guards

### Testing permissionGuard

```typescript
import { TestBed } from '@angular/core/testing';
import { Router, provideRouter } from '@angular/router';
import { permissionGuard, PermissionsStore } from 'ngx-signal-permissions';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

describe('permissionGuard', () => {
  let router: Router;
  let store: PermissionsStore;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideRouter([
          {
            path: 'admin',
            component: AdminComponent,
            canActivate: [permissionGuard({ only: 'admin' })],
          },
          {
            path: 'unauthorized',
            component: UnauthorizedComponent,
          },
        ]),
        providePermissionsTesting({
          permissions: ['read'],
        }),
      ],
    });

    router = TestBed.inject(Router);
    store = TestBed.inject(PermissionsStore);
  });

  it('should block access without permission', async () => {
    const success = await router.navigate(['/admin']);
    expect(success).toBeFalse();
  });

  it('should allow access with permission', async () => {
    store.addPermission('admin');

    const success = await router.navigate(['/admin']);
    expect(success).toBeTrue();
  });
});
```

### Testing Guard Redirects

```typescript
describe('permissionGuard redirects', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideRouter([
          {
            path: 'premium',
            component: PremiumComponent,
            canActivate: [
              permissionGuard({
                only: 'premium',
                redirectTo: '/upgrade',
              }),
            ],
          },
          {
            path: 'upgrade',
            component: UpgradeComponent,
          },
        ]),
        providePermissionsTesting({
          permissions: [],
        }),
      ],
    });
  });

  it('should redirect to upgrade page', async () => {
    const router = TestBed.inject(Router);

    await router.navigate(['/premium']);

    expect(router.url).toBe('/upgrade');
  });
});
```

## Isolated Test Store

For unit tests without Angular's DI:

```typescript
import { createTestStore } from 'ngx-signal-permissions/testing';

describe('Permission logic', () => {
  it('should check permissions correctly', () => {
    const store = createTestStore({
      permissions: ['read', 'write'],
      roles: {
        editor: ['publish'],
      },
    });

    expect(store.hasPermission('read')).toBeTrue();
    expect(store.hasPermission('delete')).toBeFalse();
    expect(store.hasRole('editor')).toBeTrue();
  });

  it('should handle wildcard permissions', () => {
    const store = createTestStore({
      permissions: ['admin:*'],
    });

    expect(store.hasPermission('admin:read')).toBeTrue();
    expect(store.hasPermission('admin:write')).toBeTrue();
    expect(store.hasPermission('user:read')).toBeFalse();
  });

  it('should support role-based permissions', () => {
    const store = createTestStore({
      permissions: ['basic:read'],
      roles: {
        editor: ['posts:write', 'posts:publish'],
      },
    });

    store.addRole('editor');

    // Has direct permission
    expect(store.hasPermission('basic:read')).toBeTrue();
    // Has role-based permission
    expect(store.hasPermission('posts:write')).toBeTrue();
  });
});
```

## Assertion Helpers

### expectPermissions

```typescript
import { expectPermissions } from 'ngx-signal-permissions/testing';

it('should have correct permissions', () => {
  const store = TestBed.inject(PermissionsStore);

  store.loadPermissions(['read', 'write', 'delete']);

  expectPermissions(store).toContain('read');
  expectPermissions(store).toContain('write');
  expectPermissions(store).not.toContain('admin');
  expectPermissions(store).toHaveLength(3);
});
```

### expectRoles

```typescript
import { expectRoles } from 'ngx-signal-permissions/testing';

it('should have correct roles', () => {
  const store = TestBed.inject(PermissionsStore);

  store.loadRoles({
    admin: ['*'],
    editor: ['posts:write'],
  });

  expectRoles(store).toContain('admin');
  expectRoles(store).toContain('editor');
  expectRoles(store).not.toContain('viewer');
});
```

## Testing Directives

```typescript
import { Component } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HasPermissionDirective } from 'ngx-signal-permissions';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

@Component({
  standalone: true,
  imports: [HasPermissionDirective],
  template: `
    <button *hasPermission="'edit'" class="edit-btn">Edit</button>
    <button *hasPermission="'delete'" class="delete-btn">Delete</button>
  `,
})
class TestHostComponent {}

describe('HasPermissionDirective', () => {
  let fixture: ComponentFixture<TestHostComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TestHostComponent],
      providers: [
        providePermissionsTesting({
          permissions: ['edit'],
        }),
      ],
    });

    fixture = TestBed.createComponent(TestHostComponent);
  });

  it('should show element with permission', () => {
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.edit-btn')).toBeTruthy();
  });

  it('should hide element without permission', () => {
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.delete-btn')).toBeFalsy();
  });
});
```

## Testing Pipes

```typescript
import { TestBed } from '@angular/core/testing';
import { HasPermissionPipe } from 'ngx-signal-permissions';
import { providePermissionsTesting } from 'ngx-signal-permissions/testing';

describe('HasPermissionPipe', () => {
  let pipe: HasPermissionPipe;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        HasPermissionPipe,
        providePermissionsTesting({
          permissions: ['read', 'write'],
        }),
      ],
    });

    pipe = TestBed.inject(HasPermissionPipe);
  });

  it('should return true for existing permission', () => {
    expect(pipe.transform('read')).toBeTrue();
  });

  it('should return false for missing permission', () => {
    expect(pipe.transform('admin')).toBeFalse();
  });
});
```

## Mock Store

For complete control in tests:

```typescript
import { MockPermissionsStore } from 'ngx-signal-permissions/testing';
import { PermissionsStore } from 'ngx-signal-permissions';

describe('Component with mocked store', () => {
  let mockStore: MockPermissionsStore;

  beforeEach(() => {
    mockStore = new MockPermissionsStore();
    mockStore.setPermissions(['read']);
    mockStore.setRoles({ user: [] });

    TestBed.configureTestingModule({
      imports: [MyComponent],
      providers: [
        { provide: PermissionsStore, useValue: mockStore },
      ],
    });
  });

  it('should use mocked permissions', () => {
    expect(mockStore.hasPermission('read')).toBeTrue();

    mockStore.setPermissions(['admin']);
    expect(mockStore.hasPermission('read')).toBeFalse();
    expect(mockStore.hasPermission('admin')).toBeTrue();
  });
});
```

## Best Practices

1. **Use `providePermissionsTesting`** - Cleanest approach for most tests

2. **Test both positive and negative cases**
   ```typescript
   it('should show button with permission', () => { ... });
   it('should hide button without permission', () => { ... });
   ```

3. **Test dynamic changes** - Ensure components react to permission changes

4. **Isolate tests** - Each test should set up its own permissions

5. **Don't over-mock** - Use real services when possible for integration tests

6. **Test guards separately** - Don't mix guard tests with component tests

## API Reference

### providePermissionsTesting(config)

| Option | Type | Description |
|--------|------|-------------|
| `permissions` | `string[]` | Initial permissions |
| `roles` | `Record<string, string[]>` | Initial role definitions |
| `policies` | `Policy[]` | Policies to register |

### createTestStore(config)

Creates an isolated store instance.

| Option | Type | Description |
|--------|------|-------------|
| `permissions` | `string[]` | Initial permissions |
| `roles` | `Record<string, string[]>` | Initial role definitions |

### MockPermissionsStore

| Method | Description |
|--------|-------------|
| `setPermissions(perms)` | Set permissions |
| `setRoles(roles)` | Set roles |
| `clear()` | Clear all data |
| `hasPermission(perm)` | Check permission |
| `hasRole(role)` | Check role |

---

**Previous:** [Common Use Cases](./Common-Use-Cases.md)
**Next:** [Migration Guide](./Migration-Guide.md)