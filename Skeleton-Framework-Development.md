### Install Development Dependencies
Skeleton Framework is developed with [node.js](https://nodejs.org),
[gulp](http://gulpjs.com/),
and [postcss](https://github.com/postcss/postcss).

Install gulp globally. If you don't have permissions to install gulp globally,
you can use the included npm scripts to run gulp commands with the locally installed gulp.
`npm install --global gulp`

In the project root folder run `npm install` to install the local dependencies.

#### gulp tasks:
* `gulp` - Runs `gulp dev` and `gulp watch`, and serves the dev folder at [localhost:3000](http://localhost:3000)
* `gulp dev` - Creates a development build of Skeleton Framework.
* `gulp watch` - Watches the source files and runs `gulp dev` on file change.
* `gulp prod` - Creates the production ready, minified and non-minified versions of Skeleton Framework.

#### npm scripts:
* `npm start` - Same as `gulp`
* `npm run dev` - Same as `gulp dev`
* `npm run watch` - Same as `gulp watch`
* `npm run prod`  - Same as `gulp prod`

#### Turn on livereload
    RELOAD=true gulp

#### Serve it on a different port
    PORT=9001 gulp

#### Serve it on a different port 
    RELOAD=true PORT=9001 gulp

`gulp-connect` will then serve Skeleton Framework with `livereload` enabled, so go get a plugin for your browser if you want.

`livereload` will reload on changes to the contents `dev`, and `gulp` will rerun the build process on changes to `src`.

#### Project Structure

```
src
 |-test.html
 |-skeleton.css
 |-css
    |-base.css
    |-code.css
    |-grid.css
    |-root.css
    |-tables.css
    |-utils.css
    |-buttons.css
    |-forms.css
    |-lists.css
    |-spacing.css
    |-typography.css
images
 |-favicon.png
dist
 |-skeleton.css
 |-skeleton.min.css
dev
 |-test.html
 |-css
    |-skeleton.css
.editorconfig
.gitignore
gulpfile.js
LICENSE
package.json
README.md
```