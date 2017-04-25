# HTML
## General formatting
* Keep your code readable and understandable. All code should look like a single person typed it.
* If in doubt when deciding upon a style use existing common patterns.
* Use soft-tabs with a four space indent.
* Avoid trailing slashes in self-closing elements. For example, `<br>`, `<hr>`, `<img>`, and `<input>`.
* Use always semantic tags (`<ul>` or `<header>` over `<div>`). When possible, avoid superfluous parent elements when writing HTML. See example: 
```twig
{# MEH #}
<div class="footer-link">
    <a href="#">This is a link</a>
</div>

{# GOOD #}
<a href="#" class="footer-link">This is a link</a>
```

## Comments
* Never leave comments in code. If you need to remove a chunk of code delete it, you can recover it later using GIT.
* One exception is when you need to describe a task to be completed by a backend. In that case highlight todos by using the keyword TODO only and append action items after a colon as in TODO: _action item._
```twig
{# TODO: add dynamic url to link #}
```

## Forms
* Lean towards radio or checkbox lists instead of select menus.