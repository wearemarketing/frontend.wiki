# HTML
## General formatting
* Use soft-tabs with a four space indent.
* Use always semantic tags (&lt;ul&gt; over &lt;div&gt;). When possible, try to avoid extra divs.
```html
<!-- BAD -->
<div class="footer-link">
    <a href="#">This is a link</a>
</div>

<!-- GOOD -->
<a href="#" class="footer-link">This is a link</a>
```

## Comments
* Never leave comments in code. If you need to remove a chunk of code delete it, you always can recover it with GIT.
* One exception is when you need to describe a task to be completed by a backend. In that case highlight todos by using the keyword TODO only and append action items after a colon as in TODO: _action item._
```html
{# TODO: add dynamic url to link #}
```