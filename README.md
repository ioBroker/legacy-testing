# legacy-tests

Legacy test modules for ioBroker

**This is a legacy repository. Please use the new test framework `@iobroker/testing` for new adapters**

## How to replace existing tests

1. add to package.json=>devDependencies: `"@iobroker/legacy-testing": "^2.0.0"`
2. Remove from package.json=>devDependencies: `chai`
3. Replace in `tests/testAdapter.js` the code `const setup  = require('./lib/setup');` with `const setup = require('@iobroker/legacy-testing');`
4. Replace whole file `tests/testPackageFiles.js` with `require('@iobroker/legacy-testing/tests/testPackageFiles');`

## Usage of the specific js-controller version

Set `process.env.JS_CONTROLLER_VERSION` to version e.g. `5.0.5-alpha.0-20230617-464b0fd6`

## Usage of the specific admin version

Set `process.env.ADMIN_VERSION` to version e.g. `7.6.0`. It is used for the GUI tests, where the admin is started.
If it is not set, the js-controller installs the version from the ioBroker repository (normally the latest one).
The variable is ignored if the admin itself is the adapter under test.

<!-- ### **WORK IN PROGRESS** -->
## Changelog
### **WORK IN PROGRESS**
-   (@GermanBluefox) Fixed: `installJsController()` runs `setup first` also after installing js-controller from npm, because js-controller 8 has no install script any more (js-controller#3673); the GUI tests waited forever

### 4.0.1 (2026-10-15)
-   (@GermanBluefox) Fixed `startController(callback)` and `startController(onObjectChange, onStateChange, callback)`: the callback was never called, so the test hung until its timeout (broken since 2.1.0)

### 4.0.0 (2026-10-03)
-   (@GermanBluefox) Updated `mocha` to 12.x. The 11.x line pulls in a `serialize-javascript` with a known advisory, and an adapter using this module could not resolve that on its own. Note that `mocha` 12 needs Node.js `^20.19.0 || >=22.12.0`
-   (@GermanBluefox) Breaking change: minimal Node.js version is now 22.19.0.

### 3.0.1 (2026-08-13)
-   (@krobipd) `guiHelper.startBrowser`: wait until the admin web server accepts connections before opening the page — on slow CI runners the admin instance reports `alive` before its web server listens, and the single page load failed with `ERR_CONNECTION_REFUSED`.

### 3.0.0 (2026-08-03)
-   (@GermanBluefox) Added `ADMIN_VERSION` environment variable to install a specific admin version
-   (@GermanBluefox) Removed `chai`. Use `node:assert` instead

### 2.1.2 (2026-07-12)
-   (@GermanBluefox) The module was rewritten in TypeScript. The sources live now in `src/` and are compiled to `build/`. The public API and import paths stayed the same.
-   (@GermanBluefox) If `JS_CONTROLLER_VERSION` is not set, js-controller `7.2.2` is installed on Node.js <= 20 and the `dev` build on newer Node.js versions.

### 2.0.2 (2025-01-21)
-   (@GermanBluefox) Packages were updated

### 2.0.1 (2024-11-07)
-   (bluefox) Added the step to upload of the admin files after installation

### 2.0.0 (2024-11-05)

-   (bluefox) Function names for GUI tests were changed: startIoBrokerAdmin => startIoBrokerAdapters, stopIoBrokerAdmin => stopIoBrokerAdapters

### 1.0.13 (2024-08-18)

-   (bluefox) Improved the GUI tests

### 1.0.12 (2024-04-27)

-   (bluefox) Allowed setting license into `common.licenseInformation.license`

### 1.0.11 (2024-04-14)

-   (bluefox) Added support for the once mode

### 1.0.10 (2024-04-10)

-   (bluefox) Added support for vis-2 testing

### 1.0.9 (2023-12-19)

-   (foxriver76) create folder on initialization

### 1.0.8 (2023-12-19)

-   (foxriver76) use hardcoded appName instead of inference with a heuristic approach

### 1.0.7 (2023-12-19)

-   (foxriver76) allow re-initialization after config change

### 1.0.6 (2023-12-19)

-   (foxriver76) allow specifying the `rootDir`

### 1.0.5 (2023-12-15)

-   (bluefox) Added support for vis-1 testing

### 1.0.4 (2023-12-15)

-   (bluefox) Allowed GUI tests for tab_m.html too

### 1.0.3 (2023-10-26)

-   (bluefox) Added helper files to test react admin GUI

### 1.0.1 (2023-10-16)

-   (bluefox) Made `common.title` not required

### 1.0.0 (2023-09-18)

-   (bluefox) Corrected error if systemConfig requested

### 0.3.7 (2023-07-07)

-   (bluefox) Allowed using the specific version of js-controller

### 0.3.6 (2023-05-08)

-   (bluefox) Added possibility to install additional adapters at start
-   (bluefox) Added setOfflineState/getOfflineState

### 0.1.1 (2022-12-22)

-   (bluefox) Extended testPackageFiles.js with checks

### 0.1.0 (2022-12-22)

-   (bluefox) Corrected testPackageFiles.js

### 0.0.4 (2022-11-21)

-   (bluefox) Added testPackageFiles.js

### 0.0.3 (2022-11-21)

-   (bluefox) initial release

## License

MIT License

Copyright (c) 2022-2026 bluefox <dogafox@gmail.com>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
