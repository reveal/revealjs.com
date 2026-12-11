---
id: pdf-export
title: PDF Export
layout: default
---

# PDF Export

Presentations can be exported to PDF via a special print stylesheet. Here's an example of an exported presentation that's been uploaded to SlideShare: https://slideshare.net/hakimel/revealjs-300.

Note: This feature has only been confirmed to work in [Google Chrome](https://google.com/chrome) and [Chromium](https://www.chromium.org/Home).

## Instructions

1. Open your presentation with `print-pdf` included in the query string, for example: `http://localhost:8000/?print-pdf`. You can test this at [revealjs.com/demo?print-pdf](/demo/?print-pdf).
1. Open the in-browser print dialog (CTRL/CMD+P).
1. Change the **Destination** setting to **Save as PDF**.
1. Change the **Layout** to **Landscape**.
1. Change the **Margins** to **None**.
1. Enable the **Background graphics** option.
1. Click **Save** 🎉

![Chrome Print Settings](https://s3.amazonaws.com/hakim-static/reveal-js/pdf-print-settings-2.png)

## Presentations inside an iframe

Open the presentation URL directly and add `print-pdf` to that URL. Printing the page that contains the iframe can clip the slides and include the surrounding page.

If you're sharing a public deck, try the direct print URL in a fresh Chrome profile or [a separate Chrome desktop](https://cloudbrowser.tv/browser-in-browser) to see what the recipient can export.

## Speaker Notes

Your [speaker notes](/speaker-view/) can be included in the PDF export by enabling the `showNotes`.

```js
Reveal.configure({ showNotes: true });
```

Notes are printed in an overlay box on top of the slide. If you'd rather print them on a separate page, after the slide, set `showNotes` to `"separate-page"`.

```js
Reveal.configure({ showNotes: 'separate-page' });
```

## Page Numbers

If you want to number printed pages, make sure to enable [slide numbers](/slide-numbers/).

## Page Size

Export dimensions are inferred from the configured [presentation size](/presentation-size/). Slides that are too tall to fit within a single page will expand onto multiple pages. You can limit how many pages a slide may expand to using the `pdfMaxPagesPerSlide` config option. For example, to ensures that no slide ever grows to more than one printed page you can set it to 1.

```js
Reveal.configure({ pdfMaxPagesPerSlide: 1 });
```

## Separate Pages for Fragments

[Fragments](/fragments/) are printed on separate slides by default. Meaning if you have a slide with three fragment steps, it will generate three separate slides where the fragments appear incrementally.

If you prefer printing all fragments in their visible states on the same slide you can use the `pdfSeparateFragments` config option.

```js
Reveal.configure({ pdfSeparateFragments: false });
```

## Alternative Ways to Export

You can also use [decktape](https://github.com/astefanutti/decktape) to convert your presentation to PDF via the command line.
