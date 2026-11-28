<div align="center">

# 🧠 Classic Problems in Computer Science

**Timeless puzzles that keep the mind sharp, each one reduced to its formal model and solved in JavaScript.**

*"An algorithm must be seen to be believed."* (Donald Knuth)

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Topic](https://img.shields.io/badge/topic-Theoretical_CS-blueviolet)](#)
[![Field](https://img.shields.io/badge/field-Graph_Theory_·_Combinatorics_·_Pattern_Matching-informational)](#)

[Motivation](#-motivation) •
[Problem catalogue](#-problem-catalogue) •
[Problems in depth](#-problems-in-depth) •
[Running](#-running)

</div>

---

## 🔭 Motivation

Every engineer uses frameworks. Fewer can look at a messy, real-world question and see the **classic problem hiding underneath**: a graph whose components need counting, a recurrence nearly two thousand years old, a pattern to find inside a matrix.

This repository is a **mental gym**. Each problem is short to state, sits on a well-studied body of theory, and is easy to get subtly wrong. The goal is not only to reach the right answer but to **name the underlying model**, reason about its **complexity**, and recognize it the next time it turns up in disguise.

| | |
|---|---|
| **Field of study** | Algorithm design · Graph theory · Combinatorics · String & pattern matching · Computational complexity |
| **Language** | JavaScript (ES6+) |
| **Origins** | Classical mathematics, HackerRank, GeeksforGeeks, technical interviews |

---

## 🧪 Problem catalogue

| # | Problem | Underlying model | Field | Reference complexity | Status |
|---|---|---|---|---|---|
| 1 | [**The Josephus Problem**](#1-the-josephus-problem) | Elimination on a circular sequence | Combinatorics · Recurrences | `O(n)` with the recurrence | ✅ [`classPresident.js`](classPresident.js) |
| 2 | [**Counting Islands**](#2-counting-islands) | Connected components of an implicit graph | Graph theory | `O(R·C)` | ✅ [`numberOfIslands.js`](numberOfIslands.js) |
| 3 | [**First Unique Symbol**](#3-first-unique-symbol) | Frequency counting over a stream | Hashing | `O(n)` | ✅ [`firstNonRepeatingCharacter.js`](firstNonRepeatingCharacter.js) |
| 4 | [**Multiset Equality**](#4-multiset-equality) | Equivalence of unordered collections | Sorting · Hashing | `O(n log n)` / `O(n)` | ✅ [`twoArraysAreEqualOrNot.js`](twoArraysAreEqualOrNot.js) |
| 5 | [**2-D Pattern Matching**](#5-2-d-pattern-matching) | Sub-matrix search | Stringology | `O(R·C)` (Baker–Bird) | 🚧 [`TheGridSearch.js`](TheGridSearch.js) |
| 6 | [**Time to Language**](#6-time-to-language) | Mapping numbers to natural language | Formal languages | `O(1)` | 🚧 [`TheTimeinWords.js`](TheTimeinWords.js) |

> ✅ solved · 🚧 problem statement recorded, solution in progress

---

## 🔬 Problems in depth

### 1. The Josephus Problem

> *n people stand in a circle. Going around, every k-th person is eliminated until only one remains. Who survives?*

The story goes back to the historian **Flavius Josephus** (1st century AD). The problem became a classic of combinatorics and is studied at length in Knuth's *Concrete Mathematics*. Here it appears in disguise as a teacher electing a **class president** by walking around a circle of students.

**Why it's hard:** removing elements while walking a circular structure is a breeding ground for off-by-one errors. Every removal shifts the indices behind it.

**The theory:** the survivor follows a recurrence:

$$J(1, k) = 0, \qquad J(n, k) = \big(J(n-1, k) + k\big) \bmod n$$

which yields an `O(n)` solution. For `k = 2` there is even a closed form based on the binary representation of `n`. The solution in this repo uses **direct simulation** and checks it against known cases (for example `n = 100, k = 2 → 73`).

---

### 2. Counting Islands

> *Given a binary matrix, count the groups of connected `1`s.*

**The model:** the matrix is an **implicit graph**. Each land cell is a vertex, and adjacent land cells share an edge. Counting islands means counting **connected components**, one of the most basic questions in graph theory.

**Why it's hard:** the graph is never built explicitly. You have to traverse it in place, stay within the boundaries, include diagonal neighbours and never visit a cell twice.

**The approach:** scan the grid. Each unvisited land cell starts a new island and triggers a recursive **flood fill** (depth-first search) that marks every reachable cell. Each cell is processed a constant number of times, which gives `O(R·C)`. Union-Find (disjoint sets) is an equally classic alternative.

---

### 3. First Unique Symbol

> *Return the first character in a string that never repeats.*

**The model:** a **frequency count** over a sequence, the same building block behind compression, cryptanalysis and streaming algorithms.

**The approach:** one pass builds a frequency table in a hash map, and a second pass finds the first symbol whose count is 1. Linear time and memory proportional to the alphabet size.

---

### 4. Multiset Equality

> *Do two arrays contain exactly the same elements, regardless of order?*

**The model:** checking whether two **multisets** are equal.

**The trade-off:** a **canonical form** (sorting both arrays, then comparing) costs `O(n log n)` and needs no extra structure. A **hash-based** frequency comparison runs in `O(n)` expected time but uses more memory. The solution here uses the canonical-form approach.

---

### 5. 2-D Pattern Matching

> *Does a small digit grid appear as a contiguous block inside a larger grid?*

**The model:** the two-dimensional generalization of **string matching**. The naive approach costs `O(R·C·r·c)`. The **Baker–Bird** algorithm (Aho–Corasick on rows, KMP on columns) and **2-D Rabin–Karp** hashing reduce it to near-linear time. These ideas come from bioinformatics, image recognition and plagiarism detection.

---

### 6. Time to Language

> *Convert `5:47` into "thirteen minutes to six".*

**The model:** a small **translation from numbers into natural language**. The difficulty is not computation but **specification**: "o'clock", "quarter past", "half past", singular and plural, and the switch from *past* to *to* after the half hour. A good exercise in covering edge cases exhaustively.

---

## 🚀 Running

Each file runs on its own with Node.js:

```bash
git clone https://github.com/RobsonRamos/classic-cs-problems.git
cd classic-cs-problems
node classPresident.js      # → "All tests pass!"
```

---

## 📚 Further reading

- R. Graham, D. Knuth, O. Patashnik, *Concrete Mathematics*: chapter 1 covers the Josephus problem.
- T. Cormen et al., *Introduction to Algorithms (CLRS)*: graph search, hashing and string matching.
- D. Gusfield, *Algorithms on Strings, Trees, and Sequences*: pattern matching, including 2-D.
- R. Sedgewick & K. Wayne, *Algorithms*, 4th ed.

## 🔗 Related

- [**DataStructuresAndAlgorithms**](https://github.com/RobsonRamos/DataStructuresAndAlgorithms): data structures and algorithms implemented from scratch, plus 27 test-driven interview problems.

---

## 📄 License

Distributed under the [MIT License](LICENSE). © 2020 Robson Ramos

---

<div align="center">

Made with ☕ by [Robson Ramos](https://github.com/RobsonRamos) · Leave a ⭐ if a puzzle here made you think

</div>
