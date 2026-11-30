# Search strategy

## Databases and date

| Database | Coverage |
|---|---|
| PubMed | Biomedical literature |
| IEEE Xplore | Engineering literature |
| Scopus | Multidisciplinary literature |

Date of the last search: **9 November 2026**

## Keywords

The following keywords and their combinations were used:

- occupational diseases
- occupational health
- monitoring methods
- (bio)signal processing (analysis)
- signal features
- EMG, ENG, EEG, ECG, EOG (and their full names)
- artificial intelligence
- deep learning
- predictive modeling

## Query string

```
(("occupational disease*") OR ("occupational health"))
AND
(("monitoring method*") OR ("biosignal* analysis") OR ("signal analysis") OR ("signal processing")
 OR ("signal features") OR ("artificial intelligence") OR ("deep learning") OR ("predictive modeling")
 OR ("EEG") OR ("EMG") OR ("ENG") OR ("EOG") OR ("ECG")
 OR ("electroencephalograph*") OR ("electromyograph*") OR ("electronystagmograph*")
 OR ("electrooculograph*") OR ("electrocardiograph*"))
```

## Filters applied in all databases

- Publication date: 2010–2026
- Language: English

## Database-specific settings

### PubMed

- Search field: Title/Abstract
- Full-text papers only
- Species: Humans
- Query string extended by:

```
NOT ("systematic review"[Title/Abstract] OR "review"[Title/Abstract])
```

### IEEE Xplore

- Search field: All Metadata
- Content type: Journals only
- Query string extended by:

```
NOT ("All Metadata": systematic review OR "All Metadata": review)
```

### Scopus

- Search field: TITLE-ABS
- Document type: Articles only
- Publication stage: Final
- Subject areas: Medicine; Engineering; Computer Science; Social Sciences; Health Professions; Neuroscience; Multidisciplinary
- Query string extended by:

```
AND NOT (("systematic review") OR ("review"))
```

## Results

The searches identified 419 records in total. After removal of 75 duplicates, 344 unique records were screened. See the [README](../README.md) for the selection criteria and the record counts of each stage.
