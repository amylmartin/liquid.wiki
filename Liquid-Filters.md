Filters are simple methods that modify the output of numbers, strings, variables and objects. They are placed within an output tag ```{{ }}``` and are denoted by a pipe character ```|```.

* [Append](#append)
** Add one string to another
* [Capitalize](#capitalize)
** Coverts a string to uppercase
* [DateOnly](#dateonly) 
** Filter DataTime object to display date only
* [DividedBy](#divideby)
** Division
* [Downcase](#downcase) 
** Converts a string to lowercase
* [First](#first) 
** Get the first element of the passed in array
* [FormatCurrency](#formatcurrency) 
** Formats price to the correct number of decimal places with the appropriate currency symbol
* [FormatDate](#formatdate) 
** Formats the date to the iso-8601 standard. The time will all be zero
* [FormatDateAndTime](#formatdateandtime) 
** Formats both the date and time to the iso-8601 standard
* [Join](#join) 
** Join elements of the array with a certain character between them
* [Last](#last) 
** Get the last element of the passed in array
* [Limit](#limit) 
** Limit the number of loops returned
* [Minus](#minus) 
** Subtraction
* [NewlineToBr](#newlinetobr) 
** Add <br /> tags in front of all newlines in input string
* [NextPage](#nxtpage) 
** Generates a Navigate Url for a Hierarchy Node that goes forward to a new page. The number of pages to go forward can be specified by the parameterer pageArgument. If this is not specified, the link will be for the next page
* [PageSize](#pagesize) 
** A filter that can generate a navigate url to change the page size. The new page size to used is passed in the newPageSize parameter
* [Plus](#plus) 
** Addition

* Prepend (Prepend a string to another)
PreviousPage	Generates a Navigate Url for a Hierarchy Node that goes back to a previous page. The number of pages to go back can be specified by the parameterer pageArgument. If this is not specified, the link will be for the previous page.
Remove	Remove a substring.
RemoveFirst	Remove the first occurrence of a substring.
Replace	Replace occurrences of a string with another.
ReplaceFirst	Replace the first occurence of a string with another.
Size	Return the size of an object, which could be an array, string etc.
Slice	Return a part of a string
Sort	Sort elements of the array. Currently works for basic types like string, int .etc
Split	Split input string into an array of substrings separated by given pattern.
StripHtml	Remove all HTML tags from a string
StripNewlines	Remove all newlines from the string
Times	Multiplication
Truncate	Truncates a string down to specific amount of characters.
TruncateWords	Truncates a string down to specific amount of words.
Upcase
