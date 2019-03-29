## Compile `esm` into Node

* Clone the Node repository
  ```shell
  git clone --depth=1 https://github.com/nodejs/node
  ```
* Perform the following code modifications _(see [commit](https://github.com/standard-things/node/commit/49a4cb2e21dc7a6ea4b28103eeccd2579ed2279c))_
  * Copy `esm.js` and `esm/` from [`esm`](https://www.npmjs.com/package/esm) to [`lib/internal/`](https://github.com/nodejs/node/tree/master/lib/internal)
  * Add file paths to `library_files` in `node.gyp`
    ```js
    'lib/internal/esm.js',
    'lib/internal/esm/loader.js',
    ```
  * Require `internal/esm` before loading `preloadModules` in `lib/internal/bootstrap/pre_execution.js`
    ```js
    require('internal/esm');
    ```
* Build Node in the repository _(with [Ninja](https://github.com/nodejs/node/blob/master/doc/guides/building-node-with-ninja.md))_
  ```shell
  ./configure --ninja && ninja -C out/Release
  ```
* Enjoy your Node build at `out/Release/node`

  ![](https://user-images.githubusercontent.com/4303/37317665-6a3f8124-2623-11e8-993f-447f8a2a53fa.gif)
