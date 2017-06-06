# Converting 1.x ingester to a 2.x API

## Using new APIs to provide metadata ##

Assets now have setter functions for providing certain metadata.

### `set_synopsis(text: String)`
Sets the text that will be shown as the synopsis of a document. (The synopsis is often shown in the UI on "cards" if there is enough space.)

### `set_thumbnail(img: ImageAsset)`
Sets an image asset to be the article's thumbnail. (An image asset is returned e.g. from `libingester.util.download_img()` or `libingester.util.download_image()`.)

### `set_as_static_page()`
Marks the page as a "static" page so that it will show up on the main menu of an app.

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

## Code changes needed to support the new article formats

### TODO
For the time being, here is example code for the news article format: https://github.com/endlessm/libingester/blob/master/examples/ars.js
