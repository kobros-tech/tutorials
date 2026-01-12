# Odoo tutorials

This repository hosts the code for the bases and solutions of the
[official Odoo tutorials](https://www.odoo.com/documentation/16.0/developer/howtos.html).

It has 2 branches for each Odoo version: one for the bases and one for
the solutions. For example, `16.0` and `16.0-solutions`. The first
contains the code of the modules that serve as base for the tutorials,
and the second contains the code of the same modules with the complete
solution.

## Claude Code Migration Command

This repository includes an `/odoo-js-migration` command for [Claude Code](https://claude.ai/code) that helps migrate Odoo JavaScript/Owl code between versions (16.0 → 17.0 → 18.0).

### Using in This Repository

If you have Claude Code installed, simply run:
```
/odoo-js-migration
```

### Using in Another Project

To use this migration command in a different Odoo project:

**Option 1: Copy the command file**
```bash
# In your target project
mkdir -p .claude/commands
cp /path/to/tutorials/.claude/commands/odoo-js-migration.md .claude/commands/
```

**Option 2: Clone and reference**
```bash
# Clone this tutorials repo as a reference
git clone https://github.com/odoo/tutorials.git ~/odoo-tutorials

# In your project, create a command that references it
mkdir -p .claude/commands
cat > .claude/commands/odoo-js-migration.md << 'EOF'
# Odoo JS Migration Reference

Use ~/odoo-tutorials as the reference repository for migration patterns.

Reference branches:
- 16.0-solutions
- 17.0-master-odoo-web-framework-solutions
- master-master-odoo-web-framework-solutions

Run comparisons with:
git -C ~/odoo-tutorials show 16.0-solutions:path/to/file.js
git -C ~/odoo-tutorials diff 16.0-solutions..17.0-master-odoo-web-framework-solutions -- module_name/
EOF
```

**Option 3: Global command (all projects)**
```bash
# Create in your home directory for global access
mkdir -p ~/.claude/commands
cp /path/to/tutorials/.claude/commands/odoo-js-migration.md ~/.claude/commands/
```

### Prerequisites

1. Install [Claude Code CLI](https://claude.ai/code)
2. Ensure this repository (or a clone) has the reference branches fetched:
   ```bash
   git fetch odoo --all
   # Or if cloned from GitHub:
   git remote add odoo https://github.com/odoo/tutorials.git
   git fetch odoo
   ```

### What the Command Provides

- Migration patterns for Owl components, services, patches, and views
- Side-by-side code comparisons between Odoo versions
- Git commands to investigate specific files across versions
- Checklist for migration tasks