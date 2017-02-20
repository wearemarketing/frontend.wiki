We use postCSS to transform our CSS into an optimized output thanks to multiple plugins. Thanks to this, we don't need preprocessors like SASS anymore.

The purpose is to be closer of the W3C specs, just removing all unnecessary plugins as time goes on and the functionalities are approved and used by browsers, so the postCSS configuration file will be in constant change..

### Configuration ###
All configuration (folder routes, browsers, etc..) must be set in `package.json` file and loaded into the `gulpfile.js`.

***

## Plugins ##
### [gulp-postcss](https://github.com/postcss/gulp-postcss) ###
The Gulp build of postcss


### [autoprefixer](https://github.com/postcss/autoprefixer) ###
A CSS rule parser using values from [caniuse.com](http://caniuse.com). 

    It's automatic. Gulp pipes it at the end of the process.


### [postcss-import](https://github.com/postcss/postcss-import)###
Imports css modules from root, mode_modules and other custom directories. Postcss-import will understand that it's a .css file if extension is omitted. 

    _Example importing a file in the same folder:_
    `@import "components/_all";`


### [postcss-custom-properties](https://github.com/postcss/postcss-custom-properties) ###
Transforms W3C CSS Custom properties syntax to more compatible CSS.

    _Example:_
    ```
    :root {
        --primary-color: #0099CC;
    }
    ```

    _And then:_

    ```
    div {
        color: var(--primary-color);
    }
    ```

### [postcss-apply](https://github.com/pascalduez/postcss-apply) ###
Enables custom properties sets references. It's like mixins but native, and more limited. You can't use variables inside it, but you can use media queries..

    _Example:_
    ```
    :root {
        --container {
            padding: 0 15px;
            margin: 0 auto;

            @media (min-width: 769px) {
                 width: 750px;
            }
        }
    }
    ```
    _Then:_

    ```
    .container {
        @apply --container;
    }
    ```

### [postcss-mixins](https://github.com/postcss/postcss-mixins) ### Just in case we need something more complex than an `@apply` set (like using vars inside it). 

    _Example:_
    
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

***