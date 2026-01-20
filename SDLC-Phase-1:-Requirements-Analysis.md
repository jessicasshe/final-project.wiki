# FEATURE 0: SIGN UP/LOGIN 
## Conditional statements, data storage, file I/O
* Members first have to create an account as a 'Member' 
-> Only one administrator's login info is pre-recognized -> can set other people as administrators only


# FEATURE 1: READING REMINDERS
## Concepts used: Conditional statements, data storage 
* Pinned/main message on the discussion board showing the next reading deadline (+ add a timezone converter?) 
* Show an additional message depending on how many pages the user has logged (ex. 24/360 pages read. You're __% there!) 

# FEATURE 2: BOOK DATABASE
## Concepts used: OOP, conditional statements, file I/O, collections
** Current Book Section **
* Deadline (Start Date - End Date)
* Administrator can enter the book the club is currently reading 
* Members can record their individual progress 
* Display of how many registered club members have completed the book 
* Brainstorm page of what you want to talk about in the public discussion

**Full Collection Section**
* List of books that have been previously read (w/ same features as current book section, just as an archive)

# FEATURE 3: ANNOUNCEMENT/DISCUSSION BOARD
## External link referrals, OOP, file I/O & data storage
* Pinned zoom link (online book club)
* Each post has a type, similar to Reddit (ex. Deadline, Discussion, General, Reminder)

# FEATURE 4: READING NOTES
## Collections, OOP, Databases
* Connect to the book object 
* Open up & take reading notes, save for later access



For more complicated data storage (not just simple text), a database is required in order for the data to not disappear once opened. 
We can do this using SQLite.
