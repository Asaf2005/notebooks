# Physics Notebooks

Lecture notebooks from my physics B.Sc. at Tel Aviv University, written in Hebrew with LaTeX.

| Notebook | Authors | PDF | Source |
|---|---|---|---|
| **Analytical Mechanics** (מכניקה אנליטית) | Asaf Sivan | [PDF](pdf/analytical-mechanics.pdf) | [`analytical mechanics/`](analytical%20mechanics) |
| **Classical Physics 2: Classical Electromagnetism** (פיזיקה קלאסית 2 - אלקטרומגנטיות קלאסית) | Asaf Sivan & Ilai Vishnevsky Shalosh | [PDF](pdf/classical-physics-2.pdf) | [`classical physics 2/`](classical%20physics%202) |

The Classical Physics 2 notebook covers electrostatics, electric currents, magnetism, a short section on relativity, and worked solutions. It uses CGS units throughout.

The Analytical Mechanics notebook covers Lagrangian mechanics, constraints, the calculus of variations, conservation laws and Noether's theorem, small oscillations, central forces and scattering, Hamiltonian mechanics (canonical transformations, Poisson brackets, action-angle variables, Hamilton–Jacobi), and rotating frames and rigid bodies.

These are student notes. They may contain mistakes. If you find one, please open an issue.

## Building from source

Both notebooks need **XeLaTeX** (Hebrew support through `polyglossia`) and the Culmus Hebrew fonts (`David CLM`, `Nachlieli CLM`), which ship with TeX Live.

**Analytical Mechanics**

```bash
cd "analytical mechanics"
xelatex mechanics.tex && xelatex mechanics.tex
```

**Classical Physics 2.** The notebook reads `template.tex` and a few images from the repository root, so the root has to be on the TeX search path:

```bash
cd "classical physics 2"
TEXINPUTS=".:..:" xelatex notebook.tex && TEXINPUTS=".:..:" xelatex notebook.tex
# On Windows (PowerShell): $env:TEXINPUTS=".;..;"; xelatex notebook.tex
```

## License

The notebooks are licensed under [CC BY-NC-SA 4.0](LICENSE). You may share and adapt them for non-commercial purposes, as long as you credit the authors and share your changes under the same license.
