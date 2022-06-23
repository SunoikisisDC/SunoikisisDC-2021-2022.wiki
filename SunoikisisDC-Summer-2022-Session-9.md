## Sunoikisis Digital Classics, Summer 2022
## Session 9: Natural Language Processing (NLP) for Historical Texts

Thursday June 23, 2022, starting at 17:15 CEST (for 90 minutes)

**Convenors**: Katie McDonough (The Alan Turing Institute) and Ludovic Moncla (INSA Lyon)

**Youtube link**: https://youtu.be/7NK2KyP2BYs

**Slides**: https://github.com/SunoikisisDC/SunoikisisDC-2021-2022/blob/main/Summer/Session9_McDonough.pdf

**Link to notebook**: [https://github.com/ludovicmoncla/SunoikisisDC-Summer2022-Session9](https://github.com/ludovicmoncla/SunoikisisDC-Summer2022-Session9)

### Outline

Place names are a basic type of information in texts that help researchers understand the spatial coverage of one document or a corpus. This can be a useful part of exploratory data analysis, or a means to answering a research question about, for example, bias in the representation of place. When working with many texts at once, having an automatic method for tagging and locating place names among other textual elements is useful.

This session introduces Geoparsing for historical (18th c.) texts in French using Natural Language Processing methods. Geoparsing is a method within Geographic Information Retrieval that combines two tasks: 1) identifying place names in text (geotagging) and 2) plotting them on a map (geocoding). 
We begin with an overview of the basic NLP pipeline for geotagging: including tokenization, Part-of-Speech tagging (POS), and Named Entity Recognition and Classification (NERC). Then, we introduce the geocoding task for place names (i.e. toponyms).

We demonstrate how to use a custom version of the [Perdido](https://github.com/ludovicmoncla/perdido) geoparser python library developed in the framework of the [GEODE](https://geode-project.github.io) project.  
We will use texts from Diderot and d’Alembert’s Encyclopédie as a case study for querying a corpus and wrangling geoparsed data.
We will also compare Perdido’s NER annotations (e.g. its output) to the results of other well-known python NER libraries ([spaCy](https://spacy.io) and [Stanza](https://stanfordnlp.github.io/stanza/index.html)).

Finally, the discussion will highlight research opportunities and remaining limitations of  these methods for NER and geocoding historical texts in French (and other non-English, historical languages) that will be relevant for classicists, e.g. the role of historical gazetteers, issues with place name variation, or multilingual texts combining, for example, Greek, Latin, and Romance languages.

### Seminar readings

* McDonough, K., Moncla, L., & van de Camp, M. (2019). Named entity recognition goes to old regime France: geographic text analysis for early modern French corpora. _International Journal of Geographical Information Science_, 33, 2498–2522. [Available](https://www.researchgate.net/publication/333403190_Named_entity_recognition_goes_to_old_regime_France_geographic_text_analysis_for_early_modern_French_corpora)

* Moncla, L., McDonough, K., Vigier, D., Joliveau, T., & Brenon, A. (2019). Toponym disambiguation in historical documents using network analysis of qualitative relationships. _Proceedings of the 3rd ACM SIGSPATIAL International Workshop on Geospatial Humanities_, 1–4. Chicago, IL, USA. [Available](https://www.researchgate.net/publication/336979141_Toponym_disambiguation_in_historical_documents_using_network_analysis_of_qualitative_relationships).


### Further reading

#### Geoparsing Methods and Evaluation 

* Ardanuy, Mariona Coll, Katherine McDonough, Amrey Krause, Daniel C S Wilson, Kasra Hosseini, and Daniel van Strien. “Resolving Places, Past and Present: Toponym Resolution in Historical British  Newspapers Using Multiple Resources.” _In Proceedings of the 13th Workshop on Geographic Information Retrieval_, 1–6. GIR ’19. Lyon, France: Association for Computing Machinery, 2019. [Available](https://doi.org/10.1145/3371140.3371143).

* Gritta, Milan, Mohammad Taher Pilehvar, and Nigel Collier. “A Pragmatic Guide to Geoparsing Evaluation.” _ArXiv:1810.12368_ [Cs], October 29, 2018. [Available](http://arxiv.org/abs/1810.12368). 

#### Geoparsing Historical Documents

* Filgueira, Rosa, Claire Grover, Melissa Terras, and Beatrice Alex. “Geoparsing the Historical Gazetteers of Scotland: Accurately Computing Location in Mass Digitised Texts.” _In Proceedings of the 8th Workshop on Challenges in the Management of Large Corpora_, 24–30. Marseille, France: European Language Ressources Association, 2020. [Available](https://aclanthology.org/2020.cmlc-1.4). 

#### Working with OCR’d texts

* Ryan Cordell, “Why You (A Humanist) Should Care About Optical Character Recognition.” (2019) [Available](https://ryancordell.org/research/why-ocr/).

* “Report: A Research Agenda for Historical and Multilingual Optical Character Recognition – Historical and Multilingual OCR.” (2019)  [Available](https://ocr.northeastern.edu/report/).


#### Gazetteers

* Mostern, Ruth, Humphrey Southall, and Merrick Lex Berman. Placing Names: Enriching and Integrating Gazetteers. _Indiana University Press_, 2016.


### Other resources

* [Perdido](https://github.com/ludovicmoncla/perdido) French Geoparser Python library
* [spaCy](https://spacy.io) NER Python library
* [Stanza](https://stanfordnlp.github.io/stanza/index.html) NER Python library
* [World Historical Gazetteer](https://whgazetteer.org)


### Exercise


### Discussion Part 1

1. Input/output: what do you need for geoparsing, and what do you get at the end?
2. How is geoparsing related to other NLP tasks?
3. Why is geoparsing an unsolved task in GIScience?
4. What methods allow us to evaluate the results of automatic geoparsing?
5. What kinds of humanities research questions can we answer using the results of geoparsing?


### Notebook

For today’s session, we’ll be working through a Jupyter notebook to demonstrate NLP and GIS methods for exploring geographical information in historical texts. 

You are welcome to run the notebook locally or in Colab, or to simply follow along as we share the notebook over zoom. For an introduction to using Jupyter notebooks, don’t miss this [Programming Historian lesson](https://programminghistorian.org/en/lessons/jupyter-notebooks).

Link to notebook: [https://github.com/ludovicmoncla/SunoikisisDC-Summer2022-Session9](https://github.com/ludovicmoncla/SunoikisisDC-Summer2022-Session9)


### Discussion Part 2

1. How did testing Perdido on Encyclopédie text allow you to think about the texts in new ways?
2. In what ways would geoparsing post-Classical texts shed light on Classical history/historiography?
3. How would you describe some of the limitations of using geoparsing tools on historical texts? 