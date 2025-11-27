# Policies

Policies allow you to define complex permission rules as reusable, named entities. They encapsulate business logic that goes beyond simple permission or role checks.

## Why Use Policies?

Instead of repeating complex permission logic throughout your application:

```typescript
// Without policies - logic repeated everywhere
const canManage =
  this.store.hasPermission('users:read') &&
  this.store.hasAnyPermission(['users:write', 'users:admin']) &&
  this.store.hasAnyRole(['admin', 'hr']) &&
  !this.store.hasRole('suspended');
```

Define it once as a policy:

```typescript
// With policies - clean and reusable
const canManage = checkPolicy('canManageUsers');
```

## Creating Policies

### Using PolicyBuilder

The `PolicyBuilder` provides a fluent API for constructing policies:

```typescript
import { PolicyBuilder } from 'ngx-signal-permissions';

// Simple policy
const canReadPosts = new PolicyBuilder()
  .hasPermission('posts:read')
  .build('canReadPosts');

// Complex policy with AND logic
const canManageUsers = new PolicyBuilder()
  .hasPermission('users:read')                      // Must have read
  .hasAnyPermission(['users:write', 'users:admin']) // AND any of these
  .hasAnyRole(['admin', 'hr'])                      // AND any of these roles
  .lacksRole('suspended')                           // AND must NOT be suspended
  .build('canManageUsers');

// Using OR logic
const canPublishPosts = new PolicyBuilder()
  .hasPermission('posts:write')
  .hasRole('editor')
  .buildOr('canPublishPosts'); // Any condition passes = true
```

### Builder Methods

| Method | Description |
|--------|-------------|
| `hasPermission(perm)` | Must have this permission |
| `hasAnyPermission(perms)` | Must have at least one |
| `hasAllPermissions(perms)` | Must have all |
| `lacksPermission(perm)` | Must NOT have this permission |
| `hasRole(role)` | Must have this role |
| `hasAnyRole(roles)` | Must have at least one role |
| `hasAllRoles(roles)` | Must have all roles |
| `lacksRole(role)` | Must NOT have this role |
| `custom(fn)` | Custom check function |
| `build(name)` | Build with AND logic |
| `buildOr(name)` | Build with OR logic |

### Custom Policy Functions

For complete control, create policies directly:

```typescript
import { Policy } from 'ngx-signal-permissions';

const complexPolicy: Policy = {
  name: 'canAccessFeature',
  check: (permissions, roles) => {
    // permissions: Set<string>
    // roles: Map<string, string[]>

    const isAdmin = roles.has('admin');
    const isPremium = permissions.has('premium');
    const hasFeatureAccess = permissions.has('feature:access');

    // Admin always has access, others need premium + feature access
    return isAdmin || (isPremium && hasFeatureAccess);
  },
};
```

## Registering Policies

### At Application Startup

```typescript
// app.config.ts
import { providePermissions, withPolicies, PolicyBuilder } from 'ngx-signal-permissions';

const canManageUsers = new PolicyBuilder()
  .hasPermission('users:read')
  .hasAnyRole(['admin', 'hr'])
  .build('canManageUsers');

const canPublishPosts = new PolicyBuilder()
  .hasAllPermissions(['posts:write', 'posts:publish'])
  .lacksRole('suspended')
  .build('canPublishPosts');

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(
      withPolicies([canManageUsers, canPublishPosts])
    ),
  ],
};
```

### Dynamically at Runtime

```typescript
import { inject } from '@angular/core';
import { PolicyService, PolicyBuilder } from 'ngx-signal-permissions';

export class FeatureService {
  private policyService = inject(PolicyService);

  registerFeaturePolicies() {
    // Single policy
    const policy = new PolicyBuilder()
      .hasPermission('feature:access')
      .build('canAccessFeature');

    this.policyService.register(policy);

    // Multiple policies
    this.policyService.registerAll([policy1, policy2, policy3]);
  }

  cleanup() {
    // Remove specific policy
    this.policyService.unregister('canAccessFeature');

    // Clear all policies
    this.policyService.clear();
  }
}
```

## Checking Policies

### In Components with Functional Helpers

```typescript
import { checkPolicy, checkAllPolicies, checkAnyPolicy } from 'ngx-signal-permissions';

@Component({
  template: `
    @if (canManage()) {
      <user-management />
    }

    @if (isFullAdmin()) {
      <admin-settings />
    }
  `,
})
export class AdminComponent {
  // Single policy
  canManage = checkPolicy('canManageUsers');

  // All policies must pass
  isFullAdmin = checkAllPolicies(['isAdmin', 'isSuperuser']);

  // Any policy must pass
  hasAnyAccess = checkAnyPolicy(['isAdmin', 'isEditor', 'isModerator']);
}
```

### With PolicyService

```typescript
import { inject } from '@angular/core';
import { PolicyService } from 'ngx-signal-permissions';

export class MyComponent {
  private policyService = inject(PolicyService);

  // Immediate check
  canManage(): boolean {
    return this.policyService.check('canManageUsers');
  }

  // Reactive check (recommended)
  canManageSignal = this.policyService.checkSignal('canManageUsers');

  // Multiple policies - all must pass
  canDoEverything = this.policyService.checkAllSignal([
    'canManageUsers',
    'canPublishPosts',
  ]);

  // Multiple policies - any must pass
  canDoSomething = this.policyService.checkAnySignal([
    'isAdmin',
    'isEditor',
  ]);
}
```

### In Templates with Pipes

```typescript
import { CheckPolicyPipe } from 'ngx-signal-permissions';

@Component({
  imports: [CheckPolicyPipe],
  template: `
    <button [disabled]="!('canPublish' | checkPolicy)">
      Publish
    </button>
  `,
})
export class MyComponent {}
```

### In Templates with Components

```typescript
import { WhenPermittedComponent } from 'ngx-signal-permissions';

@Component({
  imports: [WhenPermittedComponent],
  template: `
    <when-permitted policy="canManageUsers">
      <user-management-panel />
    </when-permitted>
  `,
})
export class MyComponent {}
```

## Organizing Policies

### By Feature

```typescript
// policies/user-policies.ts
export const userPolicies = [
  new PolicyBuilder()
    .hasPermission('users:read')
    .build('canViewUsers'),

  new PolicyBuilder()
    .hasAllPermissions(['users:read', 'users:write'])
    .hasAnyRole(['admin', 'hr'])
    .build('canManageUsers'),

  new PolicyBuilder()
    .hasPermission('users:delete')
    .hasRole('admin')
    .build('canDeleteUsers'),
];

// policies/post-policies.ts
export const postPolicies = [
  new PolicyBuilder()
    .hasPermission('posts:read')
    .build('canViewPosts'),

  new PolicyBuilder()
    .hasAllPermissions(['posts:write', 'posts:publish'])
    .build('canPublishPosts'),
];

// app.config.ts
import { userPolicies } from './policies/user-policies';
import { postPolicies } from './policies/post-policies';

providePermissions(
  withPolicies([...userPolicies, ...postPolicies])
);
```

## Advanced Patterns

### Context-Aware Policies

```typescript
function createOwnershipPolicy(resourceType: string): Policy {
  return {
    name: `canManage${resourceType}`,
    check: (permissions, roles) => {
      // Admin bypasses ownership
      if (roles.has('admin')) return true;

      // Check for ownership permission pattern
      return permissions.has(`${resourceType.toLowerCase()}:own:manage`);
    },
  };
}

// Register
policyService.register(createOwnershipPolicy('Post'));
policyService.register(createOwnershipPolicy('Comment'));
```

### Conditional Logic

```typescript
const premiumFeaturePolicy = new PolicyBuilder()
  .custom((permissions, roles) => {
    const isPremium = permissions.has('subscription:premium');
    const isTrial = permissions.has('subscription:trial');
    const trialExpired = permissions.has('trial:expired');

    return isPremium || (isTrial && !trialExpired);
  })
  .build('canAccessPremiumFeatures');
```

### With External Services

```typescript
export class DynamicPolicyService {
  private policyService = inject(PolicyService);
  private featureFlags = inject(FeatureFlagService);

  registerDynamicPolicies() {
    const policy: Policy = {
      name: 'canUseNewFeature',
      check: (permissions, roles) => {
        const hasPermission = permissions.has('feature:new');
        const featureEnabled = this.featureFlags.isEnabled('new-feature');

        return hasPermission && featureEnabled;
      },
    };

    this.policyService.register(policy);
  }
}
```

## Best Practices

1. **Name policies clearly** - Use `can`, `is`, or `has` prefixes:
   - `canManageUsers`, `canPublishPosts`
   - `isAdmin`, `isPremium`
   - `hasFullAccess`

2. **Keep policies focused** - One responsibility per policy

3. **Document complex policies** - Add comments explaining business logic

4. **Organize by feature** - Group related policies together

5. **Use builders for common patterns** - Custom functions for complex logic

6. **Test policies** - Write unit tests for policy logic

## API Reference

### PolicyBuilder

| Method | Description |
|--------|-------------|
| `hasPermission(perm)` | Require permission |
| `hasAnyPermission(perms)` | Require any of permissions |
| `hasAllPermissions(perms)` | Require all permissions |
| `lacksPermission(perm)` | Forbid permission |
| `hasRole(role)` | Require role |
| `hasAnyRole(roles)` | Require any of roles |
| `hasAllRoles(roles)` | Require all roles |
| `lacksRole(role)` | Forbid role |
| `custom(fn)` | Add custom check |
| `build(name)` | Build with AND logic |
| `buildOr(name)` | Build with OR logic |

### PolicyService

| Method | Returns | Description |
|--------|---------|-------------|
| `register(policy)` | `void` | Register a policy |
| `registerAll(policies)` | `void` | Register multiple |
| `unregister(name)` | `void` | Remove a policy |
| `clear()` | `void` | Remove all policies |
| `check(name)` | `boolean` | Check (immediate) |
| `checkSignal(name)` | `Signal<boolean>` | Check (reactive) |
| `checkAll(names)` | `boolean` | Check all (AND) |
| `checkAllSignal(names)` | `Signal<boolean>` | Check all (reactive) |
| `checkAny(names)` | `boolean` | Check any (OR) |
| `checkAnySignal(names)` | `Signal<boolean>` | Check any (reactive) |

### Policy Interface

```typescript
interface Policy {
  name: string;
  check: (permissions: Set<string>, roles: Map<string, string[]>) => boolean;
}
```

---

**Previous:** [Usage with Routes](./Usage-with-Routes.md)
**Next:** [Common Use Cases](./Common-Use-Cases.md)