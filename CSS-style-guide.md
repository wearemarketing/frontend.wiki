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