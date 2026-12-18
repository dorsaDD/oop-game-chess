# Java Chess Game

![Java](https://img.shields.io/badge/Java-17%2B-B45309?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/UI-Java%20Swing-30373D)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

A desktop chess game developed as an object-oriented programming coursework project.

## Highlights

- Interactive chessboard using Java Swing
- Move validation, check, checkmate, stalemate and pawn promotion
- Distinct rule variants and special-square behaviors
- Pluggable rule interfaces and separate piece classes

## Object-oriented structure

| Module | Responsibility |
| --- | --- |
| `src/main/` | Game state and graphical interface |
| `src/main/rules/` | Rule interfaces and variants |
| `src/main/hazards/` | Special-square behaviors |
| `src/piece/` | Chess piece classes |

## Run

Requires Java 17+ and Maven.

```bash
cd ChessGame
mvn compile exec:java
```

Windows: run `ChessGame/run.bat`.

[Detailed project documentation](ChessGame/README.md) · [Java source](ChessGame/src)

This is a coursework implementation; the rules and scenarios are documented in the project README.
