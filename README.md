# 🧩 Discrete Mathematics 1 — Course Materials

<p align="center">
  <img alt="University: ELTE" src="https://img.shields.io/badge/University-ELTE-1F4E79?style=for-the-badge">
  <img alt="Program: BSc Computer Science" src="https://img.shields.io/badge/Program-BSc%20Computer%20Science-1F4E79?style=for-the-badge">
  <img alt="Semester: 2" src="https://img.shields.io/badge/Semester-2-6A1B9A?style=for-the-badge">
  <img alt="Summaries: 16" src="https://img.shields.io/badge/Summaries-16-B26A00?style=for-the-badge">
  <img alt="Status: Completed" src="https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge">
</p>

> **Lecture summaries, practice summaries and exam practice for the course Discrete Mathematics 1, sorted class by class.** Made for students who take this course now, prepare for the exam, or want to learn the topic on their own.

---

## 📖 Table of Contents

- [📚 About the Course](#-about-the-course)
- [🧠 Topics Covered](#-topics-covered)
- [📅 Class by Class](#-class-by-class)
- [📂 Repository Structure](#-repository-structure)
- [🔗 External Resources](#-external-resources)
- [📜 Disclaimer](#-disclaimer)
- [🌟 Star This Repo](#-star-this-repo)

---

## 📚 About the Course

| Detail | Info |
|---|---|
| **🏫 University** | Eötvös Loránd University (ELTE), Budapest |
| **🎓 Program** | BSc Computer Science |
| **📆 Semester** | 2 |
| **📘 Lectures** | 6 summaries (PDF and Markdown) |
| **📝 Practices** | 10 summaries (PDF and Markdown) |
| **🧾 Exams** | 14 files in [`exams/`](exams) |

Semester 2 course in discrete mathematics. It covers sets and logic, relations, equivalence relations and partial orders, functions, complex numbers in algebraic and polar form and roots of unity, combinatorics and enumeration, the binomial theorem and inclusion-exclusion, and undirected graphs.

🎯 In this course we learned the language of sets, relations and functions, and how to count and prove things step by step.

---

## 🧠 Topics Covered

- **Sets and logic** — operations, truth tables and quantifiers
- **Relations** — equivalence relations, partial orders and Hasse diagrams
- **Functions** — injective, surjective and bijective
- **Complex numbers** — algebraic and polar form, roots of unity
- **Combinatorics** — permutations, variations, combinations and the pigeonhole principle
- **Binomial theorem and inclusion-exclusion** — expand powers and count sets that overlap
- **Graphs** — degrees, paths and cycles, trees, Euler trails and planar graphs

---

## 📅 Class by Class

The number of a class is also the number at the start of the file names, so every file with `01-` belongs to class 1.

| Class | Lecture | Practice |
|:---:|---|---|
| **01** | [Sets and Logic](<lectures/01-sets-and-logic.pdf>) | [Sets and Logic](<practices/01-sets-and-logic.pdf>) |
| **02** | [Relations](<lectures/02-relations.pdf>) | [Relations](<practices/02-relations.pdf>) |
| **03** | [Relation Properties, Equivalence and Partitions (notes)](<lectures/03-relation-properties-equivalence-notes.pdf>) | [Relation Properties and Equivalence](<practices/03-relation-properties-equivalence.pdf>) |
| **04** | – | [Partial Orders and Functions](<practices/04-partial-orders-functions.pdf>) |
| **05** | [Complex Numbers: Algebraic and Polar Form](<lectures/05-complex-numbers-algebraic-polar.pdf>) | [Complex Numbers: Algebraic and Polar Form](<practices/05-complex-numbers-algebraic-polar.pdf>) |
| **06** | – | [Complex Numbers: Geometry and Roots of Unity](<practices/06-complex-numbers-geometry-roots-of-unity.pdf>) |
| **07** | [Combinatorics](<lectures/07-combinatorics.pdf>) | [Combinatorics](<practices/07-combinatorics.pdf>) |
| **08** | – | [Enumeration Problems](<practices/08-enumeration-problems.pdf>) |
| **09** | [Binomial Theorem and Inclusion-Exclusion](<lectures/09-binomial-theorem-inclusion-exclusion.pdf>) | [Binomial Theorem and Inclusion-Exclusion](<practices/09-binomial-theorem-inclusion-exclusion.pdf>) |
| **10** | [Undirected Graphs](<lectures/10-undirected-graphs.pdf>) | [Undirected Graphs](<practices/10-undirected-graphs.pdf>) |

---

## 📂 Repository Structure

Click a name to open it. ✅ is in this repository, 🔒 is not included.

<details>
<summary><b>Open the file tree</b> (72 lines)</summary>

<pre>
<b>Discrete Mathematics 1/</b>
│
├── ✅ <a href="README.md">README.md</a>
│
├── <b>lectures/</b>  <i>6 summaries (PDF + md) + notes</i>
│   ├── ✅ <a href="lectures/01-sets-and-logic.pdf">01-sets-and-logic</a>  (<a href="lectures/01-sets-and-logic.md">md</a>)
│   ├── ✅ <a href="lectures/02-relations.pdf">02-relations</a>  (<a href="lectures/02-relations.md">md</a>)
│   ├── ✅ <a href="lectures/03-relation-properties-equivalence-notes.pdf">03-relation-properties-equivalence-notes.pdf</a>
│   ├── ✅ <a href="lectures/05-complex-numbers-algebraic-polar.pdf">05-complex-numbers-algebraic-polar</a>  (<a href="lectures/05-complex-numbers-algebraic-polar.md">md</a>)
│   ├── ✅ <a href="lectures/07-combinatorics.pdf">07-combinatorics</a>  (<a href="lectures/07-combinatorics.md">md</a>)
│   ├── ✅ <a href="lectures/09-binomial-theorem-inclusion-exclusion.pdf">09-binomial-theorem-inclusion-exclusion</a>  (<a href="lectures/09-binomial-theorem-inclusion-exclusion.md">md</a>)
│   ├── ✅ <a href="lectures/09-binomial-theorem-inclusion-exclusion-board-binomial-expansion.jpg">09-binomial-theorem-inclusion-exclusion-board-binomial-expansion.jpg</a>
│   └── ✅ <a href="lectures/10-undirected-graphs.pdf">10-undirected-graphs</a>  (<a href="lectures/10-undirected-graphs.md">md</a>)
│
├── <b>practices/</b>  <i>10 summaries (PDF + md) + notes</i>
│   ├── ✅ <a href="practices/01-sets-and-logic.pdf">01-sets-and-logic</a>  (<a href="practices/01-sets-and-logic.md">md</a>)
│   ├── ✅ <a href="practices/01-sets-and-logic-board-1-de-morgan-proof.jpg">01-sets-and-logic-board-1-de-morgan-proof.jpg</a>
│   ├── ✅ <a href="practices/01-sets-and-logic-board-2-subset-truth-table.jpg">01-sets-and-logic-board-2-subset-truth-table.jpg</a>
│   ├── ✅ <a href="practices/01-sets-and-logic-board-3-implication-truth-table.jpg">01-sets-and-logic-board-3-implication-truth-table.jpg</a>
│   ├── ✅ <a href="practices/01-sets-and-logic-notebook-photo-page-1.jpg">01-sets-and-logic-notebook-photo-page-1.jpg</a>
│   ├── ✅ <a href="practices/01-sets-and-logic-notebook-photo-page-2.jpg">01-sets-and-logic-notebook-photo-page-2.jpg</a>
│   ├── ✅ <a href="practices/02-relations.pdf">02-relations</a>  (<a href="practices/02-relations.md">md</a>)
│   ├── ✅ <a href="practices/02-relations-notes-composition-and-properties.pdf">02-relations-notes-composition-and-properties.pdf</a>
│   ├── ✅ <a href="practices/02-relations-notes-domain-image-inverse.pdf">02-relations-notes-domain-image-inverse.pdf</a>
│   ├── ✅ <a href="practices/03-relation-properties-equivalence.pdf">03-relation-properties-equivalence</a>  (<a href="practices/03-relation-properties-equivalence.md">md</a>)
│   ├── ✅ <a href="practices/03-relation-properties-equivalence-notes.pdf">03-relation-properties-equivalence-notes.pdf</a>
│   ├── ✅ <a href="practices/04-partial-orders-functions.pdf">04-partial-orders-functions</a>  (<a href="practices/04-partial-orders-functions.md">md</a>)
│   ├── ✅ <a href="practices/04-partial-orders-functions-notes.pdf">04-partial-orders-functions-notes.pdf</a>
│   ├── ✅ <a href="practices/05-complex-numbers-algebraic-polar.pdf">05-complex-numbers-algebraic-polar</a>  (<a href="practices/05-complex-numbers-algebraic-polar.md">md</a>)
│   ├── ✅ <a href="practices/05-complex-numbers-algebraic-polar-notes.pdf">05-complex-numbers-algebraic-polar-notes.pdf</a>
│   ├── ✅ <a href="practices/06-complex-numbers-geometry-roots-of-unity.pdf">06-complex-numbers-geometry-roots-of-unity</a>  (<a href="practices/06-complex-numbers-geometry-roots-of-unity.md">md</a>)
│   ├── ✅ <a href="practices/07-combinatorics.pdf">07-combinatorics</a>  (<a href="practices/07-combinatorics.md">md</a>)
│   ├── ✅ <a href="practices/07-combinatorics-notes.pdf">07-combinatorics-notes.pdf</a>
│   ├── ✅ <a href="practices/08-enumeration-problems.pdf">08-enumeration-problems</a>  (<a href="practices/08-enumeration-problems.md">md</a>)
│   ├── ✅ <a href="practices/08-enumeration-problems-notes.pdf">08-enumeration-problems-notes.pdf</a>
│   ├── ✅ <a href="practices/09-binomial-theorem-inclusion-exclusion.pdf">09-binomial-theorem-inclusion-exclusion</a>  (<a href="practices/09-binomial-theorem-inclusion-exclusion.md">md</a>)
│   ├── ✅ <a href="practices/09-binomial-theorem-inclusion-exclusion-notes.pdf">09-binomial-theorem-inclusion-exclusion-notes.pdf</a>
│   └── ✅ <a href="practices/10-undirected-graphs.pdf">10-undirected-graphs</a>  (<a href="practices/10-undirected-graphs.md">md</a>)
│
├── <b>exams/</b>  <i>exam papers and solutions</i>
│   ├── ✅ <a href="exams/endterm-sample-2021-unsolved.pdf">endterm-sample-2021-unsolved.pdf</a>
│   ├── ✅ <a href="exams/endterm-sample-2021-with-solutions.pdf">endterm-sample-2021-with-solutions.pdf</a>
│   ├── ✅ <a href="exams/endterm-sample-2024-my-solutions.pdf">endterm-sample-2024-my-solutions.pdf</a>
│   ├── ✅ <a href="exams/endterm-sample-2024-unsolved.pdf">endterm-sample-2024-unsolved.pdf</a>
│   ├── ✅ <a href="exams/exam-list-of-theorems-2024.pdf">exam-list-of-theorems-2024.pdf</a>
│   ├── ✅ <a href="exams/exam-sample-2024-my-solutions.pdf">exam-sample-2024-my-solutions.pdf</a>
│   ├── ✅ <a href="exams/exam-sample-2024-unsolved.pdf">exam-sample-2024-unsolved.pdf</a>
│   ├── ✅ <a href="exams/exam-samples-part-1-my-answers.pdf">exam-samples-part-1-my-answers.pdf</a>
│   ├── ✅ <a href="exams/exam-theorems-with-proofs-my-notes.pdf">exam-theorems-with-proofs-my-notes.pdf</a>
│   ├── ✅ <a href="exams/exam-theory-my-notes.pdf">exam-theory-my-notes.pdf</a>
│   ├── ✅ <a href="exams/midterm-sample-2024-my-solutions.pdf">midterm-sample-2024-my-solutions.pdf</a>
│   ├── ✅ <a href="exams/midterm-sample-2024-unsolved.pdf">midterm-sample-2024-unsolved.pdf</a>
│   ├── ✅ <a href="exams/midterm-test-a-2023-my-solutions.pdf">midterm-test-a-2023-my-solutions.pdf</a>
│   ├── ✅ <a href="exams/midterm-theory-review-notes.pdf">midterm-theory-review-notes.pdf</a>
│   └── 🔒 <i>1 file not included</i>
│
└── <b>university/</b>  <i>course sheets and class notes</i>
    ├── <b>lectures/</b>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-logical-operators.pdf">01-sets-and-logic-proof-logical-operators.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-set-complement.pdf">01-sets-and-logic-proof-set-complement.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-set-intersection.pdf">01-sets-and-logic-proof-set-intersection.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-set-union.pdf">01-sets-and-logic-proof-set-union.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-subset-anti-symmetry.pdf">01-sets-and-logic-proof-subset-anti-symmetry.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-symmetric-difference.pdf">01-sets-and-logic-proof-symmetric-difference.pdf</a>
    │   ├── ✅ <a href="university/lectures/01-sets-and-logic-proof-union-distributes-over-intersection.pdf">01-sets-and-logic-proof-union-distributes-over-intersection.pdf</a>
    │   ├── ✅ <a href="university/lectures/02-relations-slide-15-example-explained.pdf">02-relations-slide-15-example-explained.pdf</a>
    │   ├── ✅ <a href="university/lectures/05-complex-numbers-algebraic-polar-proof-conjugation-and-absolute-value.pdf">05-complex-numbers-algebraic-polar-proof-conjugation-and-absolute-value.pdf</a>
    │   └── 🔒 <i>8 files not included</i>
    ├── <b>practices/</b>
    │   ├── ✅ <a href="university/practices/10-undirected-graphs-solutions-hungarian.pdf">10-undirected-graphs-solutions-hungarian.pdf</a>
    │   └── 🔒 <i>25 files not included</i>
    └── 🔒 <i>other folders: 3 files not included</i>
</pre>

</details>

---

## 🔗 External Resources

| Resource | What it is good for |
|---|---|
| [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/) | Free book with exercises |
| [Mathematics for Computer Science (MIT)](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) | Free lectures and problem sets |
| [Graph Online](https://graphonline.top/en/) | Draw graphs and run algorithms on them |

---

## 📜 Disclaimer

This repository is for learning only. It is a student project, not an official page of ELTE, and not connected to it.

- Slides, exercise sheets, official solutions and exam papers belong to the university and their authors.
- There can be mistakes. Check important things with the official course material.
- Use this material to learn, not to submit it as homework.

---

## 🌟 Star This Repo

If these materials help you, please give this repository a ⭐. It costs one click and helps other students to find it.

Found a mistake? Open an issue, every correction is welcome.

---

<p align="center">
  Made with 🧩 by <a href="https://github.com/ELUCKTRON">ELUCKTRON</a> for computer science students
</p>
