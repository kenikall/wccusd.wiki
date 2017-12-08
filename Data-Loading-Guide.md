# WCCUSD WBLAPP.org Data Loading Guide
To create a new batch of students each year, or to add a chunk of students who have enrolled after the initial batch was loaded, use the following procedure.

1. Download the source data file as a CSV or Excel file from the IT department.
2. Open it in Excel
3. Open the Ethnicity Codes excel file in excel too
4. Copy the ethnicity names and codes and paste them as a new sheet/tab in the main data file. Rename this tab by double clicking on it and call it “race”
5. Create a new Column name in the student file called Race
6. Paste this formula into it, all the way down the file.

=VLOOKUP(H2,race!A$2:B$20,2,FALSE)

(We are assuming you have Sheet 2 with the ethnicity codes
Paste this formula all the way down the table.

7. Select the whole column by clicking on the field name in the border:

![race](https://github.com/kenikall/wccusd/blob/master/wccusd/selectrace.png)

8. Copy it
9. Right click on the same place in the column and select PASTE>SPECIAL and select VALUES
10. Delete the original ETHNICITY column.
11. SAVE.
12. Save as a CSV file to load. Give it a clear name that says WBLAPP_Students_Nov_2017.csv
13. You’re done, easy!
