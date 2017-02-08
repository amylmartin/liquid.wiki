Filters are simple methods that modify the output of numbers, strings, variables and objects. They are placed within an output tag ```{{ }}``` and are denoted by a pipe character ```|```.

## Array Filters
Change the output of the arrays.

* [Join](#join) 
* [First](#first) 
* [Last](#last) 
* [Size](#size) 
* [Sort](#sort)
* [StripHtml](#striphtml)
* [StripNewlines](#stripnewlines)

## String Filters
String filters are used to manipulate outputs and variables.

* [Append](#append)
* [Capitalize](#capitalize)
* [Downcase](#downcase) 
* [NewlineToBr](#newlinetobr) 
* [Prepend](#prepend) 
* [Remove](#remove) 
* [RemoveFirst](#removefirst) 
* [Replace](#replace) 
* [ReplaceFirst](#replacefirst) 
* [Slice](#slice)
* [Split](#split)
* [Truncate](#truncate)
* [Truncatewords](#truncatewords)
* [Upcase](#upcase)

## Math Filters
Math filters allow you to apply mathematical tasks.

* [DividedBy](#divideby)
* [Minus](#minus) 
* [Plus](#plus) 
* [Times](#times)

## Additional Filters
General filters serve many different purposes including formatting, converting, and applying CSS classes.

* [DateOnly](#dateonly) 
* [FormatCurrency](#formatcurrency) 
* [FormatDate](#formatdate) 
* [FormatDateAndTime](#formatdateandtime) 
* [Limit](#limit) 
* [NextPage](#nxtpage) 
* [PageSize](#pagesize) 
* [PreviousPage](#previouspage) 

## Array Filters

<a name="join"></a>
### Join 
Combines the items in an array into a single string.
```
{{ product.Tags | Join: ", " }}
```
This will display all the tags assigned to a product and joing them with a comma.
Output: ``` Tag1, Tag2, Tag3```

### First <a id="first"></a>
Returns the first item of an array.
```
<!-- product.tags = "sale", "mens", "womens", "awesome" -->
{{ product.tags | First }}
```
Output: ```sale```

### Last <a id="last"></a>
Returns the last item of an array.
```
<!-- product.tags = "sale", "mens", "womens", "awesome" -->
{{ product.tags | Last }}
```
Output: ```awesome```

### Size <a id="size"></a>
Returns the number of characters in a string or the number of items in an array. 
```
{{ "This sale is great." | Size }}
```
Output: ```19```

### Sort <a id="sort"></a>
Sort elements of the array.
```
{% assign my_array = "zebra, octopus, giraffe, Sally Snake" %}
{{ my_array | Sort  }}
```
Output: ```Sally Snake, giraffe, octopus, zebra```

### StripHtml <a id="striphtml"></a>
Remove all HTML tags from a string
```
{{ "Have <em>you</em> seen my <strong>shoes</strong>?" | StripHtml }}
```
Output: ```Have you seen my shoes?```

### StripNewlines <a id="stripnewlines"></a>
Remove all newlines from the string

Product Sepecification: 2005, Hatchback,
 59.000 miles, Manual,
 1.6L, Diesel
```
{{ Product["Answer_SPECIFICATION"] | StripNewlines }}
```
Output: ```2005, Hatchback, 59.000 miles, Manual, 1.6L, Diesel```

## String Filters

### Append <a id="append"></a>
Add one sting to another
```
{{ Product.Description | Append: " (SALE!)" }}
```
Output: ```Awesome Shoes (SALE!)```

### Capitalize <a id="capitalize"></a>
Converts the first character of a string top uppercase.
```
{{ "my great title" | Capitalize }}
```
```capitalize``` only capitalizes the first character of the string, so later words are not affected. Output: ```My great title```

### Downcase <a id="downcase"></a>
Converts a string to lowercase
```
{{ "My Great TiTLe" | Downcase }}
```
Output: ```my great title```

### NewlineToBr <a id="newlinetobr"></a>
Adds <br /> tags in front of all newlines in input string.
Product Specification: 
2005, Hatchback, 
59.000 miles, 
Manual, 1.6L, Diesel
```
{{ Product["Answer_SPECIFICATION"] | NewlineToBr }}
```
Output: ```2005, Hatchback,<br />  59.000 miles, Manual,<br />  1.6L, Diesel```

### Prepend <a id="prepend"></a>
Prepend a string to another
```
{{ "Awesome Shoes" | Prepend: "(SALE!) " }}
```
Output: ```(SALE!) Awesome Shoes```

### Remove <a id="remove"></a>
Remove a substring.
```
{{ "These awesome shoes are really awesome" | Remove: "awesome" }}
```
Output: ```These Shoes are really```

### RemoveFirst <a id="removefirst"></a>
Remove the first occurrence of a substring.
```
{{ "These awesome shoes are really awesome" | Remove: "Awesome" }}
```
Output: ```These shoes are really awesome```

### Replace <a id="replace"></a>
Replace occurrences of a string with another.
```
{{ "These awesome shoes are really awesome" | Replace : "These", "My" }}
```
Output: ```My awesome shoes are really awesome```

### ReplaceFirst <a id="replacefirst"></a>
Replace the first occurence of a string with another.
```
{{ "These awesome shoes are really awesome" | ReplaceFirst : "awesome", "great" }}
```
Output: ```These great shoes are really awesome```

### Slice <a id="slice"></a>
Returns a part of a string, starting at the specified index.  A second parameter can be passed to specify the length of the string. If the second parameter is not specified a string of one character will be returned.  (Note: Strings are numbered starting from 0)
```
{{ "hello" | Slice: 0 }}
```
Output: ```h``````
```
{{ "hello" | Slice: 1 }}
```
Output: ```e```
```
{{ "hello" | Slice: 1, 3 }}
```
Output: ```ell```

If the passed index is negative, it is counted from the end of the string.
```
{{ "hello" | Slice: -3, 2  }}
```
Output: ```ll```

### Split <a id="split"></a>
Split an input string into an array of substrings separated by given pattern. 
```
{% "Hi, how are you today?" | Split: ' ' %}
```
Output:
```
Hi,
how
are
you
today?
```

### Truncate <a id="truncate"></a>
Truncates a string down to specific amount of characters.
```
{{ "Hi, how are you today?" | Truncate : 10 }}
```
Output: ```Hi, how ar...```

```Truncate``` takes an optional second parameter that specifies the sequence of characters to be appended to the truncated string. By default this is an ellipsis (...), but you can specify a different sequence.

The length of the second parameter counts against the number of characters specified by the first parameter. For example, if you want to truncate a string to exactly 10 characters, and use a 3-character ellipsis, use 13 for the first parameter of truncate, since the ellipsis counts as 3 characters.

```
{{ "Hi, how are you today?" | Truncate : 11, '?' }}
```
Output: ```Hi, how ar?```

### Truncatewords <a id="truncatewords"></a>
Truncates a string down to specific amount of words.
```
{{ "Hi, how are you today?" | TruncateWords : 1 }}
```
Output: ```Hi```

```Truncatewords``` takes an optional second parameter that specifies the sequence of characters to be appended to the truncated string. By default this is an ellipsis (…), but you can specify a different sequence.

```
{{ "Hi, how are you today?" | TruncateWords : 1 , '!'}}
```
Output: ```Hi!```

You can avoid showing trailing characters by passing a blank string as the second parameter:
```
{{ "Hi, how are you today?" | TruncateWords : 1 , ''}}
```
Output: ```Hi```

### Upcase <a id="upcase"></a>
Converts a string to uppercase
```
{{ "Hello" | Upcase }}
```
Output: ```HELLO```

## Math Filters

### DividedBy <a id="divideby"></a>
Division
```
{{ "40" | DividedBy: 20 }}
```
Output: ```2```

### Minus <a id="minus"></a>
Subtraction
```
{{ "40" | Minus: 20 }}
```
Output: ```20```

### Plus <a id="plus"></a>
Addition
```
{{ "40" | Minus: 20 }}
```
Output: ```20```

### Times <a id="times"></a>
Multiplication
```
{{ "40" | Times: 20 }}
```
Otuput: ```800```

## Additional Filters

### DateOnly <a id="dateonly"></a>
Filter DataTime object to display date only

transactionHeader.OrderDate: 02/04/2015 00:00:00
```
{{ transactionHeader.OrderDate | DateOnly }}
```
Output: ```02/04/2015```

### FormatCurrency <a id="formatcurrency"></a>
Formats price to the correct number of decimal places with the appropriate currency symbol
```
{{ 12.99 | FormatCurrency  : "EUR"}}
```
Output: ``` €12.99 ```

*__Could do with listing all formats__*

### FormatDate <a id="formatdate"></a>
Formats the date to the iso-8601 standard. The time will all be zero
```
{{response.DateAnswer : FormatDate}}
```
*__Could do with more information on this__*

### FormatDateAndTime <a id="formatdateandtime"></a>
Formats both the date and time to the iso-8601 standard
```
{{response.DateAnswer : FormatDateAndTime}}
```
*__Could do with more information on this__*

### Limit <a id="limit"></a>
Limit the number of loops returned
```
{% for post in node.Products | limit:5 %}   
```
Output: Limits the number of posts returned to 5

### NextPage <a id="nxtpage"></a>
Generates a Navigate Url for a Hierarchy Node that goes forward to a new page. The number of pages to go forward can be specified by the parameterer pageArgument. If this is not specified, the link will be for the next page.
```
{{ Navigation | NextPage }}
```
Output: This will take the user to the next page
```
{{ Navigation | NextPage:2 }}
```
Output: This will take the user to page 2
*__Could do with more information on this__*

### PageSize <a id="pagesize"></a>
A filter that can generate a navigate url to change the page size. The new page size to used is passed in the newPageSize parameter
```
{{ Navigation | PageSize:12 }}
```
*__Could do with more information on this__*

### PreviousPage <a id="previouspage"></a>
Generates a Navigate Url for a Hierarchy Node that goes back to a previous page. The number of pages to go back can be specified by the parameterer pageArgument. If this is not specified, the link will be for the previous page.
```
{{ Navigation | PreviousPage }}
```
Output: This will take the user to the previous page
```
{{ Navigation | PreviousPage:2 }}
```
Output: This will take the user to the previous page
*__Could do with more information on this__*

