# Natural English Programming Language & Compiler

A custom programming language developed for the **Program Compilers** course at the School of Computing (RAF). This language is designed to bridge the gap between human language and code, where logic is expressed as natural English sentences. 

Beyond simple compilation, this project includes a complete **LR Syntax Table Generator** and a sophisticated **Factory-based Lexer**.

---

## 📖 Language Concept

Logic in this language mimics English sentence structures. Every statement ends with a period (`.`) or a colon (`:`), making the source code look like a cohesive paragraph.

### Syntax Examples

| Action | Example Statement | Equivalent in C |
| :--- | :--- | :--- |
| **Declaration** | `Declare number a .` | `int a;` |
| **Assignment** | `The number a takes value of 5 .` | `a = 5;` |
| **Arithmetic** | `Add ( a to b ) then put it in number a .` | `a = a + b;` |
| **Input** | `Load number b .` | `scanf("%d", &b);` |
| **Output** | `Write the number content of a .` | `printf("%d", a);` |
| **Function** | `Function main with no arguments ... :` | `int main() { ... }` |

---

## ⚙️ Technical Architecture

The compiler is built in several distinct stages, following traditional compiler theory.

### 1. The Grammar (`gramatika.txt`)
Defined a Context-Free Grammar (CFG) for the English-style syntax. It supports:
- **Data Types:** `number`, `letter`, `bigDecimalNumber`, `boolean`.
- **Loops:** `For` (range-based) and `While` (conditional).
- **Branching:** `If`, `Else if`, `Else`.
- **Functions:** Complex declarations with multi-argument and specific return types.

### 2. Lexical Analysis (`lexer/`)
The Lexer utilizes a `LineFactory` to classify strings into logical categories. Instead of processing single characters, this compiler treats semantic phrases as tokens (e.g., `is higher than` is analyzed as a single relational operator).
- **ErrorHandler:** Implements custom validation for word order and missing semantic tokens.

### 3. LR Table Generator (`LRTable/`)
Unlike compilers that use pre-generated tables, this project includes a built-in **LR Table Generator Engine**. 
- **States & Transitions:** Automates the calculation of states (`StateDeterminer.java`) and item sets.
- **Set Theory:** Implements logic for generating `Follow Sets`.
- **Excel Exporter:** Automatically exports the resulting state-action table to `LRtable.xlsx` for debugging and architectural visualization.

---

## 🚀 Key Features

- **Human-Readable Syntax:** Write programs that look like structured documentation.
- **Dynamic LR Generator:** The generator can intake any grammar and produce the corresponding parse table.
- **Hybrid Functionality:** Allows mixing of `int` and `char` logic seamlessly (e.g., `Add` operations on letter values).
- **Error Transparency:** Precise reporting for `WordMissing`, `WrongWordOrder`, and `IncorrectWord`.

---

## 🛠 Tech Stack
- **Language:** Java 11
- **Build System:** Maven
- **File Parsing:** Apache POI (Excel Integration)
- **Serialization:** Logic-driven text mapping

---

## 📂 Directory Structure

```text
├── LRtable.xlsx             # The auto-generated compiler parsing table
├── main/
│   ├── src/main/java/
│   │   ├── LRTable/         # Table generation and follow-set engine
│   │   ├── lexer/           # Sentence analyzer and line classification
│   │   ├── scanner/         # File reader
│   │   └── App.java         # Compiler entry point
│   └── src/main/java/MyCode.txt  # Sample source code
```

---

## 📦 How to Use

1.  **Configure Grammar:** Ensure your rules are set in `gramatika.txt`.
2.  **Generate Table:** Run `Generator.java`. This creates the parsing logic and exports it to the Excel file.
3.  **Compile Source:** Place your code in `MyCode.txt`.
4.  **Run Application:**
    ```bash
    mvn clean compile
    java -cp target/pom.xml-1.0-SNAPSHOT.jar App
    ```

## 📄 License
This project was developed for academic purposes at the Union University, School of Computing.
