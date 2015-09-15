A Lisp program to attempt natural language processing of the Voynich manuscript

Wikipedia article on the Voynich manuscript: https://en.wikipedia.org/wiki/Voynich_manuscript

Has the Voynich manuscript eluded translation by scholars and code-breakers simply because it spent most of its life in the hands of Western Europeans who were largely ignorant of Asian languages?

An existing but unverified theory by Zbigniew Banasik proposes that the manuscript is written in a rare (possibly unique) phonetic rendering of an early dialect of the Manchu language (Jurchen) with some loan-words also possibly rendered phonetically. The details of Banasik's theory can be read here: http://www.ic.unicamp.br/~stolfi/voynich/04-05-20-manchu-theo/

To test this theory, we used an existing digital transcription method and Truetype font (Glenn Claston's "Voynich 101" system) and a Lisp program (this project, "voynich", a.k.a. the "transgonkulator") to create a phonetic transliteration based on Banasik's hand-written glyph-to-phoneme matrix. Glenn Claston's transcription and Truetype font can be downloaded here: http://deepsky.com/~merovech/voynich/voyn_101.zip

Our assumption is that the spelling is irregular, not unlike Shakespearean-era English where the same word could be spelled in a number of ways, arbitrarily. Even Standard Manchu has numerous spelling and pronunciation variants within the same dialect.

Banasik's notes have some omissions and ambiguities. Some of glyphs he identified don't actually occur in the manuscript, and some of his glyph-to-sound associations may have been guesses. So far, the output reads like a half-solved cryptoquote in a an obscure moribund language. Still, we were half expecting noise and instead found a possible signal in the output.

The results thus far are inconclusive, but we were surprised that a simple matrix algorithm could have produced so many phonetic matches for a known natural language. We spent a good deal of time comparing the exhaustive glyph forms included in Glenn Claston's Voynich 101 Truetype font with Banasik's notes, and and made a few educated guesses to create the "transgonkulator" matrix, based on our recent studies of the Manchu language and available reference material.

There appear to be many common verbs, nouns, particles, and small phrases that correspond to Manchu words in the phonetic transcript. Compare our efforts to those of Dr. Stephen Bax who has only found about 10 "words" he proposes are translatable: https://stephenbax.net/

Recent outputs of this program will be hosted here: http://deepsky.com/~merovech/voynich/voynich.html

