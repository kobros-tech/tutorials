# Odoo JS/Owl Migration Command

When migrating Odoo JavaScript code, use this repository's branches as authoritative references.

## Reference Branches

| Branch | Purpose |
|--------|---------|
| `16.0-solutions` | Odoo 16.0 complete JS framework examples |
| `17.0-discover-js-framework-solutions` | Odoo 17.0 intro JS framework |
| `17.0-master-odoo-web-framework-solutions` | Odoo 17.0 advanced web framework |
| `master-discover-js-framework-solutions` | Master branch intro JS |
| `master-master-odoo-web-framework-solutions` | Master branch advanced |
| `master-tutos-solutions` | Master branch tutorials |

## Quick Commands

```bash
# Compare branches
git diff 16.0-solutions..17.0-master-odoo-web-framework-solutions --stat

# View file in specific branch
git show 16.0-solutions:path/to/file.js

# List all JS files in a branch
git ls-tree -r --name-only 17.0-master-odoo-web-framework-solutions | grep "\.js$"
```

## Migration Patterns: 16.0 → 17.0

### 1. Component Definition (Static Properties)

```javascript
// 16.0 - Properties outside class
class MyComponent extends Component { }
MyComponent.template = "module.Template";
MyComponent.components = { Child };

// 17.0 - Static properties inside class
class MyComponent extends Component {
    static template = "module.Template";
    static components = { Child };
    static props = { ... };  // NEW: Props validation
}
```

### 2. Owl Imports

```javascript
// 16.0 - Destructure from global owl
const { Component, useState, onWillStart } = owl;

// 17.0 - Import from @odoo/owl
import { Component, useState, onWillStart, onWillUpdateProps } from "@odoo/owl";
```

### 3. Patch Pattern

```javascript
// 16.0 - String identifier
patch(ControlPanel.prototype, "awesome_tshirt.PatchName", {
    setup() {
        this._super(...arguments);
        // ...
    }
});

// 17.0 - Object only, use super directly
const MyPatch = {
    setup() {
        super.setup(...arguments);
        // ...
    }
};
patch(FormController.prototype, MyPatch);
```

### 4. Service Definition

```javascript
// 16.0
export const myService = {
    dependencies: ["rpc", "orm"],
    async start(env, { rpc, orm }) {
        // async start
        return { ... };
    },
};

// 17.0 - Same pattern but often sync start
const myService = {
    dependencies: ["action", "effect", "notification"],
    start(env, services) {
        // sync start common
        return model;
    },
};
```

### 5. Client Action Registration

```javascript
// 16.0 - Lazy components
registry.category("lazy_components").add("MyAction", MyComponent);

// 17.0 - Actions registry directly
registry.category("actions").add("module.client_action", MyComponent);
```

### 6. View Controller with Props

```javascript
// 16.0 - No props validation
export class GalleryController extends Component {
    setup() { }
}
GalleryController.template = "awesome_gallery.View";
GalleryController.components = { Layout };

// 17.0 - Props validation with standardViewProps
import { standardViewProps } from "@web/views/standard_view_props";

export class GalleryController extends Component {
    static template = "awesome_gallery.GalleryController";
    static props = {
        ...standardViewProps,
        archInfo: Object,
        Model: Function,
        Renderer: Function,
    };
    static components = { Layout };

    setup() { }
}
```

### 7. Extending Controllers

```javascript
// 16.0 - Inherit and override
class CustomKanbanController extends KanbanController { }
CustomKanbanController.template = "module.Template";

// 17.0 - Static inheritance
export class AwesomeKanbanController extends KanbanController {
    static components = { ...KanbanController.components, CustomerList };
    static template = "awesome_kanban.AwesomeKanbanController";

    setup() {
        super.setup();
    }
}
```

### 8. Translation

```javascript
// 16.0
this.env._t("Translated string")

// 17.0 - Same but _t import preferred for static strings
import { _t } from "@web/core/l10n/translation";
_t("Translated string")
```

## Module Restructuring 16.0 → 17.0

| 16.0 Module | 17.0 Module(s) |
|-------------|----------------|
| `owl_playground` | `awesome_owl` |
| `awesome_tshirt` (dashboard) | `awesome_dashboard` |
| `awesome_tshirt` (kanban) | `awesome_kanban` |
| `awesome_gallery` | `awesome_gallery` (unchanged) |
| (new) | `awesome_clicker` |

## File Structure Changes

```
# 16.0 - Subfolder for component + template
awesome_tshirt/static/src/gallery_image/
    gallery_image.js
    gallery_image.xml

# 17.0 - Can be flat files
awesome_gallery/static/src/
    gallery_image.js
    gallery_image.xml
```

## Checklist for Migration

1. [ ] Update Owl imports: `const { X } = owl` → `import { X } from "@odoo/owl"`
2. [ ] Move class properties to static: `Class.prop = x` → `static prop = x`
3. [ ] Update patch syntax: Remove string identifier, use `super.method()` not `this._super()`
4. [ ] Add props validation with `static props = { }`
5. [ ] Update registry categories if needed (`lazy_components` → `actions`)
6. [ ] Import `standardViewProps` for view controllers
7. [ ] Update template references if module renamed
8. [ ] Check `__manifest__.py` asset declarations

## Investigation Commands

When migrating a specific file, run:

```bash
# See the 16.0 version
git show 16.0-solutions:awesome_tshirt/static/src/dashboard/dashboard.js

# See the 17.0 equivalent
git show 17.0-master-odoo-web-framework-solutions:awesome_dashboard/static/src/dashboard.js

# Full diff of a module
git diff 16.0-solutions..17.0-master-odoo-web-framework-solutions -- awesome_gallery/
```
