# Open GitHub desktop
- Current repository = `syriac-translations`
- Current branch = `Ethan_edits`
- Click "`Fetch origin`" to ensure you have the latest version of the data
# Open oXygen
- Open the letter file you will edit, note work URI number `<title ref="http://syriaca.org/work/####">`
- Open the SPEAR file with the same number as that work URI and tile viewers side-by-side
# Required Work on All Letters
- Transpose all-caps in `<head type="main">` to title case, i.e. first letter capitalized in all but minor words.
- Identify all of the person names in the head and wrap in `<persName ref="http://syriaca.org/person/####">`. 
   - See below for an easy way to find person URIs in the SPEAR file.
- Ensure that for every person mentioned as a recipient of a letter in the head, there is a corresponding `<persName>` with `@ref` attribute nested under `<correspAction type="received">`.
- Wrap all person names in main text in `<persName>` with `@ref` attribute
   - In the SPEAR file, search
      - Search box = `<persName ref=".+?">\w+</persName>`
      - XPath box = `body`
      - Options = select `Regular expression`
      - Select = `Find All`
   - Unlike you might find in SPEAR, wrap just the name but NOT name plus title or place
   - "Severus" but not "Severus of Antioch" or "Severus, Bishop of Antioch"
- Wrap all place names in main text in `<placeName>` with `@ref` attribute
   - In the SPEAR file, search
      - Same as with persons above but search box = `<placeName ref=".+?">\w+</placeName>`
   - This can get a little tricky as we have separate URIs for entities that might share a name. 
      - Examples:
         - A city, the episcopal diocese associated with a city, and a region around a city
         - A political boundary like a Roman province and a more vague area that might share it’s name.
      - Rule of thumb: 
         - Use diocese only when explicit: "bishop of X" or "diocese of X" 
         - Use province only when explicit: "province of Y" or if someone is the Magister Militum "per Orientem"
      - You can lean on the SPEAR encoding here.
      - If in doubt, leave the `@ref` attribute empty. The error it throws will alert me to check into it.
# The Different Collections of Letters Have Different Issues with Notes
## PO Letters need their notes edited
- To highlight all notes in text file, search 
   - Search box = `<note.+?</note>`
   - XPath box = `body`
   - Options = select `Regular expression` and `Dot matches all`
   - Select = `Find All`
- Check that biblical books have been written out if full, not abbreviated
- Format biblical citations [Book name] ##:## (chapter:verse); i.e. Matthew 7:12
- Where there is a note `<!-- CHECK TRANSCRIPTION -->` go ahead and check the Greek. If it looks accurate you can delete the comment. If it is not correct or if you have questions about the Greek, just leave it there for me as working with non-Latin alphabets in oXygen can be tricky in.
## "Select Letters" need notes added
- The S.L. letter do not have any footnotes added yet.
- In the exact spot where the note number appears in the text [no extra space even!], add: `<note type="footnote" n="[#]"  resp="#ebrooks">[type footnote here]</note>`
   - For the `@n` attribute value, use sequential numbers start the first `<note type="footnote">` at "1" and numbering each in order.
   - For the text node, type the footnote as it appears in the print edition
      - The only exception to the above is that you should type out the names of biblical books in full rather than using Brooks' abbreviations.
# Save your work often!
- Save to your hard drive frequently
- At least at the end of every work session, but perhaps more often, commit your changes in GitHub Desktop and push them to GitHub.
