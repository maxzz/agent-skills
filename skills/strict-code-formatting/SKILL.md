---
name: strict-code-formatting
description: Audit and format source code using consistent brace placement, mandatory braces for control-flow bodies, and multiline callback formatting for collection methods and React hooks.
---

# Strict Code Formatting

Use this skill when reviewing, formatting, or modifying source code. Apply the rules in [references/RULES.md](references/RULES.md).

## Required workflow

1. Identify the language and the files or code regions in scope.
2. Inspect the existing code for every rule in `references/RULES.md`.
3. Make the smallest formatting-only changes needed to comply.
4. Preserve program behavior, expressions, callback logic, hook order, and dependency arrays.
5. Review the final diff for accidental semantic changes.

## Rules to enforce

- Always use curly braces for control-flow bodies, including single-statement bodies.
- Put the opening brace on the same line as the control-flow statement.
- Use consistent indentation.
- Put callbacks passed to collection methods such as `forEach`, `map`, `filter`, `find`, `some`, `every`, and `reduce` on a new line immediately after the method call's opening parenthesis. Put the method call's closing delimiter on its own line.
- Apply the same multiline callback layout to React hooks that receive callbacks, including `useEffect`, `useMemo`, `useCallback`, and `useLayoutEffect`.
- For hooks with a dependency array, keep the dependency array and closing `);` together on the same final line. This is intentional and must not be reformatted into a separate closing line.

## Important constraints

- Do not change logic while performing a formatting pass.
- Do not reorder React hooks.
- Do not add, remove, or modify dependencies in a dependency array.
- Do not change callback parameters, return values, or method chaining.
- If a file contains syntax that cannot safely be reformatted, explain the limitation instead of guessing.

## Completion report

After editing, briefly report:
- which files were changed;
- which categories of formatting were corrected;
- whether any sections were left unchanged because a safe formatting-only edit was not possible.
""",
    "skills/strict-code-formatting/references/RULES.md": r"""# Strict Code Formatting Rules

These rules define the required formatting conventions for code maintained with this repository's strict-code-formatting skill.

## 1. Control-flow braces

Every control-flow body must use curly braces, even when it contains only one statement.

Applies to, at minimum:

- `if` / `else`
- `for`
- `for...of`
- `for...in`
- `while`
- `do...while`
- `switch` cases when a block is appropriate for the language and syntax

**Bad**
```js
if (isReady)
    start();
```

**Good**
```js
if (isReady) {
    start();
}
```

## 2. Brace placement

The opening brace must be on the same line as the corresponding control-flow statement (K&R / 1TBS style).

**Bad**
```js
if (isReady)
{
    start();
}
```

**Good**
```js
if (isReady) {
    start();
}
```

## 3. Indentation

Use consistent indentation within each file. In examples in this repository, four spaces are used for each indentation level. Do not mix tabs and spaces within the same file.

## 4. Callback formatting for collection methods

When a method call receives a callback function, place the callback on a new line immediately after the method call's opening parenthesis. Put the method call's closing parenthesis on its own line.

This applies to callback-taking collection methods, including but not limited to:

- `forEach`
- `map`
- `filter`
- `find`
- `findIndex`
- `some`
- `every`
- `reduce`
- `reduceRight`
- `flatMap`

The rule also applies to other equivalent callback-taking collection or array methods.

**Bad**
```js
faces.forEach((face, index) => {
    renderFace(face, index);
});
```

**Good**
```js
faces.forEach(
    (face, index) => {
        renderFace(face, index);
    }
);
```

For concise callbacks, the callback still starts on the next line:

```js
const visibleFaces = faces.filter(
    face => face.visible
);
```

For chained calls, format each callback-taking method independently:

```js
const result = faces
    .filter(
        face => face.visible
    )
    .map(
        face => createViewModel(face)
    );
```

If a method accepts additional arguments after its callback, preserve their order and values. Keep the closing parenthesis on its own line:

```js
items.reduce(
    (total, item) => total + item.value,
    0
);
```

## 5. React hooks that receive callbacks

Apply the same multiline callback layout to React hooks that receive callback functions. This includes, but is not limited to:

- `useEffect`
- `useLayoutEffect`
- `useMemo`
- `useCallback`
- `useImperativeHandle`
- custom hooks that accept a callback argument

The callback must begin on a new line immediately after the hook call's opening parenthesis.

### 5.1 Hooks with dependency arrays

For hooks that take a dependency array, keep the dependency array and the closing `);` together on the same final line.

This specific layout is intentional: it keeps the dependency array visible as the final line when the callback body is folded in an editor.

**Bad**
```js
useEffect(() => {
    subscribe();
}, [source]);
```

**Also bad**
```js
useEffect(
    () => {
        subscribe();
    },
    [source]
);
```

**Good**
```js
useEffect(
    () => {
        subscribe();
    },
    [source]);
```

The same convention applies to `useMemo`:

```js
const value = useMemo(
    () => calculateValue(data),
    [data]);
```

And `useCallback`:

```js
const handleClick = useCallback(
    () => {
        save();
    },
    [save]);
```

### 5.2 Hooks without dependency arrays

If a callback-taking hook does not have a dependency-array argument, put the closing parenthesis and semicolon on their own line:

```js
useSomeHook(
    () => {
        performTask();
    }
);
```

## 6. Preserve semantics

Formatting changes must not alter behavior.

In particular:

- Do not reorder React hooks.
- Do not add, remove, or modify dependency-array entries.
- Do not change callback parameters or callback bodies.
- Do not change method arguments, their order, or their values.
- Do not alter the order or structure of chained calls.
- Do not convert expression-bodied callbacks to block-bodied callbacks, or vice versa, unless explicitly requested.

## 7. Scope and exceptions

Apply these rules consistently to code being edited. If a language, formatter, generated file, or embedded syntax makes a rule inapplicable, preserve valid syntax and explain the exception. Do not force a transformation that could change program behavior.
""",
    "templates/SKILL.md.template": r"""---
name: skill-name
description: A concise description of what the skill does and when to use it.
---

# Skill Title

Describe the skill's purpose and the situations in which it should be used.

## Workflow

1. Inspect the relevant context.
2. Apply the required instructions.
3. Verify the result.
4. Summarize what changed.

## Constraints

- Preserve existing behavior unless the task explicitly requires a behavior change.
- Do not invent missing project details.
- Explain any limitation that prevents safe completion.