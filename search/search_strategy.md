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
- Specific query string used:

```
((("occupational disease*"[Title/Abstract] OR "occupational health"[Title/Abstract]) AND ("monitoring method*"[Title/Abstract] OR "biosignal* analysis"[Title/Abstract] OR "signal analysis"[Title/Abstract] OR "signal processing"[Title/Abstract] OR "signal features"[Title/Abstract] OR "artificial intelligence"[Title/Abstract] OR "deep learning"[Title/Abstract] OR "predictive modeling"[Title/Abstract] OR "EMG"[Title/Abstract] OR "EEG"[Title/Abstract] OR "EOG"[Title/Abstract] OR "ECG"[Title/Abstract] OR "ENG"[Title/Abstract] OR "electroencephalograph*"[Title/Abstract] OR "electrooculograph*"[Title/Abstract] OR "electromyograph*"[Title/Abstract] OR "electronystagmograph*"[Title/Abstract] OR "electrocardiograph*"[Title/Abstract])) NOT ("systematic review"[Title/Abstract] OR "review"[Title/Abstract])) Filters: Full text, English, Humans, from 2010 - 2026
```

### IEEE Xplore

- Search field: All Metadata
- Content type: Journals only
- Query string extended by:

```
NOT ("All Metadata": systematic review OR "All Metadata": review)
```
- Specific query string used:

```
((((("All Metadata": "occupational disease*" OR "All Metadata": "occupational health") AND ("All Metadata": "monitoring method*" OR "All Metadata": "biosignal* analysis" OR "All Metadata": "signal analysis" OR "All Metadata": "signal processing" OR "All Metadata": "signal features" OR "All Metadata": "artificial intelligence" OR "All Metadata": "deep learning" OR "All Metadata": "predictive modeling" OR "All Metadata": eeg OR "All Metadata": ecg OR "All Metadata": emg OR "All Metadata": eng OR "All Metadata": eog OR "All Metadata": electroencephalograph* OR "All Metadata": electrooculograph* OR "All Metadata": electromyograph* OR "All Metadata": electronystagmograph* OR "All Metadata": electrocardiograph*) NOT ("All Metadata": systematic review OR "All Metadata": review)))))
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
- Specific query string used:

```
TITLE-ABS ( ( ( "occupational disease*" ) OR ( "occupational health" ) ) AND ( ( "monitoring method*" ) OR ( "biosignal* analysis" ) OR ( "signal analysis" ) OR ( "signal processing" ) OR ( "signal features" ) OR ( "artificial intelligence" ) OR ( "deep learning" ) OR ( "predictive modeling" ) OR ( "EMG" ) OR ( "EEG" ) OR ( "ECG" ) OR ( "ENG" ) OR ( "EOG" ) OR ( "electroencephalograph*" ) OR ( "electromyograph*" ) OR ( "electronystagmograph*" ) OR ( "electrooculograph*" ) OR ( "electrocardiograph*" ) ) AND NOT ( ( "systematic review" ) OR ( "review" ) ) ) AND ( LIMIT-TO ( SUBJAREA , "MEDI" ) OR LIMIT-TO ( SUBJAREA , "ENGI" ) OR LIMIT-TO ( SUBJAREA , "COMP" ) OR LIMIT-TO ( SUBJAREA , "HEAL" ) OR LIMIT-TO ( SUBJAREA , "NEUR" ) OR LIMIT-TO ( SUBJAREA , "MULT" ) OR LIMIT-TO ( SUBJAREA , "SOCI" ) ) AND ( LIMIT-TO ( DOCTYPE , "ar" ) ) AND ( LIMIT-TO ( LANGUAGE , "English" ) ) AND ( LIMIT-TO ( PUBSTAGE , "final" ) ) AND PUBYEAR > 2009 AND PUBYEAR < 2027 
```

## Results

The searches identified 427 records in total. After removal of 77 duplicates, 350 unique records were screened. See the [README](../README.md) for the selection criteria and the record counts of each stage.
