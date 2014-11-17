Ensure you're in the theme folder for the project you want

### Find the Package you want

One of two ways:

1. `bower search {{package_name}}`

OR

2. Visit Bower's site, and search there: <http://bower.io/search/>


### Install the Package Into Your Project

The `-S`(capital S) flag will install _and add_ it to the dependency list in the bower.json file.

1. `bower install -S {{package_handle}}`

### Utilize it in Your Project

1. CSS/SCSS : Go to `assets/components/{{package_handle}}/` - .css / .scss paths and add to - **`assets/stylesheets/application.scss`**
1. JS : Go to `assets/components/{{package_handle}}/`  - .js path and add to - `gulp/config.js` in the vendor array towards the bottom.
1. Restart Gulp: in terminal -  `ctrl+c` - then `gulp`