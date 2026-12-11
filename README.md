# CEE Atlas

A static starter library of original, labelled biology diagrams for CEE preparation. The initial six diagrams are schematic study aids, not a complete or officially verified syllabus collection.

Run `python -m http.server 8000 --bind 0.0.0.0` and open the site. Deploy the repository root as a static site (on Vercel, select **Other** and use `.` as the output directory without a build command). The included Vercel configuration sets caching and cross-origin headers for the images. No database or build step is required.

Each diagram is served directly under `images/<slug>.svg`. Publish on a stable HTTPS domain before distributing links; links copied in the development preview point to that preview. Copy embed includes a plain HTML image tag with attribution. Preserve published slugs when updating the catalog.

Original SVG diagrams are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); credit CEE Atlas. To expand the library, map topics to the current CEE syllabus and add original or openly licensed, reviewed diagrams with image-specific attribution. Don't rehost online images without permission. `python make_diagrams.py` regenerates the original SVGs and catalog.
