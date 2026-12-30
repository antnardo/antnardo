## Hi, I'm antnardo 👋

I write Python tools for the jobs I would otherwise keep doing by hand:
spreadsheets, PDF layout, LaTeX sources, class material. Most of them grew out
of teaching; twelve became packages published on PyPI, and two on CTAN. Each
package is typed, tested in CI across the Python versions it supports, and
used in my own work before it is released.

### Published packages

| Package | PyPI / CTAN | What it does |
| --- | --- | --- |
| [odsslicer](https://github.com/antnardo/odsslicer) | [![PyPI](https://img.shields.io/pypi/v/odsslicer)](https://pypi.org/project/odsslicer/) | Reads and writes `.ods` files (LibreOffice Calc) with numpy-style indexing, `sheet["A1:B3"]`, and keeps formats, formulas and styles on the way back. |
| [latexdetok](https://github.com/antnardo/latexdetok) | [![PyPI](https://img.shields.io/pypi/v/latexdetok)](https://pypi.org/project/latexdetok/) | A tolerant LaTeX tokeniser: a tree of groups and commands that rewrites the source byte for byte, and a `latexdetok check` command that says what is wrong better than TeX does. |
| [reportlab_layout](https://github.com/antnardo/reportlab_layout) | [![PyPI](https://img.shields.io/pypi/v/reportlab-layout)](https://pypi.org/project/reportlab-layout/) | A cursor-driven layout layer on top of reportlab: the flow of a document, with the canvas always within reach. |
| [enoncepdf](https://github.com/antnardo/enoncepdf) | [![PyPI](https://img.shields.io/pypi/v/enoncepdf)](https://pypi.org/project/enoncepdf/) | Reads exam statements in PDF: finds their headings and questions, and crops them into slices without headers, footers or line numbers. |
| [texformules](https://github.com/antnardo/texformules) | [![PyPI](https://img.shields.io/pypi/v/texformules)](https://pypi.org/project/texformules/) | LaTeX formulas typeset in one batch, cached as PNG and one-page PDF with their baseline. |
| [latex-figures](https://github.com/antnardo/latex_figures) | [![PyPI](https://img.shields.io/pypi/v/latex-figures)](https://pypi.org/project/latex-figures/) | matplotlib figures that match their LaTeX document: size in cm, fonts, preamble, decimal comma, cropping. |
| [liveboxapi](https://github.com/antnardo/liveboxapi) | [![PyPI](https://img.shields.io/pypi/v/liveboxapi)](https://pypi.org/project/liveboxapi/) | A synchronous client for Orange Livebox routers: read the state, change the settings, and ask the box what else it can do. |
| [markextend](https://github.com/antnardo/markextend) | [![PyPI](https://img.shields.io/pypi/v/markextend)](https://pypi.org/project/markextend/) | Extended Markdown for web sites: classes, boxes, formulas for KaTeX, sized images and file tags, rendered to HTML that is safe under a strict CSP. |
| [wrapblock](https://github.com/antnardo/wrapblock) | [![CTAN](https://img.shields.io/ctan/v/wrapblock)](https://ctan.org/pkg/wrapblock) | A LaTeX package: an image beside its own text, which wraps around it and runs below. Lists and equations are wrapped too, the image and the lines beside it stay on one page, with pdfLaTeX and LuaLaTeX, tagged PDF included. |

### Other projects

#### In English

| Project | Description |
| --- | --- |
| [synologygofilehosting](https://github.com/antnardo/synologygofilehosting) | A file-hosting module for Synology Download Station: gofile.io links downloaded directly, without going through a browser. |
| [synologytransferithosting](https://github.com/antnardo/synologytransferithosting) | The same for transfer.it, MEGA's file transfer service: a file arrives under its own name, several files as one zip. Unofficial. |
| [synodl-firefox](https://github.com/antnardo/synodl-firefox) | A Firefox extension that sends a link to Synology Download Station from the context menu. |
| [pm5-csafe](https://github.com/antnardo/pm5-csafe) | Talk to a Concept2 PM5 rowing monitor over USB or Bluetooth: a Python library, an Arduino library for the ESP32, and a guide to the CSAFE protocol with every byte explained. Unofficial. |

#### In French

| Project | Description | Description en français |
| --- | --- | --- |
| [trombinoscope](https://github.com/antnardo/trombinoscope) [![PyPI](https://img.shields.io/pypi/v/trombinoscope)](https://pypi.org/project/trombinoscope/) | A printable photo directory from a folder of raw photos and a list: every face framed the same way, colours evened out across the batch. | Un trombinoscope PDF prêt à imprimer depuis un dossier de photos et une liste : chaque visage cadré de la même façon, couleurs harmonisées sur tout le lot. |
| [icalsync](https://github.com/antnardo/icalsync) | Events with a stable key, kept up to date in macOS Calendar or in an iCalendar file. | Des événements à clé stable, posés dans Calendrier (macOS) ou dans un fichier iCalendar, et tenus à jour au passage suivant. |
| [bpaye](https://github.com/antnardo/bpaye) | A French teacher's payslips, computed, forecast and read back from the PDF. | Les bulletins de paye des enseignants de l'Éducation nationale, recalculés ligne à ligne, anticipés et comparés au bulletin PDF. |

Bug reports and questions are welcome in the issues of each repository.

### En français, enseignement de la physique

| Package | PyPI / CTAN | What it does |
| --- | --- | --- |
| [titrages](https://github.com/antnardo/titrages) | [![PyPI](https://img.shields.io/pypi/v/titrages)](https://pypi.org/project/titrages/) | Calcul de pH et de potentiel de mélanges, affichage de courbes de titrages - package autonome LuaLaTeX disponible |
| [thermodiagrammes](https://github.com/antnardo/thermodiagrammes) | [![PyPI](https://img.shields.io/pypi/v/thermodiagrammes)](https://pypi.org/project/thermodiagrammes/) | Surcouche de CoolProp pour les diagrammes d'états thermodynamiques, API simplifiée pour un tracé rapide de diagrammes et de cycles |
| [fieldlines](https://github.com/antnardo/fieldlines) | [![PyPI](https://img.shields.io/pypi/v/fieldlines)](https://pypi.org/project/fieldlines/) | Affichages simplifié de lignes de champ, sources électrostatiques et magnétostatiques prédéfinies |
| [animphys](https://github.com/antnardo/animphys) | (hors pypi) | Vingt-huit animations à projeter en cours, à régler et à mettre en pause : ondes, optique, mécanique quantique, physique statistique, thermique, électrochimie |
| [python-tipe](https://github.com/antnardo/python-tipe) | (hors pypi) | Python en physique, par l'exemple et pour les TIPE : des codes courts, expliqués et vérifiés, avec leur bibliographie, et des fiches sur les méthodes numériques |
| [grandeursphy](https://github.com/antnardo/grandeursphy) | (hors pypi) | Grandeurs physiques avec unités (pint), incertitudes, constantes CODATA 2022 et sortie siunitx pour pythontex |
| [pychimie](https://github.com/antnardo/pychimie) | (hors pypi) | Thermochimie des équilibres (avancement, rupture, déplacements), éléments, formules et tableau périodique en TikZ |
| [programmes-cpge](https://github.com/antnardo/programmes-cpge) | [![CTAN](https://img.shields.io/ctan/v/programmes-cpge)](https://ctan.org/pkg/programmes-cpge) | Les programmes officiels de physique-chimie des CPGE (MPSI, PCSI, MP, PC, PSI), à citer, parcourir et composer en LaTeX |
| [tpllg](https://github.com/antnardo/tpllg) | (hors pypi) | Acquisition de données en travaux pratiques, analyse de signaux |
| [sysam-sp5](https://github.com/antnardo/sysam-sp5) | (hors pypi) | Pilotes, notice et kit de programmation de la centrale Sysam SP5, et un script qui vérifie qu'un poste peut la piloter depuis Python |
