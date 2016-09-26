# Roadmap

## August 2016
### Week 4 (29-3)
- [x] **Finalize metrics and solve issues for `0.1`**
- [x] **Add option to specify table bounding box for Stream** [#32](https://github.com/socialcopsdev/camelot/issues/32)<br />
Currently, Stream can't differentiate between two tables on a single page. After segregating the text into two or more table areas, Stream should work on both separately. This should be implemented such that a user can choose between this or the `hybrid-contour` approach. This and `hybrid` approach should also be available to anything which uses OCR in the future.

## September 2016
### Week 1 (5-11)
- [x] **Finish experiments**<br />
Solve issues tagged with the [Experiment](https://github.com/socialcopsdev/camelot/issues?q=is%3Aissue+is%3Aopen+label%3AExperiment) tag.
- [x] Scope out the changes that need to be made for future additions like the hybrid pipeline, match_on_string for PDFs without tables but with a recurring structure, OCR etc. + general refactoring.
- [x] Develop design for a basic web interface + figure out the tools that'll be needed.

### Week 2 (12-18)
- [ ] **Make hybrid pipeline** [#31](https://github.com/socialcopsdev/camelot/issues/31)<br />
The `Lattice` image processing part has been moved to `imgproc`. All the functions in `imgproc` are sequential i.e. their input is the output from the previous function (`adaptive_threshold` -> `find_lines` -> `find_table_contours` -> `find table_joints`). One case would be passing the output of `find_table_contours` to `Stream`'s `table_area` param. Explore new types of PDFs from the bucket directory and plan how lines (vertical and/or horizontal) can be plugged into `Stream` by tweaking `Stream`'s current implementation or something else. It should be designed so that in the future, some other components like `OCR` can be plugged into the hybrid pipeline easily.

- ~~[ ] **Implement match_on_string**<br />~~
~~Example use case: PDFs like the electoral rolls and national population register. Implement Transform's `match_on_string`-like feature to select fields like `TIN` number, `Name` etc which need to be parsed. Data could be divided into rows based on each occurrence of the first selected field. Initially, the user would need to pass examples of the fields through the CLI, but in the future, after a GUI is created, it should be implemented just like in Transform.~~ Moved to Miscellaneous.

- [x] **Added OCR for image PDFs with grids**<br />

### Week 3 (19-25)
- [x] **Make User Interface** [#13](https://github.com/socialcopsdev/camelot/issues/13)<br />
The initial UI would contain options like ~~batch upload, modify detected contours/lines, display graphs~~ (implemented table selection only).

### Week 4 (26-30)
- [ ] Buffer.

### Miscellaneous
- [ ] **Distributed processing**

- [ ] **Feedback system**<br />
Build on top of the basic UI. Add sliders to tweak various parameters and show results which will include the score and log to user, filter "good" PDFs in each iteration of this feedback loop. Or do some kind of hyperparameter optimization.

- [ ] **Add OCR capability using Tesseract** [#14](https://github.com/socialcopsdev/camelot/issues/14)<br />
~~Find a stable Python wrapper for Tesseract. This should easily build on top of Lattice, as it already detects lines, hence OCR could be applied to cells on a table in the image.~~ However, Stream would need `hybrid` or recursive X-Y cut along with something like PDFMiner's LTTextLine generation using margins.

- [ ] **Preserve table captions/footers** [#2](https://github.com/socialcopsdev/camelot/issues/2)<br />
For Lattice and Stream (with table bbox specified), something as simple as including upper/lower two (parameter) lines should be useful. In Stream (without table bbox), every line is included by default.

- [ ] **Add option to append multi-page tables** [#5](https://github.com/socialcopsdev/camelot/issues/5)
* Refining the stats implemented in the first point should help in automating this process. Either, user could choose one of the possible headers to append tables on continuous pages, or specify a header which then would be matched with possible headers of tables on continuous pages.
* The user could choose what happens to each type of <100% non-empty row. (whether it should be merged to the upper row, or the lower one etc)

- [ ] **Implement match_on_string**<br />
Example use case: PDFs like the electoral rolls and national population register. Implement Transform's `match_on_string`-like feature to select fields like `TIN` number, `Name` etc which need to be parsed. Data could be divided into rows based on each occurrence of the first selected field. Initially, the user would need to pass examples of the fields through the CLI, but in the future, after a GUI is created, it should be implemented just like in Transform.
