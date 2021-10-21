### Sunoikisis Digital Classics: Fall 2021

## Session 3: Text Analysis with Voyant Tools

Thursday Oct 21, 17:15–18:45 CEST

Convenors: Aurélien Berra (Paris-Nanterre), Gabriel Bodard (U of London), Christopher Ohge (U of London)

Youtube link: https://youtu.be/bKvhmgk1uVo

Slides: 

- Intro to Text Analysis slides can be accessed [here](https://docs.google.com/presentation/d/1FbFOpTF6TOqyXu5XqhEkO-Q5DZ3SAJLgU_5wJ6dUmzE/edit?usp=sharing).

### Session outline

This session will focus on a range of approaches in digital text analysis, which often involves computational or statistical analysis, "distant reading" and visualisation of patterns in text, whether involving linguistics or pure vocabulary frequency. As a user-friendly illustration of many of these approaches we will introduce the [Voyant Tools](https://voyant-tools.org/) suite, which includes a wide range of visualisation tools in a web-based interface. Examples of text analysis on both English and ancient texts will be shown, and an exercise offered for students to practice some of the methods discussed.

### Seminar readings

* Hawkins, Laura F., “Computational Models for Analyzing Data Collected from Reconstructed Cuneiform Syllabaries”, *Digital Humanities Quarterly* 12.1, 2018. Available: http://digitalhumanities.org:8081/dhq/vol/12/1/000368/000368.html.
* Justin A. Stover & Mike Kestermont. 2016. “The Authorship of the _Historia Augusta_: Two new computational studies.” _BICS_ 59.2, pp. 140-157. Available: https://doi.org/10.1111/j.2041-5370.2016.12043.x

### Further reading

* J.F. Burrows. 2004. “Textual Analysis.” _Companion to Digital Humanities_ (Blackwell, 2004). Available: http://www.digitalhumanities.org//companion/view?docId=blackwell/9781405103213/9781405103213.xml&chunk.id=ss1-4-4&toc.depth=1&toc.id=ss1-4-4&brand=9781405103213_brand
* Ohge, Christopher and Olsen-Smith, Steven. 2018. “Computation and Digital Text Analysis at Melville's Marginalia Online.’ _Leviathan: A Journal of Melville Studies_ 20.2. Available: http://muse.jhu.edu/issue/38709
* Rockwell, Geoffrey and Sinclair, Stéfan, “The Swallow Flies Swiftly Through: An Analysis of Humanist”, in *Hermeneutica. Computer-Assisted Interpretation in the Humanities*, Cambridge, Massachusetts, MIT Press, 2016, http://hermeneuti.ca/swallow-flies.
* Rockwell, Geoffrey and Sinclair, Stéfan, *Hermeneutica. Computer-Assisted Interpretation in the Humanities*, Cambridge, Massachusetts, MIT Press, 2016. Companion website: http://hermeneuti.ca.
* Rockwell, Geoffrey, “What is Text Analysis, Really?”, *Literary and Linguistic Computing* 18.2, 2003, 209-219. Available: http://www.geoffreyrockwell.com/publications/WhatIsTAnalysis.pdf.

### Other resources

* [Voyant Tools: Getting started](https://voyant-tools.org/docs/#!/guide/start)
* [Diorisis Ancient Greek Corpus](https://figshare.com/articles/dataset/The_Diorisis_Ancient_Greek_Corpus/6187256)
* Projects and data from examples:
  1. Aelian's NA: [by chapters](https://voyant-tools.org/?corpus=2e11e28c0dd623763a2c4a2e922d78cc&stopList=stop.grc.ancient-greek.txt&panels=cirrus,reader,trends,summary,contexts); [lemmatized](https://voyant-tools.org/?corpus=2e11e28c0dd623763a2c4a2e922d78cc&stopList=stop.grc.ancient-greek.txt&panels=cirrus,reader,trends,summary,contexts) ([ZIP of 16 books of NA (Perseus)](https://github.com/SunoikisisDC/SunoikisisDC-2021-2022/raw/main/data/Aelian-16-books.zip); [lemmata (from Diorisis)](https://github.com/SunoikisisDC/SunoikisisDC-2021-2022/raw/main/data/Aelian_DA_lemmatized.txt))
  2. Sallust: [non-lemmatised VT corpus](https://voyant-tools.org/?corpus=261082ded649ade86ce6df01014a2755&stopList=stop.la.latin.txt) (from [Ahlberg 1919 edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/phi0631.phi001.perseus-lat1.txt)); [lemmatised VT corpus](https://voyant-tools.org/?corpus=42d2c0b81eeb91cc5de5cfbefb2a20d5&stopList=stop.la.latin.txt) (from a [lemmatised version of Ahlberg's edition](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/phi0631.phi001.perseus-lat1_lemmatised.txt))
  3. Homer, *Odyssey*, by books: [non-lemmatised VT corpus](https://voyant-tools.org/?corpus=904569745aebbb143852068022df32ca&stopList=stop.grc.ancient-greek.txt) with default Ancient Greek keywords, and [non-lemmatised VT corpus with customised stoplist](https://voyant-tools.org/?corpus=904569745aebbb143852068022df32ca&stopList=keywords-6c2106d091f4927fa8d2b226f5fa38b2) including common elided words (from [ZIP archive of Murray 1919 edition in Perseus](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus_books_01-24.zip)) with separate files for the books; [lemmatised VT corpus](https://voyant-tools.org/?corpus=d8409737a147060e64f7e327d7614ec8&stopList=stop.grc.ancient-greek.txt) (from [ZIP archive of lemmatised files](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/sunoikisisdc-data-visualisation_files/odyssey_perseus_lemmatised_books_01-24.zip)) for the same edition; same text with only [scatter plot view](https://voyant-tools.org/?corpus=d8409737a147060e64f7e327d7614ec8&stopList=keywords-6c2106d091f4927fa8d2b226f5fa38b2&limit=74&view=ScatterPlot)
  4. [Visualization in Melville's Marginalia](http://melvillesmarginalia.org/pages/policies#visualization)

### Exercise

* Select a text to analyse and import it into [Voyant Tools](https://voyant-tools.org/)
* Explore several tools, and test the effect of applying a stopword list to understand the interest of this typical pre-processing step (Voyant provides customisable lists for many languages): What do you observe? Which types of analysis or visualisation were most useful to get insights into your corpus, and why?
* Do the same analysis again on a lemmatised text (if you have used one of the texts suggested below, we also provide lemmatised versions): What is the impact of such linguistic pre-processing on your interpretation?