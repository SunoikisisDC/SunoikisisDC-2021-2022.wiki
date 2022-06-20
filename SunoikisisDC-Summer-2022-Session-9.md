## Sunoikisis Digital Classics, Summer 2022
## Session 9: Natural Language Processing (NLP) for Historical Maps

Thursday June 23, 2022, starting at 17:15 CEST (for 90 minutes)

**Convenors**: Katie McDonough (The Alan Turing Institute) and Ludovic Moncla (INSA Lyon)

**Youtube link**: https://youtu.be/7NK2KyP2BYs

**Slides**:

### Outline

Place names are a basic type of information in texts that help researchers understand the spatial coverage of one document or a corpus. This can be a useful part of exploratory data analysis, or a means to answering a research question about, for example, bias in the representation of place. When working with many texts at once, having an automatic method for tagging and locating place names among other textual elements is useful.

This session introduces Geoparsing for historical (18th c.) texts in French using Natural Language Processing methods. Geoparsing is a method within Geographic Information Retrieval that combines two tasks: 1) identifying place names in text (geotagging) and 2) plotting them on a map (geocoding). 
We begin with an overview of the basic NLP pipeline for geotagging: including tokenization, Part-of-Speech tagging (POS), and Named Entity Recognition and Classification (NERC). Then, we introduce the geocoding task for place names (i.e. toponyms).

We demonstrate how to use a custom version of the [Perdido](https://github.com/ludovicmoncla/perdido) geoparser python library developed in the framework of the [GEODE](https://geode-project.github.io) project.  
We will use texts from Diderot and d’Alembert’s Encyclopédie as a case study for querying a corpus and wrangling geoparsed data.
We will also compare Period’s NER annotations (e.g. its output) to the results of other well-known python NER libraries ([spaCy](https://spacy.io) and [Stanza](https://stanfordnlp.github.io/stanza/index.html)).

Finally, the discussion will highlight research opportunities and remaining limitations of  these methods for NER and geocoding historical texts in French (and other non-English, historical languages) that will be relevant for classicists, e.g. the role of historical gazetteers, issues with place name variation, or multilingual texts combining, for example, Greek, Latin, and Romance languages.

### Seminar readings

* McDonough, K., Moncla, L., & van de Camp, M. (2019). Named entity recognition goes to old regime France: geographic text analysis for early modern French corpora. _International Journal of Geographical Information Science_, 33, 2498–2522. [Available].(https://www.researchgate.net/publication/333403190_Named_entity_recognition_goes_to_old_regime_France_geographic_text_analysis_for_early_modern_French_corpora)

* Moncla, L., McDonough, K., Vigier, D., Joliveau, T., & Brenon, A. (2019). Toponym disambiguation in historical documents using network analysis of qualitative relationships. _Proceedings of the 3rd ACM SIGSPATIAL International Workshop on Geospatial Humanities_, 1–4. Chicago, IL, USA. [Available](https://www.researchgate.net/publication/336979141_Toponym_disambiguation_in_historical_documents_using_network_analysis_of_qualitative_relationships).


### Further reading

### Other resources

* [Perdido Geoparser Python library](https://github.com/ludovicmoncla/perdido) by [Ludovic Moncla](https://ludovicmoncla.github.io)

### Exercise