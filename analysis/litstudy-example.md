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
import seaborn as sbs

# Options for plots
plt.rcParams['figure.figsize'] = (10, 6)
sbs.set('paper')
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

## Screening using `EmbedSLR`

[EmbedSLR](https://github.com/s-matysik/EmbedSLR/) is a concise Python framework that performs **deterministic, embedding-based ranking of publications and a bibliometric audit** (keywords, authors, citations) to speed up the **screening phase** in systematic literature reviews. 



## Litstudy


### Imports

```python
# Import litstudy
path = os.path.abspath(os.path.join('..'))
if path not in sys.path:
    sys.path.append(path)

import litstudy

import pybliometrics
pybliometrics.scopus.utils.init()
```

## Collecting the dataset

```python
# read and collect all bibtex files using litstudy 
docsets = { }
for file in files:
    if file.endswith('.bib'):
        print(f"Reading {file}...")
        df = litstudy.load_bibtex(os.path.join(data_dir, file))
        docsets[file] = df
```

```python
# get unique docs in each docsets
uniques = [] 
for key, docset in docsets.items():
    print(f"Docset {key} has {len(docset)} documents")
    unique_in_docset = docset.unique() # get unique documents in this docset
    others = [k for k, d in docsets.items() if k != key]
    for other in others:
        unique_in_docset = unique_in_docset.difference(docsets[other])
    print(f"Unique documents in docset {key} (excluding {others}) : {len(unique_in_docset)}")
    uniques.append(unique_in_docset)

# merge uniques
merged_uniques = uniques[0]
for unique in uniques[1:]:
    merged_uniques = merged_uniques.concat(unique)
print(f"A number of {len(merged_uniques)} documents appear in just one source")

intersection = None
for key, docset in docsets.items():
    if intersection is None:
        intersection = docset
    else:
        intersection = intersection.intersect(docset)
print(f"A number of {len(intersection)} documents appear in all sources")

# merge all
docset_all = litstudy.DocumentSet([])
for key, docset in docsets.items():
    docset_all = docset_all.concat(docset) # nb: concat (unlike union()) does not remove duplicates
merged_docset = docset_all.unique()
print(f"Merged docset has {len(merged_docset)} documents out of the aggregated {len(docset_all)} documents")

beyond_uniques = merged_docset.difference(merged_uniques)
print(f"A number of {len(beyond_uniques)} documents appear in more than one source")

```

Get list of all papers

```python
for d in merged_docset.itertuples():
    doc = d[0] # Document object
    data = d[1]
    print("- ", doc.title, doc.authors) #type(doc), data)
```

## Refine with scopus

```python
try:
    docs_scopus, docs_notfound = litstudy.refine_scopus(merged_docset)
    if len(docs_scopus) > 0:
        print(f"Found {len(docs_scopus)} documents in Scopus")
        merged_docset = docs_scopus
    else:
        print("No documents found in Scopus, keeping original merged docset")
except Exception as e:
    # N.B.: you need to be connected with your university network
    print(f"Error occurred while refining Scopus documents: {e}")

```

## Some analysis


Next, we plot the number of documents per year.

```python

litstudy.plot_year_histogram(merged_docset)
```

In this example, we discover that one document was published in 1997. This document should not be in our set since GPUs were not used for general purpose computing before 2006. We can remove this document by filtering on year of publication.

```python
docs_before_2005 = merged_docset.filter_docs(lambda d: d.publication_year < 2005)
# show all documents before 2005
for d in docs_before_2005.itertuples():
    doc = d[0] # Document object
    data = d[1]
    print(f"- {doc.title} (year: {doc.publication_year}, authors: {doc.authors})") #type(doc), data
```

## General statistics


litstudy supports plot many general statistics of the document set as histograms. We show some simple examples below. 

```python
docs = merged_docset
litstudy.plot_year_histogram(docs, vertical=True);
```

```python
litstudy.plot_affiliation_histogram(docs);
```

```python
litstudy.plot_author_histogram(docs);
```

```python
litstudy.plot_language_histogram(docs, vertical=True)
```

```python
litstudy.plot_number_authors_histogram(docs)
```

```python
# This names are long, which is why a short abbreviation is provided.
mapping = {
    "IEEE International parallel and distributed processing symposium IPDPS": "IEEE IPDPS",
    "IEEE International parallel and distributed processing symposium workshops IPDPSW": "IEEE IPDPS Workshops",
}

litstudy.plot_source_histogram(docs, mapper=mapping, limit=15);
```

```python
litstudy.plot_country_histogram(docs, limit=15)
```

```python
litstudy.plot_continent_histogram(docs)
```

## Network analysis


The network below shows an example of a co-citation network. 
This is a type of network where nodes represent documents and edges represent pairs of documents that have been cited together simulatenously by other papers. The strength of the edges indicates how often two documents have been cited together.
Two papers with a high co-citation strength (i.e., stronger edge) are usually highly related. 

```python
litstudy.plot_cocitation_network(docs, max_edges=500)
```

## Topic modeling


litstudy supports automatic topic discovery based on the words used in documents abstracts. We show an example below. First, we need to build a corpus from the document set. Note that `build_corpus` supports many arguments to tweak the preprocessing stage of building the corpus. In this example, we pass `ngram_threshold=0.85`. This argument adds commonly used n-grams (i.e., frequent consecutive words) to the corpus. For instance, `artificial` and `intelligence` is a bigram, so a token `artificial_intelligence` is added to the corpus.

```python
corpus = litstudy.build_corpus(docs, ngram_threshold=0.8)
```

We can compute a word distribution using `litstudy.compute_word_distribution` which shows how often each word occurs across all documents. In this example, we focus only on n-grams by selecting tokens that contain a `_`. We see that words such as `artificial intelligence` and `trade offs` indeed have been recognized as common bigrams.

```python
litstudy.compute_word_distribution(corpus).filter(like='_', axis=0).sort_index()
```

Let's visualize the word distribution from this corpus.

```python
plt.figure(figsize=(20, 3))
litstudy.plot_word_distribution(corpus, limit=50, title="Top words", vertical=True, label_rotation=45);
```

This word distribution looks normal. Next, we train an NMF topic model. Topic modeling is a technique from natural language processing for discovering abstract "topics" in a set of document. We need to manually select the number of desired topics. Here we choose 15 topics. It is recommended to experiment with more or less topics to obtain topics that are more fine-grained or more coarse-grained

```python
num_topics = 15
topic_model = litstudy.train_nmf_model(corpus, num_topics, max_iter=250)
```

To understand the result of NMF, we can print the top 3 words for each topic.

```python
for i in range(num_topics):
    print(f'Topic {i+1}:', topic_model.best_tokens_for_topic(i))
```

An alternative way to visualize the output of NMF is to plot each discovered topic as a word cloud. The size of each word in a cloud indicate the importance of that word for that topic.

```python
plt.figure(figsize=(15, 5))
litstudy.plot_topic_clouds(topic_model, ncols=5);
```

These 15 topics look promising. For example, there is one topic on graphs, one on OpenACC (the open accelerators programming standard), one on OpenCL (the open compute language), one on FPGAs (field-programmable gate array), etc. 

We can visualize the results as a "landscape" plot. This is a visual appealing way to place documents on 2D plane. The documents are placed such that similar documents are located closed to each other. However, this is a non-linear embedding so the distances between the documents are not linear.

```python
plt.figure(figsize=(20, 20))
litstudy.plot_embedding(corpus, topic_model);
```

## Advanced topic modeling


We can combine the results of topic modeling with the plotting of statistics. Here we show we a simple example.

One of the topics appears to be on "self". First, we find the topic id for the topic that most strongly belongs to "deep_learning". 

```python
topic_id = topic_model.best_topic_for_token('self')
```

Let's print the top 10 papers that most stongly belong to this topic to check the results. We see that these are indeed documents on the topic of deep learning.

```python
for doc_id in topic_model.best_documents_for_topic(topic_id, limit=10):
    print(docs[int(doc_id)].title)
```

Next, we annotate the document set with a "dl_topic" tag for document that strongly belong to this topic (i.e., weight above a certain threshold).

After this, we define two groups: documents that have the tag "dl_topic" and documents that do not have this tag. Now we can, for instance, print the publications over the years to see if interest in deep learning has increased or decreased over the years.

```python
threshold = 0.2
self_topic = topic_model.doc2topic[:, topic_id] > threshold

docs = docs.add_property('self_topic', self_topic)


groups = {
    'self related': 'self_topic',
    'other': 'not self_topic', 
}

litstudy.plot_year_histogram(docs, groups=groups, stacked=True);
```

The histogram shows that interest in deep learning has clearly risen over the years. We can even calculate the exact amount by calculating the percentage of documents on deep learning each year. The example below shows that this percentage has increased from just 3.4% in 2011 to 13.6% in 2021.

```python
table = litstudy.compute_year_histogram(docs, groups=groups)
table.div(table.sum(axis=1), axis=0) * 100
```

Alternatively, we can plot the two groups for the publications source. We can see that some journals/conferences have a strong focus on deep learning (e.g. "Neural Computing and Applications"), while others have no or few publications on deep learning (e.g. "Journal of Real Time Image Processing").

```python
plt.figure(figsize=(10, 10))
litstudy.plot_source_histogram(docs, groups=groups, limit=25, stacked=True);
```

We can even calculate the most popular publication venues for deep learning in our dataset using some simple Panda functions. It appears that "Neural Computing and Applications" is the most popular publication venue.

```python
# Compute histogram by publication venue
table = litstudy.compute_source_histogram(docs, groups=groups)

# Add column 'total'
table['total'] = table['self related'] + table['other']

# Remove rare venues that have less than 5 publications
table = table[table['total'] >= 5]

# Add column 'ratio'
table['ratio'] = table['self related'] / table['total'] * 100

# Sort by ratio in descending order
table.sort_values(by='ratio', ascending=False)
```

```python

```
