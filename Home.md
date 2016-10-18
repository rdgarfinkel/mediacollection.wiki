Welcome to the mediacollection wiki!

# Overview
Each media type has it's own table headers on the administrative and non-administrative pages.<br>
<br>
In the non-administrative pages, at the top left, you'll see the date that the text database was last updated, and the table headers can be dynamically sorted when you are at the top of the resulting page.<br>
<br>
In the administrative pages, you'll see the date the text database was last updated at the bottom of the page, as well as an overall count of the media currently displayed, and as a breakdown of each individual category. Here, you can also add, edit, and delete media items.<br>
<br>
Also in the administrative pages, there's an additional option of "config," which can be used to be able to preview changes to the text database. After changing the options, you'll be redirected back to the media section that you were on previously. Here, you'll be able to:<br>
- enable write: enable/disable actual changes to your database<br>
- preview hidden: enable/disable a preview of the changes to the database in only the HTML code<br>
- preview shown: enable/disable a preview of the changes to the database within the visible administrative window<br>
- sort by: enable/disable article sort moves "The" at the beginning of titles to the end when enabled, or at the front when disabled<br>

As of 2016.10.17, there is now an additional view of your current media types database listed together with the EAC/UPC/ISBN entries for verification that they match, or are similar. In this view, you're looking at each database media type entry with a white background, and below those entries are the EAC/UPC and ISBN entries for comparison. EAC/UPC entries appear first, and ISBN second. If the individual fields match the white background entry fields, the fields will appear with a green background. If the individual fields do not match the white background entry fields, the fields will appear with a red background. It's not necessarily a bad thing if fields are red, just an easy indicator when scrolling quickly that an item should be verified.<br>
Clicking the underlined EAC/UPC or ISBN entries will bring you to edit the EAC/UPC or ISBN entries. The left side will contain the EAC/UPC or ISBN entry data, and the right side is what appears in the EAC/UPC/ISBN database.<br>
There's also a 'Generate' option when in the EAC/UPC/ISBN database to create the database using your current media type databases.

# Notes
Text/character swaps
- Swaps that occur automatically server side for database/display
  - <b>&</b> ampersand symbol will be swapped for <b>and</b>
  - <b>"</b> double quote symbol will be swapped for <b>''</b> two single quote symbols
  - <b>#</b> pound symbol will be swapped for <b>(pound)</b>
- Swap that does not occur automatically server side (currently)
  - <b>+</b> plus sign needs to be entered as <b>(plus)</b> manually, until further notice