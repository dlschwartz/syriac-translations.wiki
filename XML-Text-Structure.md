## Sections: Text Structure
The Syriac Sourcebook is a TEI XML encoding project. The `<text>` element must have a child `<body>` element. The `<body>` element must have a child `<div>` element. Following that `<div>` element is an optional `<noteGrp>` element. If the text being marked up contains footnotes or endnotes of any kind, these appear as `<note>` elements inside a `<noteGrp>` element. 

## Prose Sections: `<div>`
The Syriac Sourcebook uses the `<div>` element to structure prose text.

### `@type`
#### Typical `@type` values
The acceptable values on the `@type` attribute are: conclusion, introduction, preface, section, trailer, and work.

The `<div>` child of `<body>` must receive the type "work": `<div type="work" xml:id="work">`. This `<div>` contains the entire body of the work regardless of any sections or sub-sections that appear as descendants. 

In most cases, the `<div>` descendants of `<div type="work">` are `<div type="section">`. This is often the case even when a section of text contains introductory material or concluding material. 

Likewise, the descendants of these sections are usually sections as well.

#### Exceptions to the typical `@type` values
The remaining `@type` attribute values on `<div>` are used for special circumstances. In particular, they are used when a text has introductory or concluding content that are outside the regular numbering system of the text. In this situation, we would use the `@type` values "introduction" and "conclusion".

Moreover, translations of ancient texts often come to us from manuscripts where copyists or translators have included introductory material not written by the original author. Nevertheless, this material is often included in editions and/or translations of the text. The `@type` values "preface" and "trailer" are used for this purpose.
```
<div type="trailer" xml:id="trailer-6">
  <ab xml:id="trailer-6.1" n="3"> The history of <persName ref="http://syriaca.org/person/1980">Paul</persName> the 
    blessed and holy anchorite is ended. </ab>
</div>
```

### `@xml:id`
Every `<div>` must have an `@xml:id` attribute. Not only does this identify the sections of the text and provide a way to point to those sections, but this identifier will also be rendered in HTML as a anchor that users can use to navigate the text and use URLs to point to specific portions of the text online.

All `@xml:id` attribute values begin with the same string that appears in the element's `@type` attribute: `<div type="work" xml:id="work...`, `<div type="section" xml:id="section...` and so on. 

#### `@xml:id` and Text Structure
The `@xml:id` values must be unique in a document. The Sourcebook also uses these values to reflect and communicate the structure of the encoded text. A simple text structure might look like this:
```
<div type="work" xml:id="work">
  <div type="section" xml:id="section-1">
    <div type="section" xml:id="section-1.1"> </div>
    <div type="section" xml:id="section-1.2"> </div>
    <div type="section" xml:id="section-1.3"> </div>
  </div>
  <div type="section" xml:id="section-2">
    <div type="section" xml:id="section-2.1"> </div>
    <div type="section" xml:id="section-2.2"> </div>
    <div type="section" xml:id="section-2.3"> </div>
  </div>
</div>
```

The addition of a preface and trailer might look like this:
```
<div type="work" xml:id="work">
  <div type="preface" xml:id="preface-1"> </div>
  <div type="section" xml:id="section-1"> </div>
  <div type="section" xml:id="section-2"> </div>
  <div type="section" xml:id="section-3"> </div>
  <div type="trailer" xml:id="trailer-1"> </div>
</div>
```

##### Canonical Text Structure
Especially in the case of a text that has a canonical structure widely known and used by reader of the text, it is valuable for this structure to be reflected in the `@xml:id`. In the example above, a text with prefatory material and a trailer that are not a part of the canonical numbering system, can include that text while keeping the section numbers reserved for reflecting the canonical numbering system of the text. 

##### Collections of Texts
The `@xml:id` is also able to reflect that a text is part of a larger collection of texts. In this case, the `@xml:id` on the `<div type="work">`, that normally does not include a number, indicates that number. Consider this example with Ephrem's 14th Hymn on the Nativity.
```
<div type="work" xml:id="work-14" n="14">
  <div type="section" xml:id="section-14">
    <head type="main">Hymn 14 on the Nativity</head>
    
  </div>
</div>
```

## Prose Paragraphs: `<ab>`
The TEI has a `<p>` element for "paragraphs". Syriac has a complicated set of ways to chunk text and a translation into English takes us even further from the original. For these reasons, we have decided to use `<ab>` instead of `<p>` to encode paragraph-level text.

### `@xml:id`
Similar to the `<div>` discussed above, the `<ab>` receives an `#xml:id` that facilitates identification, pointing, and anchoring. The structure of the `@xml:id`, however, is based on the parent `<div>` element. It takes that string and adds to it a "." followed by a number equal to the position of the `<ab>` as a child of `<div>`. The first `<ab>` child of `<div>` would add a ".1", the second a ".2", and so on.
```
<div type="work" xml:id="work">
  <div type="section" xml:id="section-1">
    <ab xml:id="section-1.1" n="1">Lorem ipsum dolor sit amet consectetur adipiscing elit.</ab>
    <ab xml:id="section-1.2" n="2">Voluptas sed nobis quod consequatur quidem omnis occaecat qui eligendi.</ab>
    <ab xml:id="section-1.3" n="3">Ipsum quo quibusdam cillum est quo et.</ab>
  </div>
  <div type="section" xml:id="section-2">
    <ab xml:id="section-2.1" n="4">Ad facilis laborum quidem aliquip et nostrud.</ab>
    <ab xml:id="section-2.2" n="5">Deleniti aute est aliquip irure vero rerum in dolorem ut cumque distinctio.</ab>
  </div>
</div>
```

### `@n`
The `<ab>` element also receives an `@n` or "number" attribute. This attribute value runs sequentially from the beginning of the work to the end of the work. Notice the differences in the above example between the numbering system used on the `@xml:id` and that used on the `@n` attribute. The `@xml:id` numbering is relevant to the position of the `<ab>` as a child of its parent `<div>` while the `@n` runs sequentially through the whole document. The same applied with additional `<div>` types.
```
<div type="work" xml:id="work">
  <div type="preface" xml:id="preface-1">
    <ab xml:id="preface-1.1" n="1">Lorem ipsum dolor sit amet consectetur adipiscing elit.</ab>
  </div>
  <div type="section" xml:id="section-1">
    <ab xml:id="section-1.1" n="2">Lorem ipsum dolor sit amet consectetur adipiscing elit.</ab>
    <ab xml:id="section-1.2" n="3">Voluptas sed nobis quod consequatur quidem omnis occaecat qui eligendi.</ab>
    <ab xml:id="section-1.3" n="4">Ipsum quo quibusdam cillum est quo et.</ab>
  </div>
  <div type="section" xml:id="section-2">
    <ab xml:id="section-2.1" n="5">Ad facilis laborum quidem aliquip et nostrud.</ab>
    <ab xml:id="section-2.2" n="6">Deleniti aute est aliquip irure vero rerum in dolorem ut cumque distinctio.</ab>
  </div>
  <div type="trailer" xml:id="trailer-1">
    <ab xml:id="trailer-1.1" n="7">Ipsum quo quibusdam cillum est quo et.</ab>
  </div>
</div>
```
## Poetry Sections: `<lg>`
As with prose texts, the child of `<body>` must be a `<div>` with the type "work": `<div type="work" xml:id="work">`. As described above, this top-level `<div>` may or may not have an `@n` attribute. Also as before, this `<div>` contains the entire body of the work regardless of any sections or sub-sections that appear as descendants. 

Where prose texts are structured using `<div>`, poetic texts are structured in much the same way, but using `<lg>`, TEI for "line group" instead of `<div>`. Moreover, the `@xml:id` structure on `<lg>` works the same way as `<div>` with a prose text except that here the ID always starts with "section". Here however, an `@n` attribute is required. The value of the `@n` attribute must match the numerical portion of the `@xml:id`. So the first section of poetic lines would be wrapped in `<lg xml:id="section-1" n="1">`. If that text were the fourth part in a collection of poems, then the first section of lines would be wrapped in `<lg xml:id="section-4.1" n="4.1">`.

## Poetry Lines: `<l>`
The encoding of lines of poetry within a line group is similar to the encoding of paragraphs in a prose document but instead of using `<ab>` we use `<l>`, TEI for "line". Each `@xml:id` begins with "line-", followed by the numerical portion of the `@xml:id` of the parent `<lg>`, followed by the position of that line as the child of its parent. And similar to `<ab>` in a prose text, the `<l>` elements are numbered sequentially in document order.
```
<lg xml:id="section-1" n="1">
  <l xml:id="line-1.1" n="1">Lorem ipsum dolor sit amet consectetur adipiscing elit,</l>
  <l xml:id="line-1.2" n="2">Voluptas sed nobis quod consequatur quidem omnis occaecat qui eligendi.</l>
</lg>
<lg xml:id="section-2" n="2">
  <l xml:id="line-2.1" n="3">Ad facilis laborum quidem aliquip et nostrud,</l>
  <l xml:id="line-2.2" n="4">Ipsum quo quibusdam cillum est quo et.</l>
</lg
```

Here is an example of the attribute values on a poetical work in a collection of poems.
```
<div type="work" xml:id="work" n="4">
  <lg xml:id="section-4.1" n="4.1">
    <l xml:id="line-4.1.1" n="1">Ad facilis laborum quidem aliquip et nostrud,</l>
    <l xml:id="line-4.1.2" n="2">Ipsum quo quibusdam cillum est quo et.</l>
  </lg>
  <lg xml:id="section-4.2" n="4.2">
    ...
  </lg>
</div>
```

## Quotations: `<quote>`
When an encoded text includes quotations, the Syriac Sourcebook uses a `<quote>` element. This is typically a straightforward practice.
```
<ab xml:id="section-58.2" n="2">
  ...
  But, when we approached him to make obeisance to him and receive his blessing, 
    he asked us saying, <quote>Whence are you, my sons?</quote>
  ...
</ab>
```

### Long Quotations
Quotation become a little more complicated when they are very long. If a quotation is an entire paragraph, then the immediate child of `<ab>` should be `<quote>` and all of the text in the `<ab>` should be containing by the `<quote>` element. 
```
<ab xml:id="section-44.1" n="3">
  <quote>
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Voluptas sed nobis quod 
    consequatur quidem omnis occaecat qui eligendi. Ipsum quo quibusdam cillum est 
    quo et.
  </quote>
</ab>
```

If a quotation is so long that it encompasses several paragraphs, then `<quote>` is allowed as the sibling of the `<ab>` elements in a `<div>`. However, the schema will throw an error if a `<quote>` element is the sibling of an `<ab>` element but does not contain more than one child `<ab>` elements.  
```
<ab xml:id="section-3.1" n="9">Lorem ipsum dolor sit amet consectetur adipiscing elit.</ab>
<quote>
  <ab xml:id="section-3.2" n="10">Voluptas sed nobis quod consequatur quidem omnis occaecat qui eligendi.</ab>
  <ab xml:id="section-3.3" n="11">Ipsum quo quibusdam cillum est quo et.</ab>
  <ab xml:id="section-3.4" n="12">Lorem ipsum dolor sit amet consectetur adipiscing elit.</ab>
</quote>
<ab xml:id="section-3.5" n="13">Voluptas sed nobis quod consequatur quidem omnis occaecat qui eligendi.</ab>
```

## Footnote Pointers: `<ptr type="noteAnchor">`
Where a translation of a text typically has superscripted numbers indicating a pointer to a footnote or endnote, the Syriac Sourcebook uses `<ptr>`. In order to identify, number, and connect pointers to notes, the `<ptr>` element requires four attributes and looks like `<ptr type="noteAnchor" xml:id="a7" target="#n7" n="7"/>`.

A `<ptr>` that substitutes for a superscripted footnote number receive a `@type="noteAnchor"`. The `@n` attribute on `<ptr>` is numbered sequentially from the beginning of the work to the end. The value on the `@xml:id` begins with "a" (denoting "anchor") followed by the same number as the `@n` attribute. The `@target` attribute indicates what the pointer points to. The value of the `@target` attribute begins with "n" (denoting "note") followed again by the same number as the `@n` attribute.

## Notes: `<note>`
All notes, whether footnote or endnotes, get encoded in a `<noteGrp>` element that should appear as the following sibling of the work `<div>` as discussed above. The attributes on the `<note>` element identify, number, and connect `<note>` elements to the correct `<ptr>` element in the text. The `<note>` element requires three attributes and looks like `<note xml:id="n7" target="#a7" n="7">...</note>`.

The `@n` attribute on `<note>` is numbered sequentially from the beginning of the `<noteGrp>`. The value on the `@xml:id` begins with "n" (denoting "note") followed by the same number as the `@n` attribute. The `@target` attribute indicates what the note corresponds to. The value of the `@target` attribute begins with "a" (denoting "anchor") followed again by the same number as the `@n` attribute. 

This system of having `@target` attributes on `<note>` elements facilitate the ability in the HTML for the hyperlink in the text to take the user to a footnote and for another hyperlink in the footnote to take the user back to the appropriate place in the text. 

### Maintaining Original Footnote Numbers
The Syriac Sourcebook is made up of many different texts with many different systems for indicating footnotes. We are encoding these texts to display sequentially numbered pointers to sequentially numbered notes. We find this display preferable but we do not want to loose the original footnote numbering entirely. To accomplish this, we use `<choice>`, `<reg>`, and `<orig>` elements. The TEI element `<choice>` allows encoders to encoding something as it originally appears in the text but to also encode a preferable way to view that thing. The Syriac Sourcebook uses this element with two child elements, `<reg>` and `<orig>`. We use `<orig>` to capture the original information that we do not want to loose. 

The example below comes from a text that started the footnote numbers on each page with "1". Here we have the full `<note>` element for the first note appearing on p. 118. 
```
<note xml:id="n7" target="#a7" n="7">
  <choice>
    <reg/>
    <orig>p. 118, n. 1</orig>
  </choice>
  II Tim., IV, 7.
</note>
``` 

While it is not strictly the case that the text string "p. 118, n. 1" appears in the actual translation, this nevertheless offers a convenient way to maintain a connection between the original footnote number and what will appear in HTML. Including the self-closing and empty `<reg/>` will simply result in nothing being displayed in HTML. This will just appear to users as footnote 7 unless they access the TEI file directly.