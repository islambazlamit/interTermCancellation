# InterTermCancellation

[![Build](https://github.com/islambazlamit/interTermCancellation/actions/workflows/release.yml/badge.svg)](https://github.com/islambazlamit/interTermCancellation/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/islambazlamit/interTermCancellation?label=download)](https://github.com/islambazlamit/interTermCancellation/releases/latest)
[![C++ Standard](https://img.shields.io/badge/C%2B%2B-20-blue.svg)](https://en.cppreference.com/w/cpp/20)
[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/DOI-10.1016%2Fj.nexres.2025.100705-orange)](https://doi.org/10.1016/j.nexres.2025.100705)

This code finds the **inter-term cancellations** between the terms of nonlinear PDEs numerically. These cancellations are used to find the **Hirota bilinear systems** associated with those equations.

The code was used to find the inter-term cancellations for different versions of the nonlinear Schrödinger equation, as part of our systematic search method for finding Hirota bilinear systems of nonlinear evolution equations. It has two versions: this one in C++, and a second in the Mathematica language. The C++ version is much faster and is organized to cover more terms (up to 12).

> **Paper:** Albazlamit, I., Al Sakkaf, L., & Al Khawaja, U. (2025). *A Search Method for Hirota Bilinear Systems of Nonlinear Evolution Equations.* Next Research, 100705.
> 🔗 [DOI: 10.1016/j.nexres.2025.100705](https://doi.org/10.1016/j.nexres.2025.100705)

For details on the method, please refer to the paper.

---

## ⬇️ Download and run

Ready to run programs for **macOS** (Apple Silicon and Intel), **Windows** and **Linux** are on the [Releases page](https://github.com/islambazlamit/interTermCancellation/releases/latest). No compiler needed.

1. Download the zip for your system and unzip it.
2. Open a terminal in that folder and run it:
   * macOS or Linux: `./InterTermCancellation`
   * Windows: `InterTermCancellation.exe`
3. Answer the prompts:

| Prompt | What to enter |
|---|---|
| Number of terms | 4 to 12 |
| Accuracy | `ac`: a combination counts as cancelling when its sum is below 10<sup>−ac</sup> |
| Values of each term | One number per term, separated by spaces |
| Multiplier l | Each coefficient is searched from −l to l |

On macOS, the first run may be blocked because the program is not signed by Apple. Allow it with:

```bash
xattr -d com.apple.quarantine InterTermCancellation
```

### Example

```text
 Enter number of terms that you have:
4
 Enter the accuracy that you have:
6
Enter the values of each term :
1 2 3 4
Enter a value for the multiplier l
2
-2i1  +  -2i2  +  2i3  +  0i4 == 0,
-2i1  +  1i2  +  0i3  +  0i4 == 0,
...
```

Each cancelling combination is also saved, one per line, to **`equations.dat`** in the folder you ran it from:

```text
-2,-2,2,0
-2,1,0,0
```

The data in the output file represents the set of equations. Solving these equations, for example in Mathematica, gives the general inter-term cancellations.

---

## 🛠️ Build from source

Any C++20 compiler works; Xcode, Clang, GCC or MSVC.

```bash
clang++ -std=c++20 -O2 main.cpp -o InterTermCancellation
```

Every push is built on macOS, Linux and Windows by GitHub Actions. Pushing a tag such as `v1.1.0` publishes new downloads on the Releases page.

---

## 👤 Author & Contact

**Islam M. Albazlamit**
*   **Email:** [islam.albazlamit@outlook.com](mailto:islam.albazlamit@outlook.com)
*   **LinkedIn:** [linkedin.com/in/islambzl](https://www.linkedin.com/in/islambzl/)

---

## 📄 License

GNU General Public License v3.0; see the [LICENSE](LICENSE) file.
