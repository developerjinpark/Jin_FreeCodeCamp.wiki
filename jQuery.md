# jQuery

## Disable an Element Using jQuery

You can also change the non-CSS properties of HTML elements with jQuery. For example, you can disable buttons.

When you disable a button, it will become grayed-out and can no longer be clicked.

jQuery has a function called `.prop()` that allows you to adjust the properties of elements.

Here's how you would disable all buttons:

```javascript
$("button").prop("disabled", true);
```

## Change Text Inside an Element Using jQuery

Using jQuery, you can change the text between the start and end tags of an element. You can even change HTML markup.

jQuery has a function called `.html()` that lets you add HTML tags and text within an element. Any content previously within the element will be completely replaced with the content you provide using this function.

Here's how you would rewrite and emphasize the text of our heading:

```javascript
$("h3").html("<em>jQuery Playground</em>");
```

jQuery also has a similar function called `.text()` that only alters text without adding tags. In other words, this function will not evaluate any HTML tags passed to it, but will instead treat it as the text you want to replace the existing content with.

**Note** that while the `<i>` tag has traditionally been used to emphasize text, it has since been coopted for use as a tag for icons. The `<em>` tag is now widely accepted as the tag for emphasis. 

## Clone an Element Using jQuery

In addition to moving elements, you can also copy them from one place to another.

jQuery has a function called `clone()` that makes a copy of an element.

For example, if we wanted to copy `target2` from our `left-well` to our `right-well`, we would use:

```javascript
$("#target2").clone().appendTo("#right-well");
```

Did you notice this involves sticking two jQuery functions together? This is called function `chaining` and it's a convenient way to get things done with jQuery.

## Target Elements Using jQuery

jQuery uses CSS Selectors to target elements. The `target:nth-child(n)` CSS selector allows you to select all the nth elements with the target class or element type.

Here's how you would give the third element in each well the bounce class:

```javascript
$(".target:nth-child(3)").addClass("animated bounce");
// if the third element which “target” classes are in is “target” class it will bounce
```

To add a class to a specific child (in this case a second child) of `.well` is:

```javascript
$(".well :nth-child(2)").addClass("animated bounce");
```

You can also target elements based on their positions using `:odd` or `:even` selectors.

**Note** that jQuery is `zero-indexed` which means the first element in a selection has a position of 0. This can be a little confusing as, counter-intuitively, :odd selects the second element (position 1), fourth element (position 3), and so on.

Here's how you would target all the odd elements with class target and give them classes:

```javascript
$(".target:odd").addClass("animated shake");
```

Example:

```html
<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");  
    // change font-color that id is target1 to red
    $("#target1").prop("disabled", true);  
    // disable the element that id is target1
    $("#target4").remove();  
    // remove the element that id is target4
    $("#target2").appendTo("#right-well");  
    // append target2 element to child of right-well
    $("#target5").clone().appendTo("#left-well");  
    // copy target5 and append to the child of left-well
    $("#target1").parent().css("background-color", "red");  
    // change bg-color of parent of target1
    $("#right-well").children().css("color", "orange");  
    // change font-color of children of right-well
    $(".target:nth-child(2)").addClass("animated bounce");
    // add class to the second element where target classes are if the element is target class
    $(".target:even").addClass("animated shake");
    // add class to even target class; first, third and fifth target class because of zero-indexed
    $("body").addClass("animated hinge");
    //modify the entire page
  });
</script>
<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>
```