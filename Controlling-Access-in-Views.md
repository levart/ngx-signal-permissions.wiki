# Controlling Access in Views

ngx-signal-permissions provides multiple ways to control what users see in your templates: functional helpers with modern control flow, structural directives, pipes, and renderless components.

## Recommended: Functional Helpers with @if

The cleanest and most modern approach uses functional helpers with Angular's new control flow:

```typescript
import { hasPermission, hasRole, hasAnyPermission } from 'ngx-signal-permissions';

@Component({
  template: `
    @if (canEdit()) {
      <button>Edit</button>
    }

    @if (isAdmin()) {
      <admin-panel />
    } @else {
      <user-panel />
    }

    @if (canManage()) {
      <management-tools />
    }
  `,
})
export class MyComponent {
  canEdit = hasPermission('posts:edit');
  isAdmin = hasRole('admin');
  canManage = hasAnyPermission(['posts:edit', 'posts:delete', 'posts:publish']);
}
```

### Available Helpers

| Helper | Description |
|--------|-------------|
| `hasPermission(perm)` | Check single permission |
| `hasAnyPermission(perms)` | Check any of permissions |
| `hasAllPermissions(perms)` | Check all permissions |
| `lacksPermission(perm)` | Check user LACKS permission |
| `hasRole(role)` | Check single role |
| `hasAnyRole(roles)` | Check any of roles |
| `hasAllRoles(roles)` | Check all roles |
| `lacksRole(role)` | Check user LACKS role |
| `authorize(config)` | Combined check with options |
| `checkPolicy(name)` | Check named policy |

All helpers return `Signal<boolean>`.

---

## Structural Directives

For template-only logic or when migrating from other libraries:

### Import Directives

```typescript
import {
  HasPermissionDirective,
  HasRoleDirective,
  ExceptPermissionDirective,
  ExceptRoleDirective,
  // Or import all at once
  PERMISSION_DIRECTIVES,
} from 'ngx-signal-permissions';

@Component({
  imports: [PERMISSION_DIRECTIVES],
  // ...
})
```

### HasPermissionDirective

```html
<!-- Single permission -->
<button *hasPermission="'delete'">Delete</button>

<!-- Multiple permissions (any) -->
<nav *hasPermission="['admin', 'moderator']">
  Admin Navigation
</nav>

<!-- Multiple permissions (all required) -->
<button *hasPermission="['posts:write', 'posts:publish']; strategy: 'all'">
  Publish Post
</button>
```

### With Else Template

```html
<div *hasPermission="'premium'; else freeTpl">
  <premium-content />
</div>
<ng-template #freeTpl>
  <button>Upgrade to Premium</button>
</ng-template>
```

### With Then and Else Templates

```html
<ng-container *hasPermission="'admin'; then adminTpl; else userTpl">
</ng-container>

<ng-template #adminTpl>
  <admin-dashboard />
</ng-template>

<ng-template #userTpl>
  <user-dashboard />
</ng-template>
```

### HasRoleDirective

```html
<!-- Single role -->
<admin-panel *hasRole="'admin'" />

<!-- Multiple roles (any) -->
<staff-tools *hasRole="['admin', 'editor', 'moderator']" />

<!-- Multiple roles (all required) -->
<super-admin-panel *hasRole="['admin', 'superuser']; strategy: 'all'" />
```

### ExceptPermissionDirective

Show content when user does NOT have permission:

```html
<!-- Show upgrade prompt for non-premium users -->
<div *exceptPermission="'premium'">
  <button>Upgrade Now</button>
</div>

<!-- Show tutorial for inexperienced users -->
<tutorial-banner *exceptPermission="'experienced'" />
```

### ExceptRoleDirective

Show content when user does NOT have role:

```html
<!-- Show to non-admins -->
<contact-support *exceptRole="'admin'" />

<!-- Show upgrade prompt -->
<upgrade-prompt *exceptRole="['premium', 'vip']" />
```

### Directive Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `hasPermission` | `string \| string[]` | Permission(s) to check |
| `hasPermissionStrategy` | `'any' \| 'all'` | How to evaluate multiple (default: 'any') |
| `hasPermissionElse` | `TemplateRef` | Template when not permitted |
| `hasPermissionThen` | `TemplateRef` | Template when permitted |

Same pattern applies for `hasRole`, `exceptPermission`, and `exceptRole`.

---

## Pipes

For quick inline checks in templates:

### Import Pipes

```typescript
import {
  HasPermissionPipe,
  HasRolePipe,
  ExceptPermissionPipe,
  CheckPolicyPipe,
  // Or import all
  PERMISSION_PIPES,
} from 'ngx-signal-permissions';

@Component({
  imports: [PERMISSION_PIPES],
  // ...
})
```

### Usage Examples

```html
<!-- Disable button without permission -->
<button [disabled]="!('edit' | hasPermission)">Edit</button>

<!-- Conditional class -->
<div [class.admin]="'admin' | hasRole">Content</div>

<!-- Show/hide with ngIf -->
<div *ngIf="'premium' | hasPermission">Premium Content</div>

<!-- Check policy -->
<button [disabled]="!('canPublish' | checkPolicy)">Publish</button>
```

### Available Pipes

| Pipe | Returns | Description |
|------|---------|-------------|
| `hasPermission` | `boolean` | Check permission |
| `hasRole` | `boolean` | Check role |
| `exceptPermission` | `boolean` | Check lacks permission |
| `exceptRole` | `boolean` | Check lacks role |
| `hasPermissionSignal` | `Signal<boolean>` | Permission check as Signal |
| `hasRoleSignal` | `Signal<boolean>` | Role check as Signal |
| `checkPolicy` | `boolean` | Check named policy |
| `checkPolicySignal` | `Signal<boolean>` | Policy check as Signal |

---

## Renderless Components

For declarative, component-based permission handling:

### Import Components

```typescript
import {
  WhenPermittedComponent,
  UnlessPermittedComponent,
  PERMISSION_COMPONENTS,
} from 'ngx-signal-permissions';

@Component({
  imports: [WhenPermittedComponent],
  // ...
})
```

### WhenPermittedComponent

```html
<!-- Single permission -->
<when-permitted only="admin">
  <admin-dashboard />
</when-permitted>

<!-- Multiple permissions -->
<when-permitted [only]="['edit', 'delete']" strategy="any">
  <editor-toolbar />
</when-permitted>

<!-- With fallback -->
<when-permitted only="premium">
  <premium-features />
  <ng-template fallback>
    <upgrade-prompt />
  </ng-template>
</when-permitted>

<!-- Role-based -->
<when-permitted role="editor">
  <editor-panel />
</when-permitted>

<!-- Policy-based -->
<when-permitted policy="canManageUsers">
  <user-management />
</when-permitted>
```

### UnlessPermittedComponent

Renders when conditions are NOT met:

```html
<!-- Show to non-premium users -->
<unless-permitted only="premium">
  <upgrade-banner />
</unless-permitted>

<!-- Show to non-admin users -->
<unless-permitted role="admin">
  <contact-admin-message />
</unless-permitted>
```

### Component Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `only` | `string \| string[]` | Required permission(s) |
| `except` | `string \| string[]` | Forbidden permission(s) |
| `role` | `string \| string[]` | Required role(s) |
| `policy` | `string` | Policy to check |
| `strategy` | `'any' \| 'all'` | Evaluation strategy (default: 'any') |

---

## Authorization Events

Directives emit events when authorization status changes:

```html
<div
  *hasPermission="'admin'"
  (permissionsAuthorized)="onAuthorized()"
  (permissionsUnauthorized)="onUnauthorized()"
>
  Admin Content
</div>
```

```typescript
onAuthorized() {
  console.log('User is authorized');
}

onUnauthorized() {
  console.log('User is not authorized');
}
```

---

## Comparison: When to Use What

### Use Functional Helpers + @if (Recommended)

- Cleanest, most modern syntax
- Best type inference
- Easy to compose multiple checks
- Works with Angular's new control flow

```typescript
canEdit = hasPermission('edit');
// @if (canEdit()) { ... }
```

### Use Directives

- Template-only logic without component code
- Need `then`/`else` template support
- Migrating from ngx-permissions or similar

```html
<div *hasPermission="'edit'; else readOnlyTpl">...</div>
```

### Use Pipes

- Quick inline checks
- Property binding (`disabled`, `class`, etc.)
- Minimal template markup

```html
<button [disabled]="!('edit' | hasPermission)">Edit</button>
```

### Use Components

- Declarative, readable templates
- Built-in fallback handling
- Component-based architecture

```html
<when-permitted only="edit">
  <edit-form />
  <ng-template fallback><read-only-view /></ng-template>
</when-permitted>
```

---

**Previous:** [Managing Roles](./Managing-Roles.md)
**Next:** [Usage with Routes](./Usage-with-Routes.md)