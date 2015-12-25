***
### Install Development Dependencies

Skeleton Framework is developed with [node.js](https://nodejs.org), [gulp](http://gulpjs.com/), and [postcss](https://github.com/postcss/postcss).

Install gulp globally with `npm install --global gulp` for better error reporting in the console.

If you don't have permissions to install, or don't want a global install of gulp, use the included npm scripts to develop with.

In the project root folder run `npm install` to install the local dependencies.

***
### Development Tasks
| gulp task | npm script | description |
| ------------- | ------------- | ------------- |
| gulp  | npm start | Runs `gulp dev` and `gulp watch`, and serves the dev build at [localhost:3000](http://localhost:3000) with LiveReload enabled. |
| gulp dev | npm run dev | Creates a development build of Skeleton Framework. |
| gulp dist | npm run dist | Creates the production ready, minified and non-minified versions of Skeleton Framework. |

Set LiveReload true or false and configure the port the server runs on by editing these variables in `gulpfile.js`
```JavaScript
// Server Config
var server = {
  port: 3000,
  liveReload: true,
}
```

***
### Project Structure
```sh
skeletonframework
├── dev
│   ├── index.html
│   └── skeleton.css
├── dist
│   ├── skeleton.css
│   └── skeleton.min.css
├── src
│   ├── css
│   │   ├── _base.css
│   │   ├── _buttons.css
│   │   ├── _code.css
│   │   ├── _forms.css
│   │   ├── _grid.css
│   │   ├── _lists.css
│   │   ├── _spacing.css
│   │   ├── _tables.css
│   │   ├── _typography.css
│   │   └── _utils.css
│   ├── index.html
│   └── skeleton.css
├── bower.json
├── gulpfile.js
├── LICENSE
├── npm-debug.log
├── package.json
└── README.md

```
***