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

### if <a id="if"></a>
Executes a block of code if the result is true.
```
{% if product.Title == 'Awesome Shoes' %}
  You are buying some awesome shoes!
{% endif %}
```
Output: You are buying some awesome shoes!

### unless <a id="unless"></a>
Like if, but only executes a block of code if the result is false.
```
{% unless product.Title == 'Awesome Shoes' %}
  You are not buying awesome shoes.
{% endunless %}
```
Output: You are not buying awesome shoes.

This is the same as using the following if statement,
```
{% if product.Title != 'Awesome Shoes' %}
  You are not buying awesome shoes.
{% endif %}
```

### else/else if <a id="else/else"></a>
Executes a block of code if the result is true and another block of code if false.
```
{% if product.Title == 'Awesome Shoes' %}
  You're shipping internationally. Your order should arrive in 2–3 weeks.
{% elsif product.Title == 'Awesome T-Shirt' %}
  Your order should arrive in 3–4 days.
{% else %}
  You are not buying awesome shoes or t-shirts.
{% endif %}
```

### case/when <a id="case/when"></a>

### Multiple conditions (and/or) <a id="multiple"></a>
You can use `and/or` to include one or more conditions within your tags.  If you use both `and` and `or` the `and` operators will be evaluated first.

#### and
A condition with an `and` will only be true if both the left and the right side of the condition are true.


#### or
A condition with an `or` will be true if either the left or the right side of the condition is true.



## Iteration tags

### for <a id="for"></a>

### cycle <a id="cycle"></a>

### tablerow <a id="tablerow"></a>


## Theme tags

### comment <a id="comment"></a>
### include <a id="include"></a>
### schema <a id="schema"></a>
### section <a id="section"></a>

## Variable tags

### assign <a id="assign"></a>
### capture <a id="capture"></a>
### increment <a id="increment"></a>
### decrement <a id="decrement"></a>


