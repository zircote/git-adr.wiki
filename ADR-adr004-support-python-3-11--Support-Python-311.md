# Support Python 3.11+

| Property | Value |
|----------|-------|
| **ID** | adr004-support-python-3-11- |
| **Status** | accepted |
| **Date** | 2025-12-15 |
| **Tags** | git-adr-cli |

# Support Python 3.11+

**Date**: 2025-12-15
**Status**: Accepted
**Deciders**: User

### Context

The existing pyproject.toml required Python 3.12+. Broader compatibility was requested.

### Decision

Lower minimum Python version to 3.11+.

### Consequences

**Positive:**
- Broader user base (3.11 still widely used)
- Longer support window

**Negative:**
- Cannot use 3.12+ only features (few relevant ones)
- Must include tomllib fallback for 3.10 (not needed for 3.11+)

---
*Synced from git-adr on 2025-12-16 07:38 UTC*