# Kinura

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21984637.svg)](https://doi.org/10.5281/zenodo.21984637)

In this data release we present kinship terms of twenty Uralic languages and information concerning the origin of these words.

The kinship terms were collected with a genealogical grid of 115 kinship categories, which was used to collect the global database of kinship terminology, Kinbank (Passmore et al. 2023, kinbank.net). Similarly to Kinbank, we collected terms of reference instead of terms of address. Additional kinship categories were included if these existed in the language in question. In addition, the gender of the speaker was taken into account in the data collection; in Uralic languages the speaker's gender makes a difference only in certain terms in Saami languages due to which the majority of the data is the same for male and female speakers.

A word was listed as a kin term if it was lexicalised. For example, in Finnish sisko ‘sister’ and veli ‘brother’ have different lexemes for these two kin categories, but there is not a separate lexeme for e.g. elder sister or younger sister even though there is a way to denote them. Thus, in the case of Finnish, our data includes lexemes for the terms ‘sister’ and ‘brother’ but not for the others. We primarily included kinship terms that are used in the current language in question. However, in cases in which the dictionaries used as a source were from the 20th century, it is possible that also words that are not used anymore in the language are included in the data. We did not systematically collect dialectal forms, but occasionally their existence is indicated in the Comments column.

The data collection concerning the origins of the kinship terms was inspired by the World Loanword Database (WOLD; Haspelmath & Tadmor 2009). Similarly to WOLD, we collected information concerning, for example, the certainty of borrowing, source word, source language, age of the borrowing, analyzability and calques. In addition to these, we also included information concerning deeper donor languages if this information existed. For the complete list of collected features, see Contents of the database below.

Information included in this database has been used in the following publications: Metsäranta 2023, Metsäranta et al. 2023, Milanova et al. 2024 and Metsäranta et al. 2025.

The data were collected as part of the project KINURA: Evolution of kinship in Uralic speaking populations (University of Helsinki) funded by the Kone Foundation.

## Languages
The languages included in the database cover all major branches of the Uralic language family. These languages are (glottocodes given in the parenthesis): South Saami (sout2674), North Saami (nort2671), Skolt Saami (skol1241), Hungarian (hung1274), Finnish (finn1318), Livonian (livv1244), Estonian (esto1258), Veps (veps1250), Moksha (moks1248), Erzya (erzy1239), Hill Mari (west2392), Meadow Mari (gras1239), Komi-Zyrian (komi1268), Udmurt (udmu1245), Sosva Mansi (nort2677), Kazym Khanty (nort2672), Tundra Nenets (nene1249), Forest Enets (fore1265), Taz Selkup (tazz1244) and Nganasan (ngan1291). These languages with the exception of Taz Selkup were included also in Honkola et al. (2022).

Contents of the database (name of the column in italics)

_Kin category_: Broad kin category.

_Description_: More precise description of the kin category.

_Parameter_: Abbreviated description of the kin category. Basic abbreviations from which the parameters are formed by combining are: m = male speaker, f = female speaker, e = elder, y = younger, G = sibling, B = brother, Z = sister, C = child, F = father, M = mother, D = daughter, S = son, P = parent, A = ancestor,  W = wife, H = husband, E = spouse. 

_Word_: Kin term in the language in question.

_Word in non-Latin script_: Non-Latin script of the kin term. These are included for languages and words that have conventional and widely used non-Latin orthographies.

_Source word_: The original word in the donor language (for words that get a borrowing score 1-4, see below).

_Certainty of borrowing (0-4)_: Similarly to Haspelmath & Tadmor (2009: 13) we define a loanword as “a lexeme that has been transferred from one lect into another and is used as a word (rather than as an affix, for example) in the recipient language”. For words which filled this definition the following categorisation was used: 4 = clearly borrowed, 3 = probably borrowed, 2 = perhaps borrowed, 1 = very little evidence for borrowing, 0 = no evidence for borrowing. For more information of how this classification was applied to Uralic languages, see Metsäranta et al. (2023: 151–154). In addition, words marked as calques (see below) are classified as 3. These class 3 calques were not included in the calculations of Metsäranta et al. 2023.

_Calque (1)_: Kin terms which are loan translations or calques, i.e. have been coined by semantic borrowing, are marked with 1. More information is provided in unclear cases. A term is marked as a calque when there is strong historical evidence that it originated through loan translation and when the source language can be identified with reasonable certainty.

_Words with borrowed elements_: Words which do not fill the definition of a loanword (see above) but have borrowed elements. If the word has borrowed elements but it is not a calque, it is classified as 0 in the Certainty of borrowing (0-4) column.

_Borrowing source lang._: Language from which the kin term was borrowed. Can be listed also for calques and words with borrowed elements.

_Borrowed when?/Age for non-borrowed_: Rough time estimate of when the borrowing took place. Can be listed also for calques and words with borrowed elements. For non-borrowed words, information concerning the period when the word was coined is given (for example “Udmurt-specific” (exclusive Udmurt innovation), “inherited PP” (Permic innovation, i.e. also attested in other Permic languages), PU (Proto-Uralic), etc).

_Lexical references_: References concerning the lexical item in question. For the list of references see the file References.pdf.

_Etymological references_: References concerning the etymology of the word. For the list of references see the file References.pdf.

_Semantic scope_: The meaning of the kin term when it differs notably from the basic meaning listed in the Description column.

_Effect on the lexicon_: The effect of the loanword on the lexicon of the recipient language (in cases it can be known). We followed the categorization by Haspelmath & Tadmor (2009: 49): “insertion (the word is inserted into the vocabulary as a completely new item), replacement (the word may replace an earlier word with the same meaning that falls out of use, or changes its meaning), or coexistence (the word may coexist with a native word with the same meaning)”.

_Analyzability_: 1 = unanalyzable, 2 = semi-analyzable, 3 = analyzable derived, 4 = analyzable compound, 5 = analyzable phrasal. For more details concerning how the class of analyzability was defined, see the file Defining the class of analyzability.pdf.

_Gloss_: In general, a morphological gloss is provided when the term consists of components not in the nominative case. The application is inconsistent, however.

_Alternative_: Alternative kin term used in the language in question.

_Comments_: Comments concerning the kin term in question.

_Deeper donor language_: Deeper donor of the loanword in question.

_Ref. for deeper donor language_: Reference for the information concerning the deeper donor language. For the list of references see the file References.pdf

# Technical Notes

To add a new language:
----------------------
1.	Add metadata describing the language to ./etc/languages.csv
2.  Create a new csv file with the headings: `parameter, word, ipa, description, alternative, source_raw, source_bibtex, comment`
3.	Save the csv file created in 2. into ./raw
4.	Add a bibtex formatted reference into ./raw/sources.bib
5.	Regenerate the CLDF dataset 

*Notes for creating a new datafile*

*Reference Identifier*

Before adding the csv file into ./raw/ please pay attention to the format in which the reference info is given in the source_bibtex column. The identifier used in the data file connects the raw data tothe correct reference in ./raw/sources.bib file (step 4). The identifier in source_bibtex column should not contain spaces or special characters and not be the same as any other identifier already in Kinbank. Commonly, we use the format surname_year, but this is not mandatory. Many reference managers will create a suitable identifier automatically. Please put page numbers (if applicable) in the comments column. 

*Reference format for ./raw/sources.bib*

The format of the reference should be in BibTex format. A simple way to receive a reference in BibTeX format is to extract it from a reference manager. Each manager will have their own peculiarities, but in general, right clicking a reference and choosing "Export" should provide a BibTex option. Paste the BibTex reference into ./raw/sources.bib file. 

After the first curly brackets and before the first comma there is the identification term. This is the term that needs to match with the term in the source_bibtex column created in 2. 

To Generate a CLDF dataset:
---------------------------

The shell utility [make](https://www.gnu.org/software/make/) and the programming language [python (v3.6+)](https://www.python.org/) are required. 
If you don't have access to these tools, contact an administrator of the repository about regenerating the CLDF formatted data. 

**CLDF compiling is necessary for the data to be pushed through the pipeline and to apprea in the main dataset and website.**

1. Install the python requirements:

The libraries needed for the python merge script are [cldfbench](https://pypi.org/project/cldfbench/0.2.0/) and [pylexibank](https://pypi.org/project/pylexibank/). These will be
installed into a virtual environment using this command:

```shell
make install
```

2. Generate CLDF:

```shell
make cldf
```

# References

Haspelmath, M. & Tadmor, U. 2009. The Loanword Typology Project and the World Loanword Database. In Martin Haspelmath and Uri Tadmor (eds.), Loanwords in the World’s Languages, 1–34. Berlin: De Gruyter Mouton.

Honkola, T., Metsäranta, N., Milanova, V., Passmore, S. & Jordan, F. M. 2022. Kinura: A database of kinship terminology from the Uralic Language family [Data set]. Zenodo. https://doi.org/10.5281/zenodo.6673055 https://github.com/kinbank/kinura

Metsäranta, N. 2023. ’Sister’, ’daughter’ and ’brother’ — Etymological discussion of a few borrowed Uralic kinship terms. Linguistica Uralica 59: 161–180. https://doi.org/10.3176/lu.2023.3.01 

Metsäranta, N., Milanova, V. & Honkola, T. 2023. Borrowability of kinship terms in Uralic languages. Finnisch-Ugrische Forschungen 68: 141–216. https://doi.org/10.33339/fuf.120920.

Metsäranta, N., Milanova, V. & Honkola, T. 2025.  An areal-etymological approach to semantic reconstruction of Proto-Uralic kin terms. Finnisch-Ugrische Forschungen 70: 113–174. https://doi.org/10.33339/fuf.146092. 

Milanova, V., Metsäranta, N. & Honkola, T. 2024. Kinship terminologies of the Circum-Baltic area: convergences and structural properties. Journal of Language Contact 17: 315–358. https://doi.org/10.1163/19552629-bja10079.

Passmore, S., Barth, W., Greenhill, S.J., Quinn, K., Sheard, C., Argyriou, P., Birchall, J., Bowern, C., Calladine, J., Deb, A., Diederen, A., Metsäranta, N.P., Araujo, L.H., Schembri, R., Hickey-Hall, J., Honkola, T., Mitchell, A., Poole, L., Rácz, P.M., Roberts, S.G., Ross, R.M., Thomas-Colquhoun, E., Evans, N., Jordan, F. M. 2023. Kinbank: A global database of kinship terminology. PLoS ONE 18: e0283218. https://doi.org/10.1371/journal.pone.0283218.
