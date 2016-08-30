# Roadmap

- [x] **Finalize metrics for version 0.1**
* ~~[#29](https://github.com/socialcopsdev/camelot/issues/29)~~
* ~~[#37](https://github.com/socialcopsdev/camelot/issues/37)~~

- [ ] **Update docs with API changes**
* README
* docs
* docstrings
* Wiki

- [ ] **Write shell script for one-click installation**<br />
Figure out how to automatically copy `cv2.so` from system site-packages when working in a virtual environment, or any other workaround.

- [ ] **Add option to specify table bounding box for Stream** [#32](https://github.com/socialcopsdev/camelot/issues/32)<br />
Currently, Stream can't differentiate between two tables on a single page. After segregating the text into two or more table areas, Stream should work on both separately.

- [ ] **Improve image generation for Lattice**<br />
Currently, sometimes due to poor image quality*, extra lines are detected which leads to extra intersections (joints) contributing to table building. Read [Wand docs](http://docs.wand-py.org/en/0.4.3/) to find if a single configuration can always lead to the best quality image, if not, then add parameters.

- [ ] **Preserve table captions/footers** [#2](https://github.com/socialcopsdev/camelot/issues/2)<br />
For Lattice and Stream (with table bbox specified), something as simple as including upper/lower two (parameter) lines should be useful. In Stream (without table bbox), every line is included by default.

- [ ] **Add option to append multi-page tables** [#5](https://github.com/socialcopsdev/camelot/issues/5)
* Refining the stats implemented in the first point should help in automating this process. Either, user could choose one of the possible headers to append tables on continuous pages, or give specify a header which then would be matched with possible headers of tables on continuous pages.
* The user could choose what happens to each type of <100% non-empty row. (whether it should be merged to the upper row, or the lower one etc)

- [ ] PDFs without a tabular (but recurring) structure, Example use case: PDFs like the electoral rolls and national population register. Could implement the Transform-like feature to select specific fields like `TIN` number, `Name` etc which need to be parsed. Data could be divided into rows based on each occurrence of the first selected field. Initially, the user would need to pass examples of the fields through the CLI, but in the future, after the GUI is created, it should be implemented just like in Transform.

- [ ] **Use both Lattice and Stream on hybrid PDFs** [#31](https://github.com/socialcopsdev/camelot/issues/31)<br />
Look at PDFs like the following and the one mentioned in #14. TBD<br />
![](http://i.imgur.com/SPhLfQV.png)

- [ ] **Add OCR capability using Tesseract** [#14](https://github.com/socialcopsdev/camelot/issues/14)<br />
Find a stable Python wrapper for Tesseract. This should easily build on top of Lattice, as it already detects lines, hence OCR could be applied to cells on a table in the image. However, Stream would need recursive X-Y cut along with something like PDFMiner's LTTextLine generation using margins.

- [ ] **Add option for distributed processing**

- [ ] **Make User Interface** [#13](https://github.com/socialcopsdev/camelot/issues/13)<br />
Choose a front end framework to work with and pick it up quickly. The initial UI would contain options like batch upload, modify detected contours/lines, display informative log as graphs etc.

- [ ] **Feedback system**<br />
Build on top of the basic UI. Add sliders to tweak various parameters and show results which will include the score and informative log to user, filter "good" PDFs in each iteration of this feedback loop. Or do some kind of hyperparameter optimization.