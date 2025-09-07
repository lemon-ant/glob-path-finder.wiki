# Glob Patterns in Java NIO

This project relies on the **Java NIO `PathMatcher` with `glob:` syntax**.  
Although glob patterns are widely used across tools (Bash, Ant, gitignore, etc.), there is **no single universal specification**.  
The `glob:` implementation in Java NIO follows its own rules, which are important to understand.

---

## Basics

- `*` matches zero or more characters **within a single directory level**.  
- `?` matches a single character.  
- `**` matches zero or more characters **across directory boundaries**.  
- Any other character (including `/`) matches itself literally.

---

## The trap with `**/`

A common assumption is that the pattern:

```
**/*.java
```

matches *all* Java files, including those in the current directory.  
**This is not true in Java NIO.**

- `src/Foo.java` ✅ matched  
- `a/b/Cat.java` ✅ matched  
- `Foo.java` in the base directory ❌ **not matched**  

Why?  
Because the slash (`/`) in the pattern is **literal**.  
Even if `**` can match “zero directories,” the `/` still requires at least one directory boundary in the path.

---

## How to include root-level files as well

To cover both *root files* and *nested files*, you have three options:

1. **Use a double pattern (brace expansion):**
   ```text
   {*.java,**/*.java}
   ```

2. **Drop the slash and match everything ending with `.java`:**
   ```text
   **.java
   ```
   This covers both `Foo.java` in the base directory and files in any depth.

3. **Use GlobPathFinder’s `allowedExtensions` filter:**
   - Keep `includeGlobs` as `**` (or leave empty → match all).
   - Add `allowedExtensions = ["java"]`.
   - This is the most robust and efficient option for large trees.

---

## Comparison with other glob styles

- **POSIX glob** has no `**`; only `*`, `?`, and `[]`.  
- **Bash (`globstar`)** treats `**/` similarly: it requires at least one directory if you put a `/`.  
- **Ant-style glob** interprets `**/*.java` as “any depth of subdirectories,” so it also does not cover root-level files unless combined with `*.java`.

---

## Practical advice

- If you want **all `.java` files everywhere, including the base directory**, prefer:  
  ```text
  **.java
  ```
- If you want **only in subdirectories, not the base directory**, then:  
  ```text
  **/*.java
  ```
- For maximum clarity and explicitness, combine patterns:  
  ```text
  {*.java,**/*.java}
  ```

---

✅ This behavior is **expected** in Java NIO and not a bug.  
Being explicit with your globs ensures predictable results.
