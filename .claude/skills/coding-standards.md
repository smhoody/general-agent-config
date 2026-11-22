---
name: coding-standards
description: Baseline cross-project coding conventions for naming, readability, immutability, and code-quality review. Use detailed frontend or backend skills for framework-specific patterns. Use when reviewing code quality or naming with no framework-specific skill that applies.
---

# Coding Standards & Best Practices

Baseline coding conventions applicable across projects.

## When to Activate

- Starting a new project or module
- Reviewing code for quality and maintainability
- Refactoring existing code to follow conventions
- Enforcing naming, formatting, or structural consistency
- Setting up linting, formatting, or type-checking rules
- Onboarding new contributors to coding conventions

## Scope Boundaries

Activate this skill for:
- descriptive naming
- immutability defaults
- readability, KISS, DRY, and YAGNI enforcement
- error-handling expectations and code-smell review

Do not use this skill as the primary source for:
- React composition, hooks, or rendering patterns
- backend architecture, API design, or database layering
- domain-specific framework guidance when a narrower ECC skill already exists

## Code Quality Principles

### 1. Readability First
- Code is read more than written
- Clear variable and function names
- Self-documenting code preferred over comments
- Consistent formatting

### 2. KISS (Keep It Simple, Stupid)
- Simplest solution that works
- Avoid over-engineering
- No premature optimization
- Easy to understand > clever code

### 3. DRY (Don't Repeat Yourself)
- Extract common logic into functions
- Create reusable components
- Share utilities across modules
- Avoid copy-paste programming

### 4. YAGNI (You Aren't Gonna Need It)
- Don't build features before they're needed
- Avoid speculative generality
- Add complexity only when required
- Start simple, refactor when needed

### When to Comment

```py
# Good: Explain why, not what
# Use exponential backoff to avoid overwhelming the API during outages
delay = min(1000 * (retry_count ** 2), 30000)

# Deliberately using mutation here for performance with large arrays
items.push(new_item)

# Bad: Stating the obvious
# Increment counter by 1
count++

# Set name to user's name
name = user.name
```

## Code Smell Detection

Watch for these anti-patterns:

### 1. Long Functions
```py
# Bad: Function > 50 lines
def process_market_data()
  ...
  # 100 lines of code


# Good: Split into smaller functions
def process_market_data() {
  validated = validate_data()
  transformed = transform_data(validated)
  return save_data(transformed)
}
```

### 2. Deep Nesting
```py
# Bad: 5+ levels of nesting
if user:
  if user.is_admin:
    if market:
      if market.is_active:
        if has_permission:
          # Do something


# Good: Early returns
if not user: return
if not user.is_admin: return
if not market: return
if not market.is_active: return
if not has_permission: return

# Do something
```

### 3. Magic Numbers
```py
# Bad: Unexplained numbers
if retry_count > 3: ...
timeout(callback, 500)

# Good: Named constants
MAX_RETRIES = 3
DEBOUNCE_DELAY_MS = 500

if retry_count > MAX_RETRIES: ...
timeout(callback, DEBOUNCE_DELAY_MS)
```

**Remember**: Code quality is not negotiable. Clear, maintainable code enables rapid development and confident refactoring.