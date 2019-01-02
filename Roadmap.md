This page of the wiki details the development roadmap for Camelot. You can check out the [HISTORY.md](https://github.com/socialcopsdev/camelot/blob/master/HISTORY.md) to see release history.

**Note: This is just the planned issue list associated with each milestone. To see the actual issue list, check out the Github [milestones](https://github.com/socialcopsdev/camelot/milestones).**

## v0.2.0 ✔️

- Port to Python3 [#81](https://github.com/socialcopsdev/camelot/issues/81)

## v0.3.1 ✔️

- Make matplotlib an extra and merge [#179](https://github.com/socialcopsdev/camelot/pull/179)

## v0.3.2 ✔️

- Public interface to access detected geometries [#186](https://github.com/socialcopsdev/camelot/issues/186)

## v0.4.0 ✔️

- Automatic table detection for Stream [#102](https://github.com/socialcopsdev/camelot/issues/102)

## v0.4.1 ✔️

- Fix ModuleNotFoundError (chardet) [#210](https://github.com/socialcopsdev/camelot/issues/210)

## v0.5.0 ✔️

- Update comparison with Tabula (only for Stream) and pdfplumber [#183](https://github.com/socialcopsdev/camelot/issues/183)
- Add `--verbose` flag [#204](https://github.com/socialcopsdev/camelot/issues/204)
- Add more plot types to Stream (text edges and table areas) [#207](https://github.com/socialcopsdev/camelot/issues/207)
- Fix text assignment behavior
    - [#213](https://github.com/socialcopsdev/camelot/issues/213)
    - [#192](https://github.com/socialcopsdev/camelot/issues/192)
    - [#141](https://github.com/socialcopsdev/camelot/issues/141)
    - [#105](https://github.com/socialcopsdev/camelot/issues/105)

## v0.6.0 ✔️

- Add support for URLs in read_pdf [#91](https://github.com/socialcopsdev/camelot/issues/91)
- Add option to pass pdfminer parameters to read_pdf [#170](https://github.com/socialcopsdev/camelot/issues/170)
- Add CLI usage examples [#143](https://github.com/socialcopsdev/camelot/issues/143)
- Fix duplicate strings inside cell
    - [#194](https://github.com/socialcopsdev/camelot/issues/194)
    - [#103](https://github.com/socialcopsdev/camelot/issues/103)

## v0.7.0

- Create debian package [#214](https://github.com/socialcopsdev/camelot/issues/214)
- Search for tables in certain page regions [#209](https://github.com/socialcopsdev/camelot/issues/209)
- Add export to sqlite database [#212](https://github.com/socialcopsdev/camelot/issues/212)
- Remove ghostscript CLI call or replace it with Pillow
    - [#152](https://github.com/socialcopsdev/camelot/issues/152)
    - [#96](https://github.com/socialcopsdev/camelot/issues/96)

### TODO

- Automatically detect between lattice/stream [#211](https://github.com/socialcopsdev/camelot/issues/211)
- Make PDFHandler more efficient [#106](https://github.com/socialcopsdev/camelot/issues/106)
- Page splitting is slow for some PDFs [#79](https://github.com/socialcopsdev/camelot/issues/79)
- Image processing/table detection bugs
    - [#201](https://github.com/socialcopsdev/camelot/issues/201)
    - [#200](https://github.com/socialcopsdev/camelot/issues/200)
    - [#147](https://github.com/socialcopsdev/camelot/issues/147)
- Are stats actually usable? Add benchmarks/tests [#83](https://github.com/socialcopsdev/camelot/issues/83)