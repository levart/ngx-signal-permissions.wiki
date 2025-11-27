# ngx-signal-permissions

A modern, signal-based Angular library for managing permissions and roles.

## Overview

**ngx-signal-permissions** provides a reactive, signal-based approach to permission management in Angular applications. Built for Angular 17+, it leverages Angular Signals for optimal performance and seamless integration with modern control flow syntax.

> **Security Note:** This library is intended to simplify client-side development workflow in role-based web applications. **DO NOT RELY ONLY ON THESE CHECKS FOR YOUR APPLICATION SECURITY!** Always implement proper server-side authorization.

## Features

- **Signal-based Reactivity** - Built on Angular Signals for optimal performance
- **Modern Control Flow** - Works seamlessly with `@if`, `@for`, `@switch`
- **Functional Helpers** - Clean API with `hasPermission()`, `hasRole()`, etc.
- **Route Guards** - Functional guards with async loading support
- **Policies** - Define complex permission rules as reusable policies
- **Wildcards** - Hierarchical permission matching (`admin:*`)
- **Standalone** - No modules required, fully tree-shakable
- **Testing Utilities** - Built-in testing helpers

## Installation

```bash
npm install ngx-signal-permissions
```

## Quick Start

### 1. Configure providers

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import {
  providePermissions,
  withPermissions,
  withRoles,
} from 'ngx-signal-permissions';

export const appConfig: ApplicationConfig = {
  providers: [
    providePermissions(
      withPermissions(['posts:read', 'posts:write']),
      withRoles({
        admin: ['users:manage', 'settings:edit'],
        editor: ['posts:publish', 'posts:delete'],
      })
    ),
  ],
};
```

### 2. Use in components

```typescript
import { Component } from '@angular/core';
import { hasPermission, hasRole } from 'ngx-signal-permissions';

@Component({
  selector: 'app-dashboard',
  template: `
    @if (canEdit()) {
      <button>Edit Post</button>
    }

    @if (isAdmin()) {
      <admin-panel />
    }
  `,
})
export class DashboardComponent {
  canEdit = hasPermission('posts:write');
  isAdmin = hasRole('admin');
}
```

## Wiki Pages

### Basics
- [Managing Permissions](./Managing-Permissions.md) - Load, add, remove, and check permissions
- [Managing Roles](./Managing-Roles.md) - Define and manage role-based access
- [Controlling Access in Views](./Controlling-Access-in-Views.md) - Directives, pipes, and components

### Routing
- [Usage with Routes](./Usage-with-Routes.md) - Route guards and protection

### Advanced
- [Policies](./Policies.md) - Complex permission rules as reusable policies
- [Common Use Cases](./Common-Use-Cases.md) - Real-world patterns and examples

### Testing & Migration
- [Testing](./Testing.md) - Testing utilities and patterns
- [Migration from ngx-permissions](./Migration-Guide.md) - Migration guide

## Demo

Check out the demo application in `/projects/demo` to see all features in action.

## Version Compatibility

| ngx-signal-permissions | Angular |
|------------------------|---------|
| 1.x                    | 17.x, 18.x |

## Links

- [GitHub Repository](https://github.com/levart/ngx-signal-permissions)
- [npm Package](https://www.npmjs.com/package/ngx-signal-permissions)
- [Issues](https://github.com/levart/ngx-signal-permissions/issues)

## License

MIT