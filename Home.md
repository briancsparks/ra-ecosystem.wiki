# Welcome to the ra-ecosystem wiki!

## Claudia and mono-repo

The strategy is to change all the `package.json` files, so that any dependency on a local
package within the monorepo is temporarily changed to a `file:` npm dependency.

```json
  "dependencies": {
    "aws-sdk": "^2.382.0",
    "run-anywhere": "file:../../packages/run-anywhere",
    "sg-argv": "file:../../packages/sg-argv",
    "superb": "^3.0.0"
  }
```

## Commands

### Finding the `package.json` files to change

* Open `lerna.json` or the root-level `package.json` and read the `workspaces` array, it has
  a list of globs of where to find all `package.json` files that are being managed.
* Use `glob` (not `node-glob`) to find the `package.json` files

```js
const glob = require('glob');

const workspace = 'packages/*';    /* would be read from workspaces array for real */

glob.sync(`${workspace}/package.json`);   /* returns array of package.json file names */
```

* From this list, build up the npm name of each package (read `name` out of `package.json`)

### Find where the local copy is

In the JSON example above, `sg-argv` is a dependency. Find that string:

* Use `resolve-pkg` to figure it out

from the monorepo root:

```js
const rp = require('resolve-pkg');

rp('sg-argv', {cwd: 'packages/quick-net'});    /* file:../../packages/sg-argv */
```

So, for each `package.json`, for each `dependency`, if the dep is something
in the list of managed packages you saved above, replace the entry in `dependencies`
with the result from `resolve-pkg`.

### Fixup the `package.json` files

Require all the `package.json` files to accomplish the above; then write them back out.
You will have to revert them with `git` later.

### Run Claudia

From the monorepo root, use `claudia pack`. `--source` would be whichever package you
are packing. The rest of the options seem obvious.

```sh
claudia pack --source packages/run-anywhere/ --output ../run-anywhere-z.zip --force
```


