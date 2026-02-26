# Finitude and the Weight of Choice: On Human Uniqueness in the Age of Artificial Agency

A philosophy paper arguing that human uniqueness in the AI era is grounded not in any property (consciousness, emotion, intelligence) that AI might simulate, but in an **existential condition**: finitude. Because humans are mortal and aware of their mortality, their choices carry irreversible weight — something no AI system, however capable, can replicate.

## Abstract

This paper proposes a shift from property-based to existential-condition-based accounts of human uniqueness. Drawing on Heidegger's Being-toward-death and Sartre's radical freedom, we develop the concept of the *weight of choice*: human choices carry distinctive existential gravity because they are made within a finite life, are irreversible, and entail genuine responsibility. AI systems can be copied, restored, and restarted; their "choices" lack these existential stakes. The framework is more robust than property-based alternatives because finitude cannot be gradually simulated — it is binary.

## Project Structure

```
finitude_paper/
├── Finitude_and_the_Weight_of_Choice.pdf   # Compiled paper (ready to read)
├── main.tex                                 # LaTeX source (Springer Nature format)
├── main_universal.tex                       # LaTeX source (universal, no template needed)
├── references.bib                           # BibTeX references (24 entries)
├── sn-jnl.cls                               # Springer Nature document class
├── sn-basic.bst                             # Springer bibliography style
├── sn-apacite.bst                           # Alternative APA bibliography style
├── sn-article-template/                     # Original Springer template (reference)
└── README.md                                # This file
```

## How to Compile

### Option 1: Overleaf (Recommended)
1. Go to [overleaf.com](https://www.overleaf.com) (free account)
2. New Project → Upload Project → upload `main.tex`, `references.bib`, `sn-jnl.cls`, `sn-basic.bst`
3. Set `main.tex` as the main document
4. Click "Recompile"
5. Replace `[Author Name]`, `[Author Surname]`, `[Department]`, etc. with your info

### Option 2: Local LaTeX
```bash
cd finitude_paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Target Journals

| Journal | Publisher | Fit | Submission |
|---------|-----------|-----|------------|
| **Philosophy & Technology** | Springer | Primary | [editorialmanager.com/phte](https://www.editorialmanager.com/phte) |
| **Minds and Machines** | Springer | Secondary | [editorialmanager.com/mind](https://www.editorialmanager.com/mind) |

## Before Submitting

1. Replace all placeholder fields (`[Author Name]`, `[Department]`, etc.)
2. Add your ORCID if available
3. Proofread carefully
4. Disclose AI assistance per Springer policy (required in Methods or equivalent section)
5. Double-blind review: ensure no identifying information in the manuscript body

## Key Concepts

- **Weight of Choice**: The existential gravity of decisions made under conditions of finitude, irreversibility, and consequence
- **Existential Conditions**: Structural features of a being's mode of existence (finitude, irreversibility, vulnerability, singularity) — distinguished from *properties* that can be simulated
- **The Cheat Code Analogy**: AI's relationship to existence is like playing a game with infinite lives — everything is possible, but nothing matters

## Citation

```bibtex
@article{finitude2026,
  title   = {Finitude and the Weight of Choice: On Human Uniqueness in the Age of Artificial Agency},
  author  = {[Author]},
  journal = {[Journal]},
  year    = {2026}
}
```

## License

This manuscript is intended for academic publication. All rights reserved by the author(s).
