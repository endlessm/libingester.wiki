# Converting 1.x ingester to a 2.x API

## Using new APIs to provide metadata ##

Assets now have setter functions for providing certain metadata.

### `set_as_static_page()`
_(Blog, News)_ Marks the page as a "static" page so that it will show up on the main menu of an app.

### `set_author(name: String)`
_(Blog)_ Pass in the name of the post author here. (The Blog article format currently only is designed to handle one author.) For the News article format, see `set_authors()`.

### `set_authors(names: String or Array of String)`
_(News)_ Pass an array of names of article authors. If `names` is a string instead of an array, it is assumed there is only one author. For the Blog article format, see `set_author()`.

### `set_date_published(date: Date or Date-constructible)`
_(Blog, News)_ Pass the date that the post or article was published. You can pass a `Date` object here. If it is not a `Date` object, then `new Date()` will be called on it, so you can also pass e.g. a timestamp.

### `set_section(tag: String)`
_(News)_ Pass in the ID string of a "set" (category, tag). This is not the human-readable string (though it's possible for the two to be identical); the human-readable name of the set is created later in the app builder.
(Compare `set_tags()` for the blog article format; news articles are usually in one section of the news site at a time. If it turns out we need more tags, we can also add a `set_tags()` method to the news article format.)

### `set_source(sourceName: String)`
_(News)_

### `set_synopsis(text: String)`
_(All)_ Sets the text that will be shown as the synopsis of a document. (The synopsis is often shown in the UI on "cards" if there is enough space.)

### `set_tags(tags: Array of String)`
_(Blog)_

### `set_thumbnail(img: ImageAsset)`
_(All)_ Sets an image asset to be the article's thumbnail. (An image asset is returned e.g. from `libingester.util.download_img()` or `libingester.util.download_image()`.)

## Converting to handle the nightly feed runner
Since a nightly feed runner will invoke these and some changes have been made in the API for ease-of-use, we need a few changes on each ingester:

### - `Hatch` default params
Adding default parameters to the `Hatch` constructor. The first one should allow us to have a properly-named directory when running locally and the second one is to allow libingester to parse any custom CLI arguments from the feed runner (like the target dir, if we need the tgz, etc) when it's running it with `npm start`:
```diff
 function main() {
-    const hatch = new libingester.Hatch();
+    const hatch = new libingester.Hatch('alodita', { argv: process.argv.slice(2) });
```
### - Using https libingester module URI in `package.json`
We can't use ssh in the nightly feed runner to resolve the libingester as a dependency so this needs to be switched to https in `package.json`:
```diff
   "dependencies": {
-    "libingester": "ssh://git@github.com:endlessm/libingester.git",
+    "libingester": "https://github.com/endlessm/libingester.git",
```

### - Adding `npm start` script target to `package.json`
This will be the target that the nightly feed runner will invoke to unify the ingester interfaces so it needs to be specified in `package.json`. the `--harmony_default_parameters` is so that the code can run with Nodejs v5:
```diff
     "license": "UNLICENSED",
+    "scripts": {
+        "start": "node --harmony_default_parameters index.js"
+    },
     "dependencies": {
```

## New API to support the new article formats

### `set_body(html: String or Cheerio object)`
_(Blog, News)_ Pass the body of the article here. Note that this will be rendered mostly unchanged, inside an `<article>` element. The ingester itself is responsible for cleaning up this HTML such that the stylesheet applies cleanly to it. Some hints to take into account:
- Figures should be inside `<figure>` elements, not paragraphs
- Figures with captions should also contain `<figcaption>` elements
- Quotes should be inside `<blockquote>` elements, properly formatted inside with `<p>` (and `<cite>` if applicable)
- Paragraphs should be in `<p>` elements, not denoted with `<br>` linebreaks

### `set_custom_scss(scss: String)`
_(Blog, News)_ Here is where to customize the stylesheet. Most customizations should be able to be accomplished just by tweaking some SCSS variables which the stylesheet exposes. Here is a list of the variables:
- `$primary-light-color`
- `$primary-dark-color`
- `$accent-light-color`
- `$accent-dark-color`
- `$background-light-color`
- `$background-dark-color`
- `$title-font`
- `$body-font`
- `$context-font`
- `$support-font`
The default stylesheet is included with `@import '_default';`. (Note that you can also leave out this import and start from a blank stylesheet to completely do your own thing.) If you are adding rules as well as customizing variables, make sure that the variables are specified _before_ the import, and the rules are specified `after` it.

### `set_lede(html: String or Cheerio object)`
_(News)_

### `set_main_image(FIXME)`
_(Blog)_

### `set_main_image(image: ImageAsset, caption: String or Cheerio object)`
_(News)_

### `set_main_image_caption(FIXME)`
_(Blog)_

### `set_read_more_text(text: String)`
_(Blog)_ 

## Example code changes to support the new article formats

### TODO
For the time being, here is example code for the news article format: https://github.com/endlessm/libingester/blob/master/examples/ars.js
