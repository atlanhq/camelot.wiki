# Command-line flows

In this wiki, we'll go through various flows of parsing different types of PDFs.

## EC2005_Dir_All.pdf [40k page PDF]

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream1.png]]

Let's run on a single page first (using the third page in this PDF as the first two are images)

<pre>
$ camelot -p 3 stream EC2005_Dir_All.pdf
UserWarning: page-1: Only one column was detected, the PDF may have no tables. Specify ncols if the PDF has<br />tables.
</pre>

`Stream` guesses the number of columns in a PDF table, by calculating the mode of the number of elements in a row across all table rows. Looks like in this PDF, the mode comes out to be 1. In such cases, we need to explicitly pass the number of columns, so that `Stream` only considers rows with the number of elements equal to the value we pass, in order to generate column boundaries.

<pre>
$ camelot -p 3 -X page -Z stream -n 5 EC2005_Dir_All.pdf
1 page was processed in 0.19 seconds. Text was assigned to each cell with an average assignment score of<br />98.56, which is pretty good.
</pre>

After examining the generated CSV, we can see that header rows can be merged by increasing the `ytol`. (Make sure that relative distance between headers and other cells is smaller otherwise other rows could get merged too) Also, from the following bar plot, it looks like there are a lot of rows which are not fully non-empty.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream1_page.png]]

<pre>
$ camelot -p 3 -X page -Z stream -n 5 -y 10 EC2005_Dir_All.pdf
1 page was processed in 0.21 seconds. Text was assigned to each cell with an average assignment score of<br />98.51, which is pretty good.
</pre>

After comparing this bar plot, with the previous one, we can conclude that the number of full non-empty rows have increased, due to the fact that previously different rows got grouped into a single one when we increased the `ytol`.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream1_page_y.png]]

Now let's run this configuration over first 11 pages and plot the all,rc distributions.

<pre>
$ camelot -p 3-14 -X all,rc -Z stream -n 5 -y 10 EC2005_Dir_All.pdf
11 pages were processed in 2.02 seconds. That's an average of 0.18 seconds per page. Text was assigned to<br />each cell with an average assignment score of 99.12, which is pretty good. Tables on pages 1-11<br />can probably be appended.
</pre>

The following bar plot shows that half of the rows are fully filled while the other half are not. This is due to the fact that without lines, there is not deterministic way to know if text spanning multiple rows in fact belongs to only one row. So, we'll require an extra cleaning step in this case to group the rows together after finding some recurrent pattern in the way text is placed.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream1_all.png]]

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream1_rc.png]]

## mexican_towns.pdf [7k page PDF]

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream2.png]]

Let's run on a single page first.

<pre>
$ camelot -p 1 -X page stream mexican_towns.pdf
</pre>

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream2_page.png]]

Nice, no warning was given, let's check if the correct number of columns were detected. Alas, it detected 7 columns as opposed to the ground truth of 6. That's because of the space between the 4th column and its header "Nombre Municipio". We can fix this by increasing the `mtol`. Also, note that headers are coming in different rows, let's increase `ytol` like we did for the previous PDF.

Comparing this plot with the previous one shows that the number of columns are now being correctly detected as the number of fully non-empty rows has increased.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream2_page_y10_m8.png]]

Now let's run on the first 11 pages with this configuration and plot all,rc distributions.

<pre>
$ camelot -p 1-11 -X all,rc stream -y 10 -m 8 mexican_towns.pdf
</pre>

Looks like there are a small percentage of rows that aren't fully non-empty, we can safely conclude that these are the headers which are being detected in different rows.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream2_all.png]]

The number of columns across all tables is also 6.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/stream2_rc.png]]

## 38th_wk13.pdf

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/lattice.png]]

Since there are lines in this PDF, we'll use the `Lattice` method. Let's run on a single page first to see if we need to tweak any parameters or not.

<pre>
$ camelot -p 2 -Z lattice 38th_wk13.pdf
1 page was processed in 3.14 seconds. Text was assigned to each cell with an average assignment score of<br />100.00, which is pretty good.
</pre>

Looks like we don't need to change any parameters, let's run it on the whole PDF and plot non-empty cells and row-column distributions.

<pre>
$ camelot -p all -X all,rc lattice 38th_wk13.pdf
</pre>

That bar on `0.0` indicates that there may be some rows which are completely blank.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/lattice_all.png]]

Also, the column distribution shows that there may be some tables with 23 columns.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/lattice_rc.png]]

After seeing the PDF, we conclude that these outliers are due to the inclusion of page 1 in the parsing process. Page 1 of this PDF doesn't contain any tables. Now, let's run it on all pages except page 1.

<pre>
$ camelot -p 2-11 -X all,rc -Z lattice 38th_wk13.pdf
10 pages were processed in 32.40 seconds. That's an average of 3.24 seconds per page. Text was assigned to <br/>each cell with an average assignment score of 99.98, which is pretty good. Tables on pages 2-8, 8-11 can<br/ >probably be appended.
</pre>

We see that the bar on `0.0` has vanished as all the tables do not contain any empty rows. Note that the percentage of fully non-empty rows isn't 100 due to presence of spanning cells in the tables.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/lattice_all_ex.png]]

The column distribution now shows that there are only 9 and 10-column tables in the PDF which are on consecutive pages according to the summary that was generated.

[[https://github.com/socialcopsdev/camelot/blob/master/docs/assets/lattice_rc_ex.png]]
