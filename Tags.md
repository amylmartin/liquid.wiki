Liquid tags are the programming logic that tells templates what to do. Tags are wrapped in: ```{% %}``` characters.

* **Control flow tags**
Control flow tags create conditions that decide whether blocks of Liquid code get executed.
    * [if](#if)
    * [unless](#unless)
    * [else/elsif](#else/elseif)
    * [case/when](#case/when)
    * [Multiple conditions (and/or)](#multiple)
* **Iteration tags**
Iteration tags repeatedly run blocks of code.
    * [for](#for)
    * [cycle](#cycle)
    * [tablerow](#tablerow)
* **Theme tags**
    * [comment](#comment)
    * [include](#include)
    * [schema](#shcema)
    * [section](#section)
* **Variable tags**
    * [assign](#assign)
    * [capture](#capture)
    * [increment](#increment)
    * [decrement](#decrement)

## Control flow tags

<a name="if"></a>
### if 
Executes a block of code if the result is true.
```
{% if product.Title == 'Nikon Camera' %}
  This Nikon Camera is great!
{% endif %}
```
Output: This Nikon Camera is great!

<a name="unless"></a>
### unless 
Like if, but only executes a block of code if the result is false.
```
{% unless product.Title == 'Nikon Camera' %}
  You are not buying a Nikon Camera
{% endunless %}
```
Output: You are not buying awesome shoes.

This is the same as using the following if statement,
```
{% if product.Title != 'Nikon Camera' %}
  You are not buying a Nikon Camera.
{% endif %}
```

<a name="else/else"></a>
### else/else if 
Executes a block of code if the result is true and another block of code if false.
```
{% if product.Title == 'Nikon Camera' %}
  You're shipping internationally. Your order should arrive in 2–3 weeks.
{% elsif product.Title == 'Canon Camera' %}
  Your order should arrive in 3–4 days.
{% else %}
  You are not buying a Nikon or Canon Camera.
{% endif %}
```

<a name="case/when"></a>
### case/when 
Creates a switch statement to execute a particular block of code when a variable has a specified value. ```case``` initializes the switch statement, and ```when``` statements define the various conditions.

You can optionally add an else statement at the end of the case to provide code to execute if none of the conditions are met.
```
{% case shipping_method.title %}
  {% when 'International Shipping' %}
     You're shipping internationally. Your order should arrive in 2–3 weeks.
  {% when 'Domestic Shipping' %}
    Your order should arrive in 3–4 days.
  {% when 'Local Pick-Up' %}
    Your order will be ready for pick-up tomorrow.
  {% else %}
     Thank you for your order!
{% endcase %}
```

<a name="multiple"></a>
### Multiple conditions (and/or) 
You can use `and/or` to include one or more conditions within your tags.  If you use both `and` and `or` the `and` operators will be evaluated first.

#### and
A condition with an `and` will only be true if both the left and the right side of the condition are true.
``` 
{% if product.Title == 'Nikon Camera' and product.Description == 'This camera is great!' %}
  You are buying a great Nikon Camera!
{% endif %}
```
If both conditions are true you will get the following message, ``` You are buying a great Nikon Camera!``` 

#### or
A condition with an `or` will be true if either the left or the right side of the condition is true.
``` 
{% if product.Title contains 'SALE' or product.Description contains 'mycompany.com' %}
  Welcome! We're pleased to offer you a special discount of 15% on all products.
{% else %}
  Welcome to our store!
{% endif %}
``` 

## Iteration tags

<a name="for"></a>
### for 
```for``` or ```for loops``` repeatedly execute a block of code.
```
{% for product in HierarchyNode.Products %}
  {{ product.Title }}
{% endfor %}
```
The above will output all the product titles for every product within the hierarchy/category you are on.

#### else
You can use ```else``` within a ```for loop``` to output data if the loop doesn't contain anything.  For example if a hierarchy/category doesn't have any products.
```
{% for product in HierarchyNode.Products %}
  {{ product.Title }}
{% else %}
  The category is empty.
{% endfor %}
```

#### break
You can use ```break``` to stop the loop.
```
{% for i in (1..5) %}
  {% if i == 4 %}
    {% break %}
  {% else %}
    {{ i }}
  {% endif %}
{% endfor %}
```
Output: 1 2 3

#### continue
You can skip the current iteration by using the ```continue``` tag.
```
{% for i in (1..5) %}
  {% if i == 4 %}
    {% continue %}
  {% else %}
    {{ i }}
  {% endif %}
{% endfor %}
```
Output: 1 2 3  5

### for tag parameters

#### limit
Exits the for loop at a specific index.
```
<!-- numbers = [1,2,3,4,5] -->
{% for item in numbers limit:2 %}
    {{ item }}
{% endfor %}
```
Output: 1 2

#### offset
Starts the for loop at a specific index.
```
<!-- numbers = [1,2,3,4,5] -->
{% for item in numbers offset:2 %}
    {{ item }}
{% endfor %}
```
Output: 3 4 5 6

#### range
Defines a range of numbers to loop through. You can define the range using both literal and variable values.
```
{% for i in (3..5) %}
  {{ i }}
{% endfor %}
```
Output: 3 4 5
```
{% assign my_limit = 4 %}
{% for i in (1..my_limit) %}
    {{ i }}
{% endfor %}
```
Output: 1 2 3 4

#### reversed
Reverses the order of the loop.
```
<!-- if array = [1,2,3,4,5,6] -->
{% for item in array reversed %}
  {{ item }}
{% endfor %}
```
Output: 6 5 4 3 2 1

<a name="cycle"></a>
### cycle 
Loops through a group of strings and outputs them in the order that they were passed as parameters. Each time ```cycle``` is called, the next string that was passed as a parameter is output.

```cycle``` must be used within a for loop block. We can use ```cycle``` for:

* applying odd/even classes to rows in a table
* applying a unique class to the last product thumbnail in a row
* cycle tag parameters

cycle accepts a parameter called cycle group in cases where you need multiple cycle blocks in one template. If no name is supplied for the cycle group, then it is assumed that multiple calls with the same parameters are one group.

The example below shows why cycle groups are necessary when there are multiple instances of the cycle block.
``` html
<ul>
  {% for product in collections.collection-1.products %}
    <li{% cycle ' style="clear:both;"', '', '', ' class="last"' %}>
      <a href="{{ product.url | within: collection }}">
        <img src="{{ product.featured_image.src | img_url: '240x' }}" alt="{{ product.featured_image.alt }}" />
      </a>
    </li>
  {% endfor %}
</ul>

<ul>
  {% for product in collections.collection-2.products %}
    <li{% cycle ' style="clear:both;"', '', '', ' class="last"' %}>
      <a href="{{ product.url | within: collection }}">
        <img src="{{ product.featured_image.src | img_url: '240x' }}" alt="{{ product.featured_image.alt }}" />
      </a>
    </li>
  {% endfor %}
</ul>
```

In the example above, if the first collection only has two products, the second collection loop will continue the cycle where the first one left off. This will result in this undesired output:
``` html
<ul>
  <li style="clear:both"></li>
</ul>

<ul>
  <li></li>
  <li class="last"></li>
  <li style="clear:both"></li>
  <li></li>
</ul>
```
To avoid this, you can use a cycle group for each cycle block, as shown below:
``` html
<ul>
{% for product in collections.collection-1.products %}
  <li{% cycle 'group1': ' style="clear:both;"', '', '', ' class="last"' %}>
    <a href="{{ product.url | within: collection }}">
      <img src="{{ product.featured_image.src | img_url: '240x' }}" alt="{{ product.featured_image.alt }}" />
    </a>
  </li>
{% endfor %}
</ul>

<ul>
{% for product in collections.collection-2.products %}
  <li{% cycle 'group2': ' style="clear:both;"', '', '', ' class="last"' %}>
    <a href="{{ product.url | within: collection }}">
      <img src="{{ product.featured_image.src | img_url: '240x' }}" alt="{{ product.featured_image.alt }}" />
    </a>
  </li>
{% endfor %}
</ul>
```
With the code above, the two cycle blocks are independent of each other. The result is shown below:
``` html
<ul>
  <li style="clear:both"></li>
  <li></li>
</ul>
<!-- new cycle group starts! -->
<ul>
  <li style="clear:both"></li>
  <li></li>
  <li></li>
  <li class="last"></li>
</ul>
```

<a name="tablerow"></a>
### tablerow 
Generates rows for an HTML table. Must be wrapped in an opening <table> and closing </table> HTML tags. For a full list of attributes available within a tablerow loop, see tablerow (object).
``` html
<table>
  {% tablerow product in collection.products %}
    {{ product.title }}
  {% endtablerow %}
</table>
```
Output:
``` html
<table>
  <tr class="row1">
    <td class="col1">
      Cool Shirt
    </td>
    <td class="col2">
      Alien Poster
    </td>
    <td class="col3">
      Batman Poster
    </td>
    <td class="col4">
      Bullseye Shirt
    </td>
    <td class="col5">
      Another Classic Vinyl
    </td>
    <td class="col6">
      Awesome Jeans
    </td>
  </tr>
</table>
```

### tablerow tag parameters

#### cols
Defines how many columns the tables should have.
``` html
<table>
  {% tablerow product in collection.products cols:2 %}
    {{ product.title }}
  {% endtablerow %}
</table>
```
Output:
``` html 
<table>
  <tr class="row1">
    <td class="col1">
      Cool Shirt
    </td>
    <td class="col2">
      Alien Poster
    </td>
  </tr>
  <tr class="row2">
    <td class="col1">
      Batman Poster
    </td>
    <td class="col2">
      Bullseye Shirt
    </td>
  </tr>
  <tr class="row3">
    <td class="col1">
      Another Classic Vinyl
    </td>
    <td class="col2">
      Awesome Jeans
    </td>
  </tr>
</table>
```

#### limit
Exits the tablerow loop after a specific index.
```
{% tablerow product in collection.products cols:2 limit:3 %}
  {{ product.title }}
{% endtablerow %}
```

#### offset
Starts the tablerow loop at a specific index.
```
{% tablerow product in collection.products cols:2 offset:3 %}
  {{ product.title }}
{% endtablerow %}
```

#### range
Defines a range of numbers to loop through. The range can be defined by both literal and variable numbers.
``` html
<table>
  {% tablerow i in (3..5) %}
    {{ i }}
  {% endtablerow %}
</table>

{% assign num = 4 %}
<table>
  {% tablerow i in (1..num) %}
    {{ i }}
  {% endtablerow %}
</table>
```

## Theme tags

<a name="comment"></a>
### comment 
Allows you to leave un-rendered code inside a Liquid template. Any text within the opening and closing ```comment``` blocks will not be output, and any Liquid code within will not be executed.
```
This product is great {% comment %}, but expensive! {% endcomment %}.
```
Output: This product is great

<a name="include"></a>
### include 
Inserts a snippet from the snippets folder of a theme.
```
{% include 'my-snippet-file' %}
```
You don't need to add the .liquid extension just the name of your snippet you want to include. When you include a snippet, the code inside it will have access to the variables within its parent template.

#### Including multiple variables in a snippet
There are two ways to include multiple variables in a snippet. You can assign and include them on different lines, which creates them in the parent template:
```
{% assign my_variable = 'apples' %}
{% assign my_second_variable = 'oranges' %}
{% include 'snippet' %}
```
Or you can create variables on the same line where you include the snippet:
```
{% include 'snippet', my_variable: 'apples', my_other_variable: 'oranges' %}
```

### include tag parameters

#### with - need to look at this bit again!
The with parameter assigns a value to a variable inside a snippet that shares the same name as the snippet.

For example, if you have a snippet named color.liquid which contains the following:

color.liquid

color: '{{ color }}'
shape: '{{ shape }}'
Within theme.liquid, you can include the color.liquid snippet as follows:

```
{% assign shape = 'circle' %}
{% include 'color' %}
{% include 'color' with 'red' %}
{% include 'color' with 'blue' %}
{% assign shape = 'square' %}
{% include 'color' with 'red' %}
```
Output:
color: '' shape: 'circle'
color: 'red' shape: 'circle'
color: 'blue' shape: 'circle'
color: 'red' shape: 'square'

<a name="schema"></a>
### schema 
The schema tag is used in section files to define the settings and properties of that section.
```
{% schema %}
  {
    "name": "Header",
    "settings": [
      {
        "type": "image_picker",
        "id": "logo",
        "label": "Logo image"
      }
    ]
  }
{% endschema %}
```
The schema tags must contain valid JSON and cannot be nested inside another theme tag. You can read more about schema and section settings in the sections schema documentation.

<a name="section"></a>
### section 
Inserts a section from the sections folder of a theme.
```
{% section 'header' %}
```
Output:
``` html
<div id="shopify-section-header" class="shopify-section">
  <!-- content of sections/header.liquid -->
</div>
```
Including section files with the {% section %} tag will render a "static" section. To learn more about sections and how to include them in your theme, check out the documentation on theme sections.

## Variable tags

<a name="assign"></a>
### assign 
Creates a new named variable.
```
{% assign favorite_food = 'apples' %}
My favorite food is {{ favorite_food }}.
```
Output: My favorite food is apples.

assigned variables can be strings or booleans (true or false). Remember not to use quotation marks around the value if it is true or false:
```
{% assign first_time_visitor = true %}
{% if first_time_visitor == true %}
  Welcome to the site!
{% endif %}
```
Output: Welcome to the site!

<a name="capture"></a>
### capture 
Captures the string inside of the opening and closing tags and assigns it to a variable. Variables that you create using capture are stored as strings.

Using capture, you can create complex strings using other variables created with assign.
```
{% assign favorite_food = 'pizza' %}
{% assign age = 35 %}

{% capture about_me %}
I am {{ age }} and my favorite food is {{ favorite_food }}.
{% endcapture %}

{{ about_me }}
```
Output: I am 35 and my favorite food is pizza.

<a name="increment"></a>
### increment 
Creates a new number variable, and increases its value by 1 every time ```increment``` is called on the variable. The counter's initial value is 0.

Here, an increment counter is used to create a unique numbered class for each list item:
``` html 
<ul>
  <li class="item-{% increment counter %}">apples</li>
  <li class="item-{% increment counter %}">oranges</li>
  <li class="item-{% increment counter %}">peaches</li>
  <li class="item-{% increment counter %}">plums</li>
</ul>
```
Output:
``` html
<ul>
  <li class="item-0">apples</li>
  <li class="item-1">oranges</li>
  <li class="item-2">peaches</li>
  <li class="item-3">plums</li>
</ul>
```
Variables created using increment are separate from variables created using assign or capture.

In the example below, a variable named my_number is created using assign. The increment tag is then used several times on a variable with the same name. Note that the increment tag does not affect the value of my_number that was created through assign.

``` 
{% assign my_number = 10 %}
{% increment my_number %}
{% increment my_number %}
{% increment my_number %}
{{ my_number }}
```
Output:
0
1
2
10

<a name="decrement"></a>
### decrement 
Creates a new number variable, and decreases its value by 1 every time ```decrement``` is called on the variable. The counter's initial value is -1.
``` 
{% decrement variable %}
{% decrement variable %}
{% decrement variable %}
```
Output:
-1
-2
-3

Like increment, variables declared using decrement are independent from variables created using assign or capture.

