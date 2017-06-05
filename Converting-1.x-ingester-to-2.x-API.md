# Converting 1.x ingester to a 2.x API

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

## Code changes needed to support the new teplates

### TBD