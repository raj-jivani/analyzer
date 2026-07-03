<div align="center">

<img src="images/banner.png" alt="Analyzer Banner" width="100%"/>

# 📊 Analyzer

### A powerful NumPy-based Array Analyzer & Transformer built with Python and Jupyter Notebook

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-22c55e?style=for-the-badge)]()
[![GitHub Stars](https://img.shields.io/github/stars/raj-jivani/analyzer?style=for-the-badge&color=f59e0b)](https://github.com/raj-jivani/analyzer/stargazers)

<br/>

[🚀 Get Started](#-installation) · [📖 Documentation](#-how-it-works) · [🐛 Report Bug](https://github.com/raj-jivani/analyzer/issues) · [💡 Request Feature](https://github.com/raj-jivani/analyzer/issues)

</div>

---

## 📚 Table of Contents

- [📌 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🛠️ Technologies Used](#️-technologies-used)
- [📁 Project Structure](#-project-structure)
- [⚙️ Installation](#️-installation)
- [▶️ Usage](#️-usage)
- [⚙️ How it Works](#️-how-it-works)
- [📸 Screenshots](#-screenshots)
- [💡 Example](#-example)
- [🔮 Future Improvements](#-future-improvements)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👤 Author](#-author)
- [⭐ Support](#-support)

---

## 📌 About the Project

<img src="images/home.png" alt="Analyzer Home Screen" width="100%"/>

**Analyzer** is a feature-rich, menu-driven Python application powered by **NumPy** for creating, manipulating, and analyzing multi-dimensional arrays. Whether you are working with simple 1D arrays or complex 3D tensors, Analyzer provides an intuitive interface for performing mathematical operations, statistical computations, and array transformations — all from an interactive Jupyter Notebook environment.

This project was built as a hands-on exploration of NumPy's core capabilities, demonstrating real-world array operations through a clean, structured workflow.

> 💡 **Tip:** Analyzer is perfect for students learning NumPy, data science enthusiasts, and developers who want a quick interactive tool for array experimentation.

---

## ✨ Features

### 🔢 Array Creation

| Feature | Description | Status |
|---------|-------------|--------|
| 1D Array | Create a flat array from space-separated integers | ✅ Implemented |
| 2D Array | Create a matrix with custom rows and columns | ✅ Implemented |
| 3D Array | Create a tensor with depth, rows, and columns | ✅ Implemented |

### ➕ Mathematical Operations

| Operation | Description | Status |
|-----------|-------------|--------|
| Addition | Element-wise addition of two arrays | ✅ Implemented |
| Subtraction | Element-wise subtraction of two arrays | ✅ Implemented |
| Multiplication | Element-wise multiplication of two arrays | ✅ Implemented |
| Division | Element-wise division of two arrays | ✅ Implemented |

### 🔗 Array Operations

| Operation | Description | Status |
|-----------|-------------|--------|
| Combine Arrays | Vertically stack two arrays using `np.vstack` | ✅ Implemented |
| Split Array | Split array into N equal parts using `np.split` | ✅ Implemented |

### 🔍 Search & Sort

| Operation | Description | Status |
|-----------|-------------|--------|
| Search Element | Find the index of a value using `np.where` | ✅ Implemented |
| Sort Array | Sort array in ascending order using `np.sort` | ✅ Implemented |

### 📈 Statistics & Aggregates

| Statistic | NumPy Function | Status |
|-----------|---------------|--------|
| Sum | `np.sum()` | ✅ Implemented |
| Mean | `np.mean()` | ✅ Implemented |
| Median | `np.median()` | ✅ Implemented |
| Maximum | `np.max()` | ✅ Implemented |
| Minimum | `np.min()` | ✅ Implemented |

---

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) | 3.10+ | Core programming language |
| ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat&logo=numpy&logoColor=white) | 1.24+ | Array creation and mathematical operations |
| ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) | 7.0+ | Interactive notebook environment |

---

## 📁 Project Structure

```
analyzer/
│
├── 📓 analyzer.ipynb          # Main Jupyter Notebook — all classes, functions & menu
├── 📁 images/                 # Screenshots and banner assets
│   ├── banner.png             # Project banner (to be created)
│   ├── home.png               # Main menu screenshot
│   ├── create-array.png       # Array creation screenshot
│   ├── math-operation.png     # Math operations screenshot
│   ├── statistics.png         # Statistics screenshot
│   └── search-sort.png        # Search & sort screenshot
├── 📄 README.md               # Project documentation
└── 📄 LICENSE                 # MIT License
```

---

## ⚙️ Installation

### Prerequisites

Make sure you have the following installed on your system:

- [Python 3.10+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/)
- [Jupyter Notebook](https://jupyter.org/install)

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/raj-jivani/analyzer.git
```

**2. Navigate into the project folder**

```bash
cd analyzer
```

**3. Install required dependencies**

```bash
pip install numpy jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

In the Jupyter interface that opens in your browser, click on `analyzer.ipynb` to open and run the project.

> 💡 **Tip:** You can also use [JupyterLab](https://jupyterlab.readthedocs.io/) (`pip install jupyterlab`) for a more modern notebook experience.

---

## ▶️ Usage

Once the notebook is open, run all cells from top to bottom. The interactive menu will appear in the output of the final cell.

```
========================================
Welcome to the Numpy Analyzer!
========================================

Choose an option:

1. Create a numpy array
2. Perform Mathematical Operation
3. Combine or Split Array
4. Search, Sort, or Filter Arrays
5. Compute Aggregates and Statistics
6. Exit
```

Follow the on-screen prompts to navigate through the menu and perform operations on your arrays.

---

## ⚙️ How it Works

Analyzer follows a layered, menu-driven architecture:

<details>
<summary><strong>🔷 Layer 1 — Array Classes</strong></summary>

Three OOP classes handle array creation:

- **`Array_1D(ele)`** — Takes space-separated input, converts to `int`, and creates a 1D NumPy array
- **`Array_2D(ele, rows, columns)`** — Parses input and reshapes into a 2D matrix using `np.reshape()`
- **`Array_3D(ele, depth, rows, columns)`** — Parses input and reshapes into a 3D tensor

Each class stores the created array in a global `array` variable for downstream operations.

</details>

<details>
<summary><strong>🔷 Layer 2 — Standalone Operation Functions</strong></summary>

All mathematical, aggregate, and array manipulation functions operate on the globally stored `array`:

- They read the current `array` using `np.array(array)`
- Prompt the user for a second array of matching shape when needed
- Output the result directly to the notebook console

</details>

<details>
<summary><strong>🔷 Layer 3 — Menu Dispatcher</strong></summary>

A `while True` loop presents the main menu. Python 3.10+ `match/case` dispatches each choice to its corresponding sub-menu or function. Nested `while True` loops handle sub-menus for options 1–5, each with a "Go back" option.

</details>

### Workflow Diagram

```
START
  └── Main Menu (while True + match/case)
        ├── 1. Create Array
        │     ├── 1D → Array_1D.create1D()
        │     ├── 2D → Array_2D.create2D()
        │     └── 3D → Array_3D.create3D()
        │                    ↓
        │             global array updated
        │
        ├── 2. Math Operations → addition / subtraction / multiplication / division
        ├── 3. Combine / Split → np.vstack / np.split
        ├── 4. Search / Sort   → np.where / np.sort
        ├── 5. Statistics      → np.sum / mean / median / max / min
        └── 6. Exit → break
```

---

## 📸 Screenshots

<details>
<summary><strong>🖥️ View all screenshots</strong></summary>

### Main Menu
<img src="images/home.png" alt="Main Menu" width="80%"/>

### Create Array
<img src="images/create-array.png" alt="Create Array" width="80%"/>

### Mathematical Operations
<img src="images/math-operation.png" alt="Math Operations" width="80%"/>

### Statistics
<img src="images/statistics.png" alt="Statistics" width="80%"/>

### Search & Sort
<img src="images/search-sort.png" alt="Search and Sort" width="80%"/>

</details>

> 📷 **Recommended additional screenshots:**
> - `images/combine.png` — showing `np.vstack` output side by side
> - `images/split.png` — showing array split into N parts
> - `images/3d-array.png` — showing a 3D tensor output
> - `images/demo.gif` — an animated GIF walkthrough of the full menu flow

---

## 💡 Example

**Creating a 2D Array and computing statistics:**

```
Enter your choice: 1
Select the type of array to create: 2

Enter number of rows: 3
Enter number of columns: 3
Enter 9 elements for array separated by space: 1 2 3 4 5 6 7 8 9

2D Array:
 [[1 2 3]
  [4 5 6]
  [7 8 9]]

Enter your choice: 5
Choose an aggregate/statistical operation: 2

Mean:  5.0
```

**Filtering with threshold:**

```
Enter your choice: 2
Choose Mathematical Operation: 1

Enter 9 elements for array separated by space: 9 8 7 6 5 4 3 2 1

Addition:
 [[10 10 10]
  [10 10 10]
  [10 10 10]]
```

---

## 🔮 Future Improvements

Here are planned enhancements to make Analyzer even more powerful:

| # | Feature | Description | Priority |
|---|---------|-------------|----------|
| 1 | 🧮 Matrix Operations | Dot product, transpose, inverse, determinant via `np.linalg` | 🔴 High |
| 2 | 📂 File Import/Export | Load arrays from CSV/JSON and export results | 🔴 High |
| 3 | 📊 Visualization | Plot arrays and statistics using `matplotlib` and `seaborn` | 🟡 Medium |
| 4 | 🖼️ GUI Interface | Build a `tkinter` or `streamlit` frontend to replace the CLI | 🟡 Medium |
| 5 | ⚡ Performance Optimization | Benchmark operations with `timeit`; vectorize all loops | 🟡 Medium |
| 6 | 🛡️ Error Handling | Graceful validation for shape mismatches, invalid inputs, zero division | 🔴 High |
| 7 | 🧪 Unit Testing | Test suite using `pytest` and `numpy.testing` | 🟡 Medium |
| 8 | 🖥️ CLI Arguments | Support `argparse` for scripted, non-interactive usage | 🟢 Low |
| 9 | 🔁 Broadcasting | Demonstrate NumPy broadcasting rules interactively | 🟢 Low |
| 10 | 📦 PyPI Package | Package as an installable CLI tool via `pip install analyzer` | 🟢 Low |

---

## 🤝 Contributing

Contributions are what make the open-source community such a great place to learn and grow. Any contributions you make are **greatly appreciated**.

**How to contribute:**

1. **Fork** the repository

```bash
git clone https://github.com/raj-jivani/analyzer.git
```

2. **Create** your feature branch

```bash
git checkout -b feature/your-feature-name
```

3. **Commit** your changes

```bash
git commit -m "feat: add your feature description"
```

4. **Push** to the branch

```bash
git push origin feature/your-feature-name
```

5. **Open** a Pull Request on GitHub

> 💡 **Tip:** Please follow [Conventional Commits](https://www.conventionalcommits.org/) for your commit messages and make sure your code is clean and well-commented before submitting a PR.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

```
MIT License — Copyright (c) 2026 Raj Jivani
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the software.
```

---

## 👤 Author

<div align="center">

<img src="https://github.com/raj-jivani.png" width="100px" style="border-radius:50%"/>

### Raj Jivani

[![GitHub](https://img.shields.io/badge/GitHub-raj--jivani-181717?style=for-the-badge&logo=github)](https://github.com/raj-jivani)

*Python Developer · NumPy Enthusiast · Open Source Contributor*

</div>

---

## ⭐ Support

If you found this project helpful or interesting, please consider giving it a **⭐ Star** on GitHub — it means a lot and helps others discover the project!

<div align="center">

[![GitHub Stars](https://img.shields.io/github/stars/raj-jivani/analyzer?style=for-the-badge&color=f59e0b&logo=github)](https://github.com/raj-jivani/analyzer/stargazers)

**[⭐ Star this repository](https://github.com/raj-jivani/analyzer)**

</div>

---

## ✅ Pre-publish Asset Checklist

Before publishing your repository, make sure you have created the following assets:

```
assets/
├── [ ] images/banner.png          — 1280×640px hero banner
│         Recommended palette: #0f172a (bg) + #38bdf8 (accent) + #f1f5f9 (text)
│         Recommended fonts:   JetBrains Mono (code) + Inter (title)
│
├── [ ] images/home.png            — Screenshot of the main menu output
├── [ ] images/create-array.png   — Screenshot of 1D/2D/3D array creation
├── [ ] images/math-operation.png — Screenshot of addition/subtraction result
├── [ ] images/statistics.png     — Screenshot of mean/sum/median output
├── [ ] images/search-sort.png    — Screenshot of search + sort output
├── [ ] images/combine.png        — Screenshot of np.vstack combine result
├── [ ] images/3d-array.png       — Screenshot of 3D tensor creation
│
├── [ ] images/logo.png           — 256×256px project logo (square)
│         Suggestion: NumPy array grid icon in blue/white on dark background
│         Free icon packs: Phosphor Icons, Tabler Icons, Heroicons
│
├── [ ] images/demo.gif           — Animated GIF walkthrough of the full menu
│         Tool: Use ttygif, terminalizer, or Peek to record terminal
│
└── [ ] favicon.ico               — Optional, useful if you build a docs site
```

> 🎨 **Banner design tips:** Use [Figma](https://figma.com) or [Canva](https://canva.com) for the banner. Keep it dark-themed (`#0f172a`) with a NumPy grid or array visualization graphic. Add the project title in **JetBrains Mono Bold** and the tagline in **Inter Regular**. Use `#38bdf8` (sky blue) as the accent color to match the NumPy/data science aesthetic.

> 🖼️ **Free icon packs matching this project's theme:**
> - [Phosphor Icons](https://phosphoricons.com/) — clean, minimal, perfect for tech projects
> - [Tabler Icons](https://tabler-icons.io/) — open source, 4000+ SVG icons
> - [Material Symbols](https://fonts.google.com/icons) — Google's icon system

---

<div align="center">

Made with ❤️ by [Raj Jivani](https://github.com/raj-jivani) &nbsp;·&nbsp; MIT License &nbsp;·&nbsp; © 2026

</div>
