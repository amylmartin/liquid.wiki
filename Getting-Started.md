As well as allowing us to get data from our shop and displaying it in our templates, Liquid is also able to control exactly what is displayed in our templates using logic constructs and loops.

For example, we can choose to show a different snippet of HTML depending on whether or not the currently viewed product is in stock.

We are also able to use Liquid to output the same piece of code numerous times - for example a series of product images. Using loops allows us to output all the products associated with a product in a few lines of Liquid code.

## Liquid Basics

Now that you have a basic understanding of how Liquid works let's have a look at four key features and how they work in relation to theme development.

## Objects

Objects are used to tell Liquid where to show content on a page. Objects are identified by using curly brackets `{{` and `}}`.

``` 
{{ Product.Title }}
{{ Product.Description }} 
```

The above examples will pull the relevant data from our shop and output it in place of the Liquid placeholder. 

```{{ Product.Title }}``` would display the title of the product, for example 'Nikon Camera' and  ```{{ Product.Description }}``` will display the description of that product 'One of the best camera's around!'.

To summarise, Liquid output is very much like "find and replace". When rendering the template 3ex.net will go and find all instances of Liquid output tags and replace them with the relevant data from your store.

You'll also notice from these examples that Liquid uses the dot syntax for accessing data. The item preceding the dot is the variable, whereas the item after it is an attribute of that variable. For example our product variable above has both a title and description attribute.


## Logic Tags

Tags make up the programming logic that tells templates what to do. Tags are identified by curly braces and percent signs: `{%` and `%}`.

The markup used in tags does not produce any visible text. This means that you can assign variables and create conditions and loops without showing any of the Liquid logic on the page.

``` 
{% if user %}
  Hello
{% endif %} 
```

In the above example we are controlling the output by using a simple if statement. If the answer to our question (if statement) is true we render the words "Hello", if it's false we won't render anything.


Liquid logic tags allow us to control the flow of a template. For example we can highlight when a user is logged in. 

```
{% if SignInDetails.SignedIn %}
    Customer is signed in
{% else %}
  Customer is not signed in
{% endif %}
```

In the above example we are controlling what the output to our template is using a simple if, else, endif statement. In many ways if statements are like questions.

In the above example if the answer to our if statement question is true we render the words ```Customer is signed in```, if it's false our template carries on and outputs the text following our {% else %} clause - in this case ```Customer is not signed in```.

## Filters

Filters are used to modify the output of strings, numbers, variables, and objects. Their purpose is to manipulate the data in some way so that it's format changes. 

``` 
{{ product.Description | Append: " (SALE!)" }}
```

The above would output ` Nikon Camera (SALE!) `, without the filter the (SALE!) text would not be added.


### Operators

Operators are used within logic tags to determine what the output will be.  For example if you want to output specific data for a shirt you could use the following,  
```
{% if product.type == "Shirt" %}
  This is a shirt.
{% endif %}
```
In the above example we are saying if the product type is a shirt then output 'This is a Shirt'. If the statement is false then there won't be anything returned. 

Multiple operators can also be used,
```
{% if product.type == "Shirt" or product.type == "Shoes" %}
  This is a shirt or a shoe.
{% endif %}
```
You have access to a wide range of operators in Liquid, many of which you will find yourself using regularly:

```==``` equal
```!=``` not equal
```>``` greater than
```<``` less than
```>=``` bigger or equal
```<=``` less or equal
```or``` this or that
```and``` must be this and that
```contains``` includes the substring if used on a string, or element if used on an array

*__Maybe link to a page with a full list and [explanations](https://help.shopify.com/themes/liquid/basics/operators)__*

### Loops

Loops allow us to output the same piece of code a set number of times.
```
{% for Product in HierarchyNode.Products %}
    <h2>{{Product.Description}}</h2>
    <p>{{ Product.StandardOurPrice_VatInclusivePrice | Round:2  }}</p>
{% endfor %} 

```
This is an example of how we would display the products on a listing page, we are using a loop to output the product description and price of all products within a certain hierarchy. 

In the first line of the example above we are saying `for Product` to determine the current item in the loop. Each time we go round our loop `Product` will give us access to the data associated with each Product in turn.

The hierarchy level or category the product is in is defined by using the term ```HierarchyNode```. In the example above we are returning all the products within the current hierarchy level/category the user is on. If we were in the hierarchy level Shoes we would see all the shoes listed within that category. 

It doesn't matter that we don't know how many shoes are listed in the category, when we reach the end of the loop the next part of the template will be rendered.
```
    <h2>{{Product.Description}}</h2>
    <p>{{ Product.StandardOurPrice_VatInclusivePrice  }}</p>
```
This part of our code is part HTML and part Liquid.  Within the ```<h2>``` we are returning the description of the product. The second line will return the price of the product.

The final line of our example is our closing endfor statement. This effectively closes off any code that will be rendered within the loop.
