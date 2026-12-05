# PDF Factsheet Splitter

Splits a combined monthly factsheet PDF into one file per portfolio or fund, in the browser. Nothing is uploaded anywhere.

Investment firms often receive one long PDF holding every portfolio's factsheet, then spend time each month cutting it up by hand to send to clients. This tool does it in seconds.

## How it works

- Opens the PDF with pdf.js and reads the text layer of every page.
- Ignores lines that repeat on most pages (headers, footers, disclaimers).
- Takes the largest heading in the top third of each page as that page's portfolio name, and demotes headings that recur in separate runs (such as "Performance") as section titles.
- Groups consecutive pages with the same name into one factsheet, so factsheets of different lengths split correctly.
- Reads the month from the document and uses it in the file names.
- Every detected name can be edited before splitting. If the PDF has no text layer (a scan), it falls back to fixed page splitting.
- Downloads each file, or all of them as a ZIP.

## Use

Open `index.html` in a browser, drop in the PDF, check the names, split.

## Built with

pdf.js, pdf-lib and JSZip, loaded from cdnjs. Single HTML file, no build step.

## Licence

MIT.
