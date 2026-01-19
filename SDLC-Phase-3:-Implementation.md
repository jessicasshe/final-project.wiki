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

## FEATURE: SINGLE BOOK OVERVIEW

## FEATURE: READING NOTE OVERVIEW

## FEATURE: SINGLE NOTE OVERVIEW

## FEATURE: ANNOUNCEMENTS BOARD 
