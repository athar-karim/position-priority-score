# Methodology and Validation

## Decision This Demo Supports

Compare open roles using a weighted, inspectable set of factors.

## Walkthrough

Change one factor and compare both the rank and score breakdown for the affected roles.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and Limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. Treat weights as assumptions and use the score to support, not replace, judgment.

## Technical Notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
