# Carbon FAQ's

### Installation

**Q. Error: Local gulp not found**

**A.** Make sure you have run `npm install`. This will install all the dependencies located in the repositories `package.json` file. Gulp also needs to be installed globally. Running `npm install -g gulp` will make the gulp package available globally. For more information on installing packages locally and globally click [here](https://docs.npmjs.com/getting-started/installing-npm-packages-locally).

**Q. When running tests the following warning occurs: `ERROR: '(node) warning: possible EventEmitter memory leak detected. %d listeners added. Use emitter.setMaxListeners() to increase limit.', 11`**

**A.** Unmount the component in an `afterEach` using `instance.componentWillUnmount()`

