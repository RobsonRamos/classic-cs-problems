<div align="center">

# 🧠 Algorithms Exercises

**Solutions to classic algorithmic challenges from HackerRank, GeeksforGeeks and technical interviews, in JavaScript.**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![HackerRank](https://img.shields.io/badge/HackerRank-00EA64?logo=hackerrank&logoColor=black)](https://www.hackerrank.com/)
[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-2F8D46?logo=geeksforgeeks&logoColor=white)](https://www.geeksforgeeks.org/)

</div>

---

## 🔎 Overview

A collection of algorithm problems I solved while practicing for technical interviews. Each file is self-contained: it has the **problem statement** as a comment followed by the **solution**, so you can read it from top to bottom.

| | |
|---|---|
| **Field of study** | Algorithms · Problem solving · Graph traversal · String manipulation · Simulation |
| **Language** | JavaScript (ES6+) |
| **Sources** | HackerRank · GeeksforGeeks · real interview prompts |

---

## 🧠 Why it's challenging

These problems are short to state but easy to get wrong:

- **Graph thinking on a grid.** *Number of Islands* treats a matrix as a graph and needs a flood-fill (DFS) over 8 directions while tracking visited cells.
- **2-D pattern matching.** *The Grid Search* has to find a sub-matrix inside a matrix efficiently and handle overlapping partial matches.
- **Circular simulation.** *Class President* is a variant of the **Josephus problem**. Removing elements from a circle while keeping the right index is a classic source of off-by-one bugs.
- **Edge cases everywhere.** Repeated characters in *First Non-Repeating Character* and duplicates or ordering in *Two Arrays Are Equal*.

---

## 📋 Problems

| # | Problem | Topic | Source | Solution |
|---|---|---|---|---|
| 1 | Number of Islands | Graphs · DFS · Matrix | [GeeksforGeeks](https://www.geeksforgeeks.org/find-number-of-islands/) | [`numberOfIslands.js`](numberOfIslands.js) |
| 2 | The Grid Search | 2-D pattern matching | [HackerRank](https://www.hackerrank.com/challenges/the-grid-search/problem) | [`TheGridSearch.js`](TheGridSearch.js) |
| 3 | Class President (Josephus problem) | Simulation · Circular lists | Interview | [`classPresident.js`](classPresident.js) |
| 4 | The Time in Words | Strings · Edge cases | [HackerRank](https://www.hackerrank.com/challenges/the-time-in-words/problem) | [`TheTimeinWords.js`](TheTimeinWords.js) 🚧 *in progress* |
| 5 | First Non-Repeating Character | Hashing · Strings | [GeeksforGeeks](https://www.geeksforgeeks.org/given-a-string-find-its-first-non-repeating-character/) | [`firstNonRepeatingCharacter.js`](firstNonRepeatingCharacter.js) |
| 6 | Two Arrays Are Equal or Not | Sorting · Arrays | GeeksforGeeks | [`twoArraysAreEqualOrNot.js`](twoArraysAreEqualOrNot.js) |

---

## 🚀 Running

Each file runs on its own with Node.js:

```bash
git clone https://github.com/RobsonRamos/AlgorithmsExercises.git
cd AlgorithmsExercises
node numberOfIslands.js
```

---

## 🔗 Related

- [**DataStructuresAndAlgorithms**](https://github.com/RobsonRamos/DataStructuresAndAlgorithms): data structures and algorithms implemented from scratch, plus 27 test-driven interview problems.

---

<div align="center">

Made with ☕ by [Robson Ramos](https://github.com/RobsonRamos) · Leave a ⭐ if you find it useful

</div>
