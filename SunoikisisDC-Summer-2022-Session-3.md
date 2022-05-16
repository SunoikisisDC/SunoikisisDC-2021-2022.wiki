## Sunoikisis Digital Classics, Summer 2022
## Session 3: Encoding Pre-modern Writing Systems

THIS SESSION IS CANCELLED

Thursday May 12, 2022, starting at 17:15 CEST (for 90 minutes)

**Convenors**: Paolo Monella (Università di Roma La Sapienza)

**Youtube link**:

**Slides**: [ODP](https://github.com/SunoikisisDC/SunoikisisDC-2021-2022/blob/main/Summer/Session3_Monella.odp), [PDF](https://github.com/SunoikisisDC/SunoikisisDC-2021-2022/blob/main/Summer/Session3_Monella.pdf)

### Outline

In principle each textual document features a specific writing system. This applies very clearly to handwritten documents such as modern handwritten notes, diaries and drafts, and even more so to pre-modern ones such as inscriptions, papyri and medieval manuscripts. Peculiar features of those systems include the very composition of the graphematic and alphabetic systems (u/v, i/j), allographs (s/ſ, u/v, i/j, c/σ/ς), systematic abbreviations, punctuation and other conventional marks.

TEI suggests a Unicode-based pragmatic approach to the representation of ancient ("non-standard") graphemes, and recommends to use "g" (glyph) elements only for "non-standard" graphemes not present in Unicode. As a consequence, each project produces transcriptional data following its own editorial conventions and, therefore, based on its own data model. 

This issue does not only apply to writing systems that we might consider "non-standard" from a western-centric point of view.
Let us assume that manuscript A, written with a Latin script, has two distinct graphemes 'u' and 'v', while manuscript B has only one 'u' grapheme. If we identified both the 'u' of the first manuscript and the 'u' of the second manuscript with the same Unicode codepoint (`U+0075`), our encoding would imply that they are the same grapheme, while they are not. Each of them, instead, is defined contrastively by the net of relations in the context of its own writing system, as Saussure taught us, and the net of contrastive relations of manuscript A is different from that of manuscript B, because the latter does not have a 'u/v' distinction.

This is even more evident with other graphic signs such as punctuation, whose expression (shape) and content (value) varied enormously through the centuries, and across scribal conventions. We may represent the colon-shaped sign ':' in a medieval manuscript and the colon-shaped sign ':' in a contemporary book with the same Unicode code point (`U+003A`) only because they have comparable appearances, but their function (therefore their nature, their 'meaning') is different and uncomparable.

Tito Orlandi ("Informatica testuale", 2010) suggests to create a "table of signs" for each document we create a digital transcription of, in order to declare and define formally each graphic sign in that document that the encoder decides to distinguish, identify and encode in his or her digital edition.

In this session:

1. We will first identify the theoretical issue as sketched above.
2. We will examine current solutions
3. We will explore ways to implement practically Orlandi's concept of "table of signs" in one's digital edition. We will look at the good practices in projects such as 
    - [Canterbury Tales](https://www.canterburytalesproject.org/)
    - [Menota](https://www.menota.org/EN_forside.xhtml)
    - [Zibaldone Laurenziano](http://rmcisadu.let.uniroma1.it/boccaccio/)
    - [Wittgenstein's Nachlass](http://wab.uib.no/wab_nachlass.page/)
    - [Ursus Beneventanus](http://www.paolomonella.it/ursus)
    - [Romualdus Salernitanus](http://www.paolomonella.it/romualdus/)



### Seminar readings

#### Human-readable tables of signs

- [Canterbury Tales](https://www.canterburytalesproject.org/)
    - Original guidelines, [par. 2. The practice of this transcription](https://wiki.usask.ca/display/CTP2/Original+Transcription+Guidelines#OriginalTranscriptionGuidelines-2.Thepracticeofthistranscription) ([PDF](https://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.531.655)
    - [Quick start transcription guide](https://wiki.usask.ca/display/CTP2/Quick+start+transcription+guide)
- [Boccaccio's Zibaldone Laurenziano](http://rmcisadu.let.uniroma1.it/boccaccio/), ed. by R. Mordenti
    - [Table of signs](http://rmcisadu.let.uniroma1.it/boccaccio/tabellegenda.htm)

#### Machine-readable tables of signs

- [Menota - Medieval Nordic Text Archive](https://www.menota.org/EN_forside.xhtml)
    - The Menota handbook: Guidelines for the electronic encoding of Medieval Nordic primary sources - Version 3.0, [par. 5.2 Characters](https://www.menota.org/HB3_ch5.xml#sec5.2)
    - [Menota entity list](https://www.menota.org/menota-entities.txt)
- [Wittgenstein's Nachlass](http://wab.uib.no/wab_nachlass.page/)
    - [Table of signs](http://wab.uib.no/cost-a32/skjema/wab_entities.txt)
- [Ursus Beneventanus](http://www.paolomonella.it/ursus)
    - [Table of signs](https://github.com/paolomonella/ursus/blob/master/GToS.csv) in [GitHub](https://github.com/paolomonella/ursus)
    - Grapheme → alphabeme(s) substitutions:
        - Lines 566-582 of script [jsparser.js](https://github.com/paolomonella/ursus/blob/master/jsparser.js)
- [Romualdus Salernitanus](http://www.paolomonella.it/romualdus/)
    - [Tables of signs and of common abbreviations](https://github.com/paolomonella/romualdus/tree/master/csv) in [GitHub](https://github.com/paolomonella/romualdus)
    - Grapeheme → aphabeme(s) substitutions:
        - Lines 207-227 of script [layers.py](https://github.com/paolomonella/romualdus/blob/master/python/layers.py), based on the [a-combi.csv](https://raw.githubusercontent.com/paolomonella/ursus/master/AToS.csv) table of common abbreviations, transforms common abbreviations into alphabemes
        - Lines 229-233 of script [layers.py](https://github.com/paolomonella/romualdus/blob/master/python/layers.py), based on the [a-tos.csv](https://github.com/paolomonella/romualdus/blob/master/csv/a-tos.csv) table of signs, transforms individual graphemes into alphabemes
     

### Further reading

- [Canterbury Tales](https://www.canterburytalesproject.org/)
    - Bitner, K. & Dase, K. (2021). "A Macron Signifying Nothing: Revisiting The Canterbury Tales Project Transcription Guidelines", [doi:10.16995/dm.8068](https://doi.org/10.16995/dm.8068)
- [Menota - Medieval Nordic Text Archive](https://www.menota.org/EN_forside.xhtml)
    - Haugen, Odd Einar (2004). *Parallel Views: Multi-level Encoding of Medieval Nordic Primary Sources*, [doi:10.1093/llc/19.1.73](https://doi.org/10.1093/llc/19.1.73)
- [Boccaccio's Zibaldone Laurenziano](http://rmcisadu.let.uniroma1.it/boccaccio/), ed. by R. Mordenti
    - Mordenti, Raul (2012). *Filologia digitale (a partire dal lavoro per l'edizione informatica dello Zibaldone Laurenziano di Boccaccio)*, [doi:10.5399/uo/hsda.2.1.2991](https://doi.org/10.5399/uo/hsda.2.1.2991)
- [Wittgenstein's Nachlass](http://wab.uib.no/wab_nachlass.page/)
    - Huitfeldt, Claus and Sperberg-McQueen, C. M. (2008). *What is transcription?*, [doi:10.1093/llc/fqn013](https://doi.org/10.1093/llc/fqn013)
- [Ursus Beneventanus](http://www.paolomonella.it/ursus)
    - Monella, Paolo (2018). *Livelli di rappresentazione del testo nell'edizione del De nomine di Orso Beneventano*, [doi:10.6092/issn.2532-8816/7286](https://doi.org/10.6092/issn.2532-8816/7286)
    - Orlandi, Tito (2010). *Informatica testuale. Teoria e prassi*, Laterza: Roma.
- [Romualdus Salernitanus](http://www.paolomonella.it/romualdus/)
    - Monella, Paolo (2018). *A sustainable work flow for a multi-layer edition of the Chronicon by Romualdus Salernitanus*, [doi:10.6092/unibo/amsacta/5997](https://doi.org/10.6092/unibo/amsacta/5997)


### Exercise

During the session, we will only look at the source code of those projects. 

As an additional exercise (to be done after the session), attendants can download and edit the tables of graphemes and abbreviations (CSV files) of MS A of the edition of Romualdus Salernitanus to adapt it to the writing system of the primary source (manuscript or print) that they are interested in. Files are in the Romualdus Project [GitHub repository](https://github.com/paolomonella/romualdus). Direct download links:

- [a-tos.csv](https://raw.githubusercontent.com/paolomonella/romualdus/master/csv/a-tos.csv): the table of signs of the Graphematic Layer of the atranscription of MS A
- [a-combi.csv](https://raw.githubusercontent.com/paolomonella/ursus/master/AToS.csv): the table of common abbreviation combinations for MS A
