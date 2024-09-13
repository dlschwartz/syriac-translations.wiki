# What are "Transliteration", "Romanization" and "Vocalization"?

Transliteration, in the sense used here, refers to the rendering of characters written in one script in another script. For example, the Syriac word ```ܟܬܒܐ``` can be transliterated into English as ```ktbʾ```. While transliteration can occur between any two scripts, transliteration into the Roman (or Latin) script can also be called "romanization". Finally it should be noted that romanization schemes themselves can vary based on the target language. For example a Anglicized transliteration of the Syriac letter ```ܫ``` might be ```sh``` while a Francophone romanization scheme might render the character as ```ch```.

Vocalization, in the sense used here, refers to marking of vowels in languages such as Syriac or Arabic in which vowels were traditionally left unwritten. In the transliteration systems described below, the process of rendering text in Syriac script into Roman script may also be accompanied by the marking of vowels not indicated in the original text. For example, the Syriac word ```ܟܬܒܐ``` can be transliterated _and vocalized_ into English as ```ktaba```.

# Use of Transliteration in the Syriac Translation Corpus
The Syriac Translation Corpus marks up English translations of Syriac texts. However, this requires us to deal with material in multiple ancient and medieval languages: Syriac, Greek, Arabic, etc. This requires a set of Unicode characters not easily available via a normal QWERTY keyboard.   

[Syriaca.org has a preferred Anglicized transliteration system](https://github.com/srophe/syriaca-data/wiki/Transliteration-and-Vocalization-Standards). The Translation Corpus, however, will seek to accurately represent the English editions of the translations marked up. This site is designed to allow you to cut and past the special characters you will use in transcribing and marking up the translated texts. I have given the transliteration for the full Syriac and Arabic alphabets below even though in most cases the letters are simply those you would find on your normal English keyboard.

## The Syriac consonants are transliterated with the following Unicode characters:

```ʾ, b, g, d, h, w, z, ḥ, ṭ, y, k, l, m, n, s, ʿ, p, ṣ, q, r, š, and t.``` 

```ʾ, B, G, D, H, W, Z, Ḥ, Ṭ, Y, K, L, M, N, S, ʿ, P, Ṣ, Q, R, Š, and T.```

Please note that the characters:  ```ʾ``` and ```ʿ``` are not inverted commas or apostrophes but are the unicode “[modifier letter right half ring](http://unicode.org/cldr/utility/character.jsp?a=02BE)” and “[modifier letter left half ring](http://unicode.org/cldr/utility/character.jsp?a=02BF)” characters. Thus modifier letter left half ring ```ʿ``` is used to transliterate ```ʿayn``` and modifier letter right half ring ```ʾ``` is used to transliterate ```ālap```.


## The Syriac vowels are transliterated with the following Unicode characters:   

East Syriac  ```a, ā, e, ē (i.e. rbāṣā karyā), i, o, and u```  

West Syriac  ```a, o, e, i, and u```  


## The Arabic consonants are transliterated with the following Unicode characters:

```ʾ, b, t, th, j, ḥ, kh, d, dh, r, z, s, š, ṣ, ḍ, ṭ, ẓ, ʿ, gh, f, q, k, l, m, n, h, w, and y.```

```ʾ, B, T, TH, J, Ḥ, KH, D, DH, R, Z, S, Š, Ṣ, Ḍ, Ṭ, Ẓ, ʿ, GH, F, Q, K, L, M, N, H, W, and Y.```

## The Arabic vowels are transliterated with the following Unicode characters: 
```a, ā, i, ī, u, and ū```.

## Other Special Characters.
While not specific to the transliteration from non-Latin alphabets, the following Unicode characters will be useful.

`-` = hyphen (used to join two words to make a compound, i.e. "second-century"

`–` = m-dash (used for a dash that takes the place of a comma, colon, or parenthesis; in theory it is the width of a capital M)



### _Sources_
1. This page is derived from Syriaca.org, "[Transliteration and Vocalization Standards](https://github.com/srophe/syriaca-data/wiki/Transliteration-and-Vocalization-Standards)".
2. Tom Elliott, David Michelson, Gabriel Bodard, Eli Weaverdyck, Valeria Vitale, and Sarah Bond, “Name Romanization Guide,” _Pleiades: A Gazetteer of Past Places_, November 23, 2016, https://pleiades.stoa.org/help/name-romanization-guide.
2. Sebastian P. Brock, Aaron M. Butts, George A. Kiraz, and Lucas Van Rompay, eds. _The Gorgias Encyclopedic Dictionary of the Syriac Heritage_ (Piscataway, NJ: Gorgias Press, 2011).