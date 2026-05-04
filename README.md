# phd course on literature reviews: sample project

## Goal

Systematic mapping study on "context-oriented programming".

## Details

Search campaign name: `cop`

Query string: `context-oriented programming`

DBs:

- ACM DL https://dl.acm.org/action/doSearch
    - `All: "context-oriented programming"`
        - 2026-04-27: 288 results
    - `[Title: "context-oriented programming"] OR [Abstract: "context-oriented programming"]`:
        - 2026-04-27: 132 results
- IEEEXplore https://ieeexplore.ieee.org/search/searchresult.jsp
    - `("All Metadata":"context-oriented programming")`
        - 2026-04-27: 25 results
- Scopus https://www.scopus.com/search/form.uri?display=advanced
    - `TITLE-ABS-KEY ( "context-oriented programming" )`
        - 2026-04-27: 244 results

Data files

- `data-bib/campaign-cop/<DB>_<date>.bib|csv`

## Preliminary analysis using `EmbedSLR`

By terminal

```
pip install git+https://github.com/s-matysik/EmbedSLR.git
python -m embedslr.wizard
== EmbedSLR Wizard (local) ==

📄  Path to CSV file: ./data-bib/campaign-cop/scopus-20260428.csv
[...]
```

or by Colab widget:

```
!pip install git+https://github.com/s-matysik/EmbedSLR.git
from embedslr.colab_app import run
run()
```


### Example: COP methodologies

Put screening results in proper sub-dir: `screening/cop_methods/`

Input: `../../data-bib/campaign-cop/scopus-20260428.csv`

Research query: `What primary research works focus on the process/methodology of using COP?`

Provider: `sbert` (does not require API)

Model for sbert: `sentence-transformers/all-mpnet-base-v2`

Top-N publications for metrics (ENTER = all): `20` (I would expect few contributions on this) 

## Screening with ASReview

Launch: `asreview lab`

## Pointers

- **Parsifal** for end-to-end support: **<https://parsif.al/>**
- **VOSViewer** for graphical bib analysis: <https://www.vosviewer.com>