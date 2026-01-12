# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Odoo tutorial repository containing educational modules that teach Odoo web development (Python backend + Owl.js frontend). The repository uses a branch-per-version pattern with solution variants.

## Reference Branches for Migration

Use these branches as authoritative references when migrating Odoo JS/Owl code:

| Version | Base Branch | Solutions Branch |
|---------|-------------|------------------|
| 16.0 | `remotes/odoo/16.0` | `16.0-solutions` |
| 17.0 | `remotes/odoo/17.0` | `17.0-master-odoo-web-framework-solutions` |
| 18.0 | `remotes/odoo/18.0` | (check for 18.0-solutions variants) |
| 19.0 | `remotes/odoo/19.0` | (check for 19.0 tutorial branches) |

**Current working branch**: `claude` (based on 17.0)

## Modules by Version

### 16.0 Modules
- **awesome_tshirt**: T-shirt order management with dashboard, widgets, Kanban/Form customizations
- **awesome_gallery**: Custom "gallery" view type (MVC pattern)
- **owl_playground**: Owl component playground

### 17.0+ Modules (restructured)
- **awesome_owl**: Renamed from `owl_playground`
- **awesome_dashboard**: Extracted from `awesome_tshirt`
- **awesome_gallery**: Custom gallery view
- **awesome_kanban**: Kanban customizations (new module)
- **awesome_clicker**: Clicker game tutorial (new module)

## Running Tests

### Python Backend Tests
```bash
# Run specific test file with Odoo
odoo-bin -c <config_file> --test-file=awesome_tshirt/tests/test_order_tour.py

# Or using pytest with Odoo
python -m pytest awesome_tshirt/tests/test_order_tour.py
```

Backend tests use `@tagged('post_install', '-at_install')` decorator and `HttpCase` for browser automation tours.

### JavaScript Frontend Tests
Frontend tests use QUnit and run through Odoo's test framework in the browser. Test files are in `static/tests/` directories:
- `awesome_gallery/static/tests/gallery_view_tests.js` - Gallery view unit tests
- `awesome_tshirt/static/tests/counter_tests.js` - Counter component tests
- `awesome_tshirt/static/tests/tours/order_flow.js` - Order flow tour

## Architecture Patterns

### Odoo Module Structure
Each module follows standard Odoo layout:
- `__manifest__.py` - Module metadata, dependencies, and asset declarations
- `models/` - Python ORM models
- `views/` - XML view definitions
- `controllers/` - HTTP route handlers
- `static/src/` - Frontend Owl components
- `static/tests/` - QUnit tests
- `security/` - Access control (ir.model.access.csv)

### Owl Component Pattern
```javascript
/** @odoo-module **/
import { Component } from "@odoo/owl";

export class MyComponent extends Component {
    setup() { /* Initialize state, hooks */ }
}
MyComponent.template = "module_name.TemplateName";
```

### Custom View Type Pattern (awesome_gallery)
Custom views implement four parts:
1. **ArchParser** (`gallery_arch_parser.js`) - Parses view XML architecture
2. **Model** (`gallery_model.js`) - Handles data loading/state
3. **Controller** (`gallery_controller.js`) - Coordinates model and renderer
4. **Renderer** (`gallery_renderer.js`) - Renders the UI

Register via:
```javascript
registry.category("views").add("gallery", galleryView);
```

### Asset Bundles
Assets are declared in `__manifest__.py` under `'assets'` key:
- `web.assets_backend` - Main backend assets
- Custom bundles like `awesome_tshirt.dashboard` for lazy-loaded components

## Key Dependencies

- `awesome_tshirt` depends on: `base`, `web`, `mail`, `awesome_gallery`
- `awesome_gallery` depends on: `web`
- `owl_playground` depends on: `base`, `web`

## Git Workflow

- Main branch: `17.0` (current Odoo version)
- Development branch: `claude`
- Solution branches end with `-solutions` suffix

## Migration Guide: 16.0 → 17.0 → 18.0

### Comparing Versions
```bash
# See file changes between versions
git diff remotes/odoo/16.0..remotes/odoo/17.0 --stat

# View specific file in different version
git show remotes/odoo/18.0:awesome_owl/static/src/main.js

# Compare same file across versions
git diff remotes/odoo/16.0:owl_playground/static/src/main.js remotes/odoo/17.0:awesome_owl/static/src/main.js
```

### Key JS/Owl Changes: 16.0 → 17.0

**Module renaming:**
- `owl_playground` → `awesome_owl`
- Template references: `owl_playground.X` → `awesome_owl.X`

**Import changes:**
```javascript
// 16.0: owl.whenReady from global
owl.whenReady(() => { ... });

// 17.0: Import from @odoo/owl
import { whenReady } from "@odoo/owl";
whenReady(() => { ... });
```

**Mount options:**
```javascript
// 17.0 adds name option
mount(Playground, document.body, { templates, dev: true, name: "Owl Tutorial" });
```

### Key JS/Owl Changes: 17.0 → 18.0

**Major simplification - Use `mountComponent` helper:**
```javascript
// 17.0
import { browser } from "@web/core/browser/browser";
import { mount, whenReady } from "@odoo/owl";
import { templates } from "@web/core/assets";
whenReady(() => {
    mount(Playground, document.body, { templates, dev: true, name: "Owl Tutorial" });
});
// + error handling boilerplate

// 18.0 - Much simpler!
import { whenReady } from "@odoo/owl";
import { mountComponent } from "@web/env";
whenReady(() => mountComponent(Playground, document.body, { dev: true, name: "Owl Tutorial" }));
```

**Removed in 18.0:**
- No need to import `browser` for basic mounting
- No need to import `templates` from `@web/core/assets`
- Error handling is built into `mountComponent`
- Remove `/** @odoo-module **/` header (optional in 18.0)

### Migration Workflow

1. Check target version branch for patterns:
   ```bash
   git checkout remotes/odoo/18.0 -- awesome_owl/static/src/main.js
   ```

2. Compare equivalent files across versions to understand changes

3. Apply version-specific patterns from the reference branches

### Common Migration Tasks

| Task | Command |
|------|---------|
| List all JS files in a version | `git ls-tree -r --name-only remotes/odoo/17.0 \| grep "\.js$"` |
| Check if file exists in version | `git show remotes/odoo/18.0:path/to/file.js` |
| Get full diff for a module | `git diff remotes/odoo/16.0..remotes/odoo/17.0 -- awesome_gallery/` |
