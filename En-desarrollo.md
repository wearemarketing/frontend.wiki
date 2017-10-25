# GLOBAL STYLES

### _Every line of code should appear to be written by a single person, no matter the number of contributors._

* Keep your code readable and understandable. All code should look like a single person typed it.
* If in doubt when deciding upon a style use existing common patterns.
* You found something that is not in our style guide? Discuss it with your colleagues and add it below so everybody can take advantage!

# HTML
## Syntax
* Use soft tabs with a four space indent. they're the only way to guarantee code renders the same in any environment. Don't mix spaces and tabs!
* Nested elements should be indented once (four spaces).
* Always use double quotes, never single quotes, on attributes.
* Avoid trailing slashes in self-closing elements. For example, `<br>`, `<hr>`, `<img>`, and `<input>`.
* Don’t omit optional closing tags (e.g. `</li>` or `</body>`).

```twig
<!DOCTYPE html>
<html>
    <head>
        <title>Page title</title>
    </head>
    <body>
        <img src="images/company-logo.png" alt="Company">
        <h1 class="hello-world">Hello, world!</h1>
    </body>
</html>
```

## Markup

* Strive to maintain HTML standards and semantics, but not at the expense of practicality. Use the least amount of markup with the fewest intricacies whenever possible.
* Use always semantic tags (`<ul>` or `<header>` over `<div>`). 
* When possible, avoid superfluous parent elements when writing HTML. See example: 

```twig
{# MEH #}
<div class="footer-link">
    <a href="#">This is a link</a>
</div>

{# GOOD #}
<a href="#" class="footer-link">This is a link</a>
```

## Attribute order

HTML attributes should come in this particular order for easier reading of code.

* class
* id, name
* data-*
* src, for, type, href, value
* title, alt
* role, aria-*

Classes make for great reusable components, so they come first. Ids are more specific and should be used sparingly (e.g., for in-page bookmarks), so they come second.


## Comments
* Never leave comments in code. If you need to remove a chunk of code delete it, you can recover it later using GIT.
* One exception is when you need to describe a task to be completed by a backend. In that case highlight todos by using the keyword TODO only and append action items after a colon as in `TODO: action item`.
```twig
{# TODO: add dynamic url to link #}
```

## Forms
* Lean towards radio or checkbox lists instead of select menus.
* Use labels, not placeholders.
* Create semantic forms: `fieldset` and `legend` are your friends :)

# CSS
## Format
* Use soft-tabs with a four space indent.
* Put spaces after `:` in property declarations.
* Put spaces before `{` in rule declarations.
* Put line breaks between rulesets.
* When grouping selectors, keep individual selectors to a single line.
* Place closing braces of declaration blocks on a new line.
* Each declaration should appear on its own line for more accurate error reporting.
* Add an empty line at the end of the file.
* Use one level of indentation for each declaration.
Example:

```CSS
.camper-item,
.camper-offer {
    display: flex;
    flex-flow: row wrap;
    background: #fff;
}

.camper-item--header {
    padding: 20px 0;
    border-bottom: 2px solid red;
}
```

## Formatting
* Use hex color codes `#000` unless using `rgba()` in raw CSS (SCSS’ rgba() function is overloaded to accept hex colors as a param, e.g., rgba(#000, .5)).
* Use `//` for comment blocks (instead of `/* */`).
* Where allowed, avoid units for zero values, example: `margin: 0;` instead of `margin: 0px;`.
* Use shorthand declarations to instances where you must explicitly set all the available values.
* Avoid unnecessary zeros in decimal values, example: `opacity: .1;` instead of `opacity: 0.10;`.
* The line-height property does not have units, we set it as a relative value, example: `line-height: 1.25;` instead of `line-height: 32px;`.