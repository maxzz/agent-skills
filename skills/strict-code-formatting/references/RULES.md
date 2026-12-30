# Strict Code Formatting Rules

Version: 1.0

These rules define a consistent block-formatting style for existing and new code.
They are formatting requirements, not permission to change program behavior.

## 1. Mandatory explicit blocks

Every control-flow body that supports an explicit block MUST use one, even when
the body contains only one statement.

Applies to:
- `if`, `else if`, and `else`
- `for`, `for...of`, and `for...in`
- `while` and `do...while`
- `switch`
- `try`, `catch`, and `finally`
- Equivalent language-specific control-flow constructs

Do not invent braces where the language syntax does not support them. Use the
closest valid explicit-block form.

### Bad

```javascript
if (!particle) return;
if (particle) updateParticle(particle);
for (let i = 0; i < count; i++) process(i);
while (isRunning) update();
```

### Good

```javascript
if (!particle) {
    return;
}

if (particle) {
    updateParticle(particle);
}

for (let i = 0; i < count; i++) {
    process(i);
}

while (isRunning) {
    update();
}
```

## 2. Brace placement

Use same-line opening braces (K&R / 1TBS).

### Bad

```javascript
if (condition)
{
  execute();
}
```

### Good

```javascript
if (condition) {
    execute();
}
```

The closing brace goes on its own line and aligns with the beginning of the
control statement. `else` and `else if` stay on the same line as the preceding
closing brace.

## 3. Conditional chains

### Bad

```javascript
if (health <= 0) return;
else if (health < 25) warn();
else recover();
```

### Good

```javascript
if (health <= 0) {
    return;
} else if (health < 25) {
    warn();
} else {
    recover();
}
```

## 4. Nested conditions and loops

### Bad

```javascript
for (const particle of particles) {
    if (particle.active)
        for (let i = 0; i < particle.samples.length; i++)
            updateSample(particle, i);
}
```

### Good

```javascript
for (const particle of particles) {
    if (particle.active) {
        for (let i = 0; i < particle.samples.length; i++) {
            updateSample(particle, i);
        }
    }
}
```

## 5. `switch`

Keep `case` and `default` labels consistently indented. Scoped case blocks may
be used where valid and safe, but do not change intentional fall-through.

### Bad

```javascript
switch (state) {
case "ready":
    start();
    break;
case "error": reportError(); break;
default: reset(); break;
}
```

### Good

```javascript
switch (state) {
    case "ready": {
        start();
        break;
    }

    case "error": {
        reportError();
        break;
    }

    default: {
        reset();
        break;
    }
}
```

If adding a case scope changes semantics or is not valid in the language, do not
add it mechanically. Preserve fall-through exactly.

## 6. `try` / `catch` / `finally`

### Bad

```javascript
try {
    load();
} catch (error) logError(error);
finally { cleanup(); }
```

### Good

```javascript
try {
    load();
} catch (error) {
    logError(error);
} finally {
    cleanup();
}
```

## 7. `do...while`

### Bad

```javascript
do update(); while (needsUpdate);
```

### Good

```javascript
do {
    update();
} while (needsUpdate);
```

## 8. Indentation

- Follow the project's established indentation convention.
- If none exists, use four spaces.
- Indent each nested block by one level.
- Do not mix tabs and spaces within a file.

## 9. Scope and exclusions

These rules do not require rewriting ternary expressions, object literals, arrays,
destructuring, or inline callbacks. Function, class, method, and type declaration
formatting should follow the project's formatter unless separately requested.

Do not modify generated files, vendored dependencies, build output, or minified
files unless explicitly requested.

## 10. Behavior preservation

When formatting existing code, preserve behavior, scope, variable lifetime,
declaration visibility, evaluation order, loop semantics, exception behavior,
and switch fall-through. Do not rename identifiers, alter conditions, change
algorithms, or perform unrelated refactoring.

If adding braces could change scope or behavior, leave the code unchanged and
report the issue for review.

## 11. Completion criteria

A formatting pass is complete only when all applicable control-flow bodies use
explicit blocks, braces and indentation are consistent, unrelated functionality
is unchanged, and relevant checks have been run where practical.
