# Bootstrap

Bootstrap employs a handful of important global styles and setting that you’ll need to be aware of when using it

1. Bootstrap requires the use of the HTML5 doctype. Without it, you’ll see some funky incomplete styling.

2. Bootstrap is developed mobile first, a strategy in which we optimize code for mobile devices first and then scale up components as necessary using CSS media queries. To ensure proper rendering and touch zooming for all devices, add the responsive viewport meta tag to your `<head>`

    ```html
    <meta name=”viewport” content=”width=device-width, initial-scale=1, shrink-to-fit=no”>
    ```

3. Bootstrap also requires a containing element to wrap site contents.

- There are two container classes to choose from:

  • The `.container` class provides a responsive fixed width container

  • The `.container-fluid` class provides a full width container, spanning the entire width of the viewport

Add Bootstrap to any app by adding the following code to the top of your HTML:

```html
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
```

Make Images Mobile Responsive: class `img-responsive`

Center Text: class `text-center`

Button

- class `btn btn-default`as wide as the text that they contain.
- Additional class `btn-block` as wide as the page’s entire horizontal space
- Several pre-defined colors for button - using it instead of `btn-default`:
  - Class `btn-primary` is the main color you’ll use in your app.
  - Class `btn-info` is used to call attention to optional action that the user can take.
  - Class `btn-danger` is the button color you’ll use to notify users that the button performs a destructive action.

Several pre-defined colors – it can be used for button (btn), text, background (bg):

- .*-primary : #007bff
- .*-secondary : #6c757d
- .*-success : #28a745
- .*-danger : #dc3545
- .*-warning : #ffc107
- .*-info : #17a2b8
- .*-light : #f8f9fa
- .*-dark : #343a40

Include Font Awesome in any app by adding the following code to the top of your HTML:

```html
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.8.2/css/all.css" integrity="sha384-oS3vJWv+0UjzBfQzYUhtDYW+Pj2yciDJxpsK1OYPAYjqT085Qq/1cq5FLXAZQ7Ay" crossorigin="anonymous">
```

The `i` element was originally used to make other elements italic, but is now commonly used for icons. You can add the Font Awesome classes to the `i` element to turn it into an icon. The `span` element is also acceptable for use with icons.

Class `text-center` move a text to center of the page

Class `well` can create a visual sense of depth for columns