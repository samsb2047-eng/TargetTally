# TargetTally

Compare two lists of gene symbols offline. This small tool is designed for students checking the overlap between compound targets and disease-associated genes before further analysis.

## Try it

Open **index.html** in a browser with JavaScript enabled. No install, account, server or network connection is required. Click **Load example**, then switch between **Shared**, **A only**, **B only** and **Duplicates**. Click **Clear** before entering your own data.

Paste one column per list, without a header, scores or comments. Whitespace, commas and semicolons separate symbols. Matching is case sensitive unless you enable **Ignore case**, which uppercases both inputs. Prefer exact matching when case is meaningful. Use a single species and identifier system. No alias resolution, database lookup or gene validation occurs.

## Check the example

These lists are illustrative, with no claim about the biology of a compound or disease.

| List | Input |
| --- | --- |
| A | MAOB, DRD2, ACHE, MAOB, CYP1A2 |
| B | DRD2, MAOB, SNCA, PARK7 |

A has five entries but only four distinct symbols. MAOB occurs twice in A. The intersection is DRD2 and MAOB. A alone contains ACHE and CYP1A2. B alone contains PARK7 and SNCA.

The Jaccard index divides the size of the intersection by the size of the union. Here it is 2/6, displayed as 33.3%. Two empty lists give an undefined index, shown as a dash. An overlap is descriptive and cannot establish biological activity or significance.

## Export and reproduce

**Export all as CSV** gives one row per distinct symbol, sorted by symbol, with the occurrence count in each list, subset (shared, aOnly or bOnly) and matching mode. It includes all subsets regardless of the selected tab. Potential spreadsheet formula prefixes receive a leading apostrophe. Import the symbol column as text to avoid spreadsheet date conversions. Keep the original lists, database versions, filters and species with the CSV for reproducibility. The tool does not send data anywhere or maintain a history.

## Test and contribute

Run `node --test tests/core.test.cjs` with Node.js 20 or newer from the project directory. No packages are required. The tests use the same comparison and export functions as the page. For interface changes, also try the example at phone and desktop widths and confirm the export contains six data rows. Include a minimal synthetic example, expected result and a regression test with bug fixes. Please keep private data out of contributions.

Version 0.1.0 · MIT license
