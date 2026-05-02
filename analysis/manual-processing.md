---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.18.1
  kernelspec:
    display_name: slr
    language: python
    name: python3
---

# Example analysis of `cop` campaign literature



## General configuration


General imports

```python
# Import other libraries 
import os
import sys
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

```python
# Load the CSV files
base_data_dir = '../data-bib/'
campaign = 'campaign-cop'
# merge paths
data_dir = os.path.join(base_data_dir, campaign)
# read all files in dir
files = os.listdir(data_dir)
print(f"Files in {data_dir}: {files}")
```

## Manual processing


### Load with `pybtex`

Let's load the bibtex entries by the different sources using pybtex.

Recall that:

- `BibliographyData` is a map from bib ID to an `Entry` object which exposes property `fields` and `persons`

```python
from pybtex.database import parse_file
def load_bibtex_entries(file_path):
    try:
        bib_data = parse_file(file_path)
        entries = bib_data.entries
        print(f"Loaded {len(entries)} entries from {file_path}")
        return entries
    except Exception as e:
        print(f"Error loading {file_path}: {e}")
        return {}
    

bibtex_files = [f for f in files if f.endswith('.bib')]
sources = ["scopus", "acm", "ieee"]

def get_source(filename):
    for source in sources:
        if source in filename.lower():
            return source
    return "unknown"

print(bibtex_files)
bib_entries = {  }

for bib_file in bibtex_files:
    file_path = os.path.join(data_dir, bib_file)
    bib_entries[get_source(bib_file)] = load_bibtex_entries(file_path)

scopus_entries: "BibliographyData" = bib_entries.get("scopus", {})
ieee_entries = bib_entries.get("ieee", {})
acm_entries = bib_entries.get("acm", {})
```

NOTE: I had to clean the Scopus bibtex a little bit by **removing duplicate IDs** and syntactic errors (e.g. IDs with spaces..)

```python
ieee_keys = list(ieee_entries.keys())
print(ieee_keys[-5:]) # last 5 keys
```

```python
some_entry: "Entry" = ieee_entries["8106877"]
some_entry
```

### Map to pandas dataframe

```python
def bib_to_dataframe(bibentries):
    rows = []
    for key, entry in bibentries.items():
        fields = dict(entry.fields)

        rows.append({
            "key": key,
            "type": entry.type,
            "title": fields.get("title", ""),
            "year": fields.get("year", ""),
            "doi": fields.get("doi", ""),
            "url": fields.get("url", ""),
            "journal": fields.get("journal", ""),
            "booktitle": fields.get("booktitle", ""),
            "publisher": fields.get("publisher", ""),
        })

    df = pd.DataFrame(rows)

    df = df.set_index("key", drop=False)

    # some normalization
    df["title"] = (
        df["title"]
        .fillna("")
        .str.replace(r"[{}]", "", regex=True)
        #.str.lower()
        .str.strip()
    )

    return df
```

```python
scopus_df = bib_to_dataframe(scopus_entries)
ieee_df = bib_to_dataframe(ieee_entries)
acm_df = bib_to_dataframe(acm_entries)
ieee_df.head()
```

### Look for duplicates using RecordLinkage

```python
# look for duplicates using RecordLinkage
# check similar titles in ieee_entries and acm_entries
import recordlinkage
from recordlinkage import Compare
indexer = recordlinkage.Index()
indexer.block('title')
candidate_links = indexer.index(scopus_df, ieee_df)
print(f"Number of candidate links: {len(candidate_links)}")
compare = Compare()
compare.string('title', 'title', method='jarowinkler', threshold=0.85, label='title_sim')
# comparison vectors
features = compare.compute(candidate_links, scopus_df, ieee_df)
matches = features[features['title_sim'] == 1.0]
print(f"Number of matches: {len(matches)}")
matches.head()
```

```python
for index, row in matches.iterrows():
    scopus_title = scopus_df.loc[index[0], 'title']
    ieee_title = ieee_df.loc[index[1], 'title']
    print(f"Scopus: {scopus_title}")
    print(f"IEEE  : {ieee_title}")
    print("-" * 80)
```


