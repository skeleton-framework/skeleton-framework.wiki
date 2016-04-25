Make your own Skeleton!

Clone the repo or grab a zip/tarball of the 
[latest release](https://github.com/skeleton-framework/skeleton-framework/releases). Unpack it if you need to (for `.zip` and `.tar.gz` archives), `cd` into the project directory, and `npm install`.

It comes with a prebuilt version in the `dist` directory, 
but if you have particular needs, you can use the included build process 
to reprocess the css files and create a custom version.

First, open `src/skeleton.css` and tweak the values in the `:root` selector.
```css
    :root {
      --total-columns: 12;
      --column-width: calc(100% / var(--total-columns));
      --max-width: 1200px;
      --gutter: 1rem;
    }
```
Messing with the `--max-width` and `--gutter` values should work just fine, 
though tweaking the `--total-columns` could produce unexpected results. 
If you try a 10 column layout and end up with 120% columns, document it and show us!

Future releases will allow for overriding the stock colors, too, but for now we're 
sticking with the basics.

The build command for production is (for now, though subject to change) `gulp dist`. 
This will run the css through various post-processors and spit out new versions of 
the `.css` and `.min.css` files in the `dist` directory.

Thereafter you can ship away!
