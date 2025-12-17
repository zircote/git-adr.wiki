# Use typer for CLI framework

| Property | Value |
|----------|-------|
| **ID** | adr003-use-typer-for-cli-framework |
| **Status** | accepted |
| **Date** | 2025-12-15 |
| **Tags** | git-adr-cli |

# Use typer for CLI framework

**Date**: 2025-12-15
**Status**: Accepted
**Deciders**: User

### Context

The existing skeleton uses click. The product brief suggested typer.

### Decision

Migrate from click to typer.

### Consequences

**Positive:**
- Type hints provide better IDE support
- Automatic shell completion generation
- Built-in rich integration for formatting
- Less boilerplate than click
- Built on click (same underlying engine)

**Negative:**
- Migration effort from existing click code
- Additional dependency (though click is a transitive dep)

---
*Synced from git-adr on 2025-12-17 04:10 UTC*