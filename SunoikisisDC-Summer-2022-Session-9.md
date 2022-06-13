## Sunoikisis Digital Classics, Summer 2022
## Session 9: Natural Language Processing (NLP) for Historical Maps

Thursday June 23, 2022, starting at 17:15 CEST (for 90 minutes)

**Convenors**: Katie McDonough (The Alan Turing Institute) and Ludovic Moncla (INSA Lyon)

**Youtube link**: https://youtu.be/7NK2KyP2BYs

**Slides**:

### Outline

This session introduces Geoparsing for French historical texts using Natural Language Processing methods. Geoparsing is a field of Geographic Information Retrieval, it refers to the combination of the geotagging and geocoding tasks. Basically, we’ll learn how easily find named entities in texts and plot place names on a map. 
We begin with an overview of the basic NLP pipeline for geotagging: including tokenization, Part-of-Speech tagging (POS) and Named Entity Recognition and Classification (NERC). Then, we also introduce the geocoding task for place names (i.e. toponyms).
We demonstrate how to use a custom version of the [Perdido](https://github.com/ludovicmoncla/perdido) geoparser python library developed in the framework of the [GEODE](https://geode-project.github.io) project.  
We’ll use the _Encyclopédie_ (Diderot et d’Alembert) as a case study to show how to manipulate geoparsed data and querying the corpus.
We will also compare the NER annotations obtained with others well-known python libraries (ie. [Spacy](https://spacy.io) and [Stanza](https://stanfordnlp.github.io/stanza/)).
Finally, the discussion will highlight the limits of existing solutions regarding NER and geocoding French historical texts.



### Seminar readings

* McDonough, K., Moncla, L., & van de Camp, M. (2019). Named entity recognition goes to old regime France: geographic text analysis for early modern French corpora. _International Journal of Geographical Information Science_, 33, 2498–2522.

* Moncla, L., McDonough, K., Vigier, D., Joliveau, T., & Brenon, A. (2019). Toponym disambiguation in historical documents using network analysis of qualitative relationships. _Proceedings of the 3rd ACM SIGSPATIAL International Workshop on Geospatial Humanities_, 1–4. Chicago, IL, USA.


### Further reading

### Other resources

* [Perdido Geoparser Python library](https://github.com/ludovicmoncla/perdido) by [Ludovic Moncla](https://ludovicmoncla.github.io)

### Exercise