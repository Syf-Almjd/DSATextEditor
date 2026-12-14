# DSA Text Editor

A Java Swing text editor whose undo, redo and copy/paste history is built on explicit **stack** data structures.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue)
![Status](https://img.shields.io/badge/status-academic%20project-lightgrey)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/DSATextEditor)

> **Academic project.** Built for a *Data Structures and Algorithm Analysis* course (see `Slides.pdf`). It is a learning project that demonstrates how a stack models editing history, not a production editor.

## What it does

Most editors hide how undo/redo works. This one makes the data structure the point: every snapshot of the document is pushed onto a `Stack<String>`, undo pops from it onto a second "redo" stack, and redo moves it back. The same idea is used for the copy buffer.

## Features

- Text area with a toolbar: **New, Save, Save to Device, Copy, Paste, Cut, Clear, Font, Style, Read Stack, Undo, Redo, Exit**
- **Undo / Redo** backed by two stacks (`mainStack` and `Redo`)
- A background loop in `main` that periodically pushes snapshots of the current text onto the history stack
- **Read Stack** shows the raw contents of the history stack
- Copy / Cut / Paste backed by a third stack (`CopyPaste`). Copy and Cut operate on the whole editor contents
- **Save to Device** writes the text to a `.txt` file chosen with a file dialog
- Font family (Monospaced, Serif, SansSerif) and Bold / Italic style dialogs
- Exit prompt that offers to save before closing

## Architecture

```mermaid
flowchart LR
    UI["DSATextEditor<br/>Swing toolbar and text area"] --> SS["StackStorage<br/>stacks + editor operations"]
    UI --> F["font<br/>font and style dialogs"]
    UI --> SV["saveFile<br/>JFileChooser, writes .txt"]
    SS --> MS[("mainStack<br/>history snapshots")]
    SS --> RS[("Redo stack")]
    SS --> CP[("CopyPaste stack")]
    F --> SS
    SV --> SS
```

How undo and redo move data between the stacks:

```mermaid
sequenceDiagram
    participant U as User
    participant E as Editor (JTextArea)
    participant M as mainStack
    participant R as Redo stack
    U->>E: types text
    E->>M: push snapshot (Save / background loop)
    U->>E: Undo
    M->>R: pop top snapshot, push to Redo
    M->>E: peek new top, set text
    U->>E: Redo
    R->>M: pop snapshot, push back to mainStack
    R->>E: restore text
```

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Java (default package, no build tool) |
| GUI | Java Swing / AWT (`JFrame`, `JTextArea`, `SpringLayout`) |
| Data structures | `java.util.Stack<String>` x 3 |
| File I/O | `JFileChooser`, `FileWriter` |

## Project structure

```text
DSATextEditor/
├── DSATextEditor.java   # main(), toolbar UI and button handlers
├── StackStorage.java    # the three stacks plus WRITE/UNDO/REDO/COPY/PASTE/CUT/READ
├── font.java            # font family and style dialogs
├── saveFile.java        # save-to-device logic
└── Slides.pdf           # course presentation (intro, objectives, class diagram, demo)
```

## Getting started

Prerequisite: a JDK (the sources have no external dependencies).

```bash
git clone https://github.com/Syf-Almjd/DSATextEditor.git
cd DSATextEditor
mkdir -p out
javac -d out *.java
java -cp out DSATextEditor
```

> **Build note:** as committed, `main` calls `Thread.sleep(500)` outside a `try` block, so `javac` (checked with OpenJDK 27) stops with *unreported exception InterruptedException*. Wrapping that call in the existing `try`/`catch` (or declaring `throws InterruptedException` on `main`) is enough to compile. The repository is kept as submitted.

## Status and limitations

Archived coursework. Known simplifications: copy/cut take the whole text rather than the selection, snapshots are stored as full strings, and there is no test suite.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
