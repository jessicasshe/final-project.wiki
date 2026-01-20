## FEATURE: Create Book for Book Club 
Notes: When the user wants to add a new book into the club for them to track and others to find (that other members are reading), here is how book uniqueness is handled:

--> Books can have different covers, number of pages, despite the same author and title because of different editions and formats (hardcover, paperback, special anniversary). 
--> Only handle when all column values are exact. 

--> When the user wants to add an existing Book Club book into their OWN collection (UserBooks), the database operator must check that all the column values are UNIQUE.  

--> Add a warning message when the user saves details, to let them know that all club members can freely edit and find the books anyone is reading in the club

## ALL WINDOW FEATURES: Have error messages show up as popups 

## FEATURE 2: BOOK COLLECTION LIST OVERVIEW
-> The current overview has 3 lists that only show the book names in a Jlist.
-> Want to make it more interactive by showing the Book Image (Less wide, leftmost column) and then a longer column with the book name and author, but may not have time to implement for the current iteration.

## FEATURE: SEARCH BOOKS
--> User can search by author or by title. 

## FEATURE: SINGLE BOOK OVERVIEW
--> Some buttons displayable if a UserBook 
--> Options to add/remove from collection, edit basic info, change reading progress, open reading notes 
--> Images currently aren't to scale.

## FEATURE: READING NOTE OVERVIEW
--> Shows a list of chapters that have reading notes created. 
--> Able to sort by Ascending/Descending, search and open new notes.

## FEATURE: SINGLE NOTE OVERVIEW
--> User can edit the text box. Shows a last edited date stamp. Save and delete buttons available. 


## FEATURE: ANNOUNCEMENTS BOARD 
--> Admin can edit meeting links and the announcement displayed.

## FEATURE: READING STREAK 
--> User gets a popup when navigating to their book list asking if they read their book today. 
