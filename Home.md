# GlobPathFinder Wiki

Welcome to the **GlobPathFinder** Wiki 👋

This Wiki collects additional notes and clarifications that don’t quite fit into the README but may be useful for users.

---

## About the project

GlobPathFinder is a Java library for recursive filesystem traversal with flexible glob-based filtering.  
It allows you to:

- Include or exclude files and directories using glob patterns  
- Filter by file extensions  
- Limit traversal depth  
- Choose whether to follow symlinks  
- Return absolute, normalized, unique paths  

---

## Special topics

- [Glob patterns in Java NIO](Glob-Patterns-in-Java-NIO) — explains tricky behavior of `**/*.java` vs `**.java`, and how to correctly match both root and nested files.