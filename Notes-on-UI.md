Here are written some thoughts about the User Interface of PoWA

# Current state

## Login page

 - Labels are cliquable but it doesn't do anything
   - TODO fix the labels `for` attribute
   - TODO fix the inputs `id` attribute
 - Login form is too large

## Configuration settings page

 - The dates selector remains visible though it's not useful for this page
 - parameters keys are clickable, this is not useful
 - Text in the first column in table are centered, this looks weird
 - Sorting doesn't seem really useful
 - CSV export button could be less prominent

## Main menu (navigation bar)

 - Some elements are clickable even if they have no influence
 - The name of the chosen database is displayed. It could be removed since it's a duplication with the underneath breadcrumb
 - Logout button could be prettier -> add an icon
 - Logo is clickable but it doesn't do anything

## Query page

 - The first bloc in the page is high even if almost empty
   - TODO make its height relative to its content
   - TODO a `max-height` with `overflow: auto`
 - Footer in the first bloc is sometimes cropped
![capture du 2017-06-14 13-42-04](https://user-images.githubusercontent.com/319774/27130614-4f349320-5107-11e7-991a-77a9dd2fea36.png)
 - SQL font size is really big
 - PGCACHE tab: 3 charts on the same line

## Left menu

 - This menu is not really useful
  - "Configuration overview" to be put elsewhere
  - Selection of database to be put elsewhere

## Footer
 - Margin is missing on left and right side
 - Colors are not consistent, everything is green though not everything is clickable

## General comments

 - Tables: the "no data" statement is shown with only one column, the table grid is somewhat broken
 - Colors consistency should be improved (links, texts, ...)
 - Date range is not kept when navigating from one page to an other (always switches to '1 day')
 - Date range picker is divided into two parts. It isn't useful ~~since inputs are not editable~~ (actually they are) and a picker dropdown shows up as soon as an input is clicked.
   - TODO: use a single (not editable) input (see temBoard)
 - ID number for a query doesn't seem to be useful
 - '# of execution' could be replaced by something more meaninfull 'Number of executions', 'Exécution count', or simply 'Executions'. 'Executed **xxx** times' would work as well.
 - Display only relevant values for time duration ("23 hours 37 min 10 s 624 ms 690 µs" -> "23 hours 37 min" -> "23 h 37 m")
 - Table headers should be consistent between databases list and queries list for a database
 - Elispsis should be used to indicate that SQL statement has been truncated

# Possible enhancements

## Home Page
![home](https://user-images.githubusercontent.com/319774/27481517-3cf0b258-581d-11e7-83a6-ad27f810eb0b.png)

 - 1 - Postgres settings accessible from top bar,
 - 2 - If no database is selected, breadcrumb shows a dropdown button to select database,
 - 3 - Date range appears as a single field
 - 4 - Add icon next to logout button,
 - 5 - Export buttons more unadvertised,
 - 6 - Tables cleared off (see http://www.darkhorseanalytics.com/blog/clear-off-the-table):
   - Remove borders,
   - Decrease precision of durations,
   - Use color only for links,
   - Get rid of pagination as much as possible
   - Use sorting sparingly
   - Don't center text (align left for text, right for numbers)

## Settings

![configuration](https://user-images.githubusercontent.com/319774/27481519-3f4c6cf4-581d-11e7-9bd7-ca539da41241.png)

 - 1 - Clear off table and use scroll if relevant

## Database

![database](https://user-images.githubusercontent.com/319774/27481522-40fbc112-581d-11e7-95c0-10f0f9631c56.png)

