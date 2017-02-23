We use postCSS to transform our CSS into an optimized output thanks to multiple plugins. Thanks to this, we don't need preprocessors like SASS anymore.

The purpose is to be closer of the W3C specs, just removing all unnecessary plugins as time goes on and the functionalities are approved and used by browsers, so the postCSS configuration file will be in constant change..

## Configuration ##
All configuration (folder routes, browsers, etc..) must be set in `package.json` file and loaded into the `gulpfile.js`.

All plugins must be appended into a "processors" array:

```js
var plugin01 = require('postcss-plugin01'),
    plugin02 = require('postcss-plugin02');

var processors = [
    plugin01,
    plugin02({
        option: value
    })
];
```

So it can be called from a gulp task:

```js
gulp.task('css', function() {
return gulp.src(config.frontend + 'styles/*.css')
    .pipe(postcss(processors))
    .pipe(gulp.dest(config.webAssets + 'css/'));
})
```

## Plugins ##
### [gulp-postcss](https://github.com/postcss/gulp-postcss) ###
The Gulp build of postcss


### [autoprefixer](https://github.com/postcss/autoprefixer) ###
A CSS rule parser using values from [caniuse.com](http://caniuse.com). 
It's automatic. Gulp pipes it at the end of the process.


### [postcss-import](https://github.com/postcss/postcss-import)###
Imports css modules from root, mode_modules and other custom directories. Postcss-import will understand that it's a .css file if extension is omitted. 

```css
@import "components/_all";
```

### [postcss-custom-properties](https://github.com/postcss/postcss-custom-properties) ###
Transforms W3C CSS Custom properties syntax to more compatible CSS. 

```css
:root {
    --primary-color: #0099CC;
}

div {
    color: var(--primary-color);
}
```

### [postcss-apply](https://github.com/pascalduez/postcss-apply) ###
Enables custom properties sets references. It's like mixins but native, and more limited. You can't use variables inside it, but you can use media queries..

```css
:root {
    --container {
        padding: 0 15px;
        margin: 0 auto;

        @media (min-width: 769px) {
             width: 750px;
        }
    }
}

.container {
    @apply --container;
}
```


### [postcss-mixins](https://github.com/postcss/postcss-mixins) ###
Just in case we need something more complex than an `@apply` set (like using vars inside it). 

```css
@define-mixin icon $network, $color: blue {
    .icon.is-$(network) {
        color: $color;
        @mixin-content;
    }

    .icon.is-$(network):hover {
        color: white;
        background: $color;
    }
}

@mixin icon twitter {
    background: url(twt.png);
}

@mixin icon youtube, red {
    background: url(youtube.png);
}
```

### [postcss-nested](https://github.com/postcss/postcss-nested) ###
Unwraps nested rules like how Sass does it. `&` is always needed.  

```css
.div {
    color: yellow;

    &.is-red {
        color: red;
    }

    .container & {
        padding: 0 20px;
    }
}
```

Be careful about nesting selectors to universal selector, since if it hasn't any rule defined, it will be ignored.
So instead of 

```css
* {
    &:before,
    &:after {
        box-sizing: border-box;
    }
}
```

we must write

```css
*,
*:before,
*:after {
    box-sizing: border-box;
}
```

### [postcss-custom-media](https://github.com/postcss/postcss-custom-media) ###
Transforms W3C CSS Custom Media Queries to more compatible CSS.

```css
@custom-media --small-viewport (max-width: 30em);

@media (--small-viewport) {
   /* styles for small viewport */
}
```

### [postcss-minmax](https://github.com/postcss/postcss-media-minmax)
Writes simple, more intuitive media queries.

```css
@media screen and (480px < width <= 768px) {
    /* All media queries between 480px and 768px */
}
````

And mixed with postcss-custom-media plugin:

```css
@custom-media --only-tablet (480px < width <= 768px);

@media (--only-tablet) {
    /* All media queries between 480px and 768px */
}
```

### [postcss-for](https://github.com/antyakushev/postcss-for):
Enables for-loop syntax in CSS

```css
@for $i from 1 to 3 {
    .b-$i { width: $(i)px; }
}
```

### [postcss-color-function](https://github.com/postcss/postcss-color-function):
Transforms W3C CSS color function to more compatible CSS. List of color adjusts [here](https://github.com/postcss/postcss-color-function#list-of-color-adjuster).

```css
.div {
    color: color(red a(10%));
    background-color: color(red lightness(50%)); /* == color(red l(50%)); */
    border-color: color(hsla(125, 50%, 50%, .4) saturation(+ 10%) w(- 20%));
}
```
***