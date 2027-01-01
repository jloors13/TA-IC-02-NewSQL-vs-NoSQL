# TA-IC-02 · Investigación individual: NewSQL frente a NoSQL

Comparación de CockroachDB y Apache Cassandra aplicada al Sistema de Registro de Eventos Interculturales (SREI).

## Compilación

Instale una distribución LaTeX (MiKTeX o TeX Live) con pdfLaTeX, Biber, babel con español, booktabs, tabularx, csquotes, biblatex, biblatex-ieee, hyperref y xurl. Desde la raíz del repositorio, ejecute en este orden:

```sh
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
biber informe
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

El archivo principal es `informe.tex`, que incluye `analisis.tex` y utiliza la bibliografía de `referencias.bib`. La compilación genera `informe.pdf`.
