# Generate slideshows and PDFs

## Slideshows

In the same folder as the text document, run the following:
```
$ asciidoctor -T ~/training-new/tools/asciidoctor-reveal.js/templates/slim file.txt
```

This will generate an HTML file with the slideshow. When you run the slideshow, the `reveal.js` folder needs to be in the same folder as this file.

## PDFs

In the same folder as the text document, run the following:
```
$ asciidoc -o print.html --attribute stylesheet=~/Dropbox/ESL/Courses/esldoc.css basic-erlang.txt
```

You can include the option `-n` to add numbering to the headings.

If there are speaker notes, you will get errors like the following:
```
asciidoc: ERROR: applications.txt: line 83: illegal style name: NOTE.speaker
```
These can be ignored.

The command will generate an HTML file named `print.html`. Open this file in a browser, select **File > Print**, then the click the **PDF** box and select **Save as PDF**.
