# Getting started

libcontainer's `bridge` module has been designed to abstract the complexities of virtualisation and container management away, leaving a simple and easy to understand interface which you can consume. This guide will walk you through the Javascript interface exposed by `bridge`.

> [!IMPORTANT]  
> This guide assumes you are in the **root** directory of FNCS (the one with the `justfile`). Please `cd` into that directory before proceeding.

To get started you'll first need to build libcontainer. Please refer to the [libcontainer README](https://github.com/yousefabukar/prototype-design/blob/main/libcontainer/README.md) for more information.

Once libcontainer has been successfully built, you must then start the `daemon` process. This process must be run as root. The `daemon` executable can be round in the `libcontainer/build/artefact` directory. If the `daemon` process is not running, libcontainer will throw a runtime error.

If everything is working, you can then go ahead and import libcontainer from Node, like so:

```javascript
const { ContainerEngine, ContainerImage } = require('./libcontainer/build');
```

# Handling a container image

## Loading an image
Your container image must be packaged as a tar **without compression**. This is for performance reasons.

> [!NOTE]
> If you are unsure about the format of the libcontainer container image, please see the ['Creating an image' Wiki page](https://github.com/yousefabukar/prototype-design/wiki/libcontainer:-Creating-an-image).

With the path of the container image, you can go ahead and load an image like so:

```javascript
const myImage = new ContainerImage("/path/to/image.tar");
```

## Extracting the image
You must extract the image in order to be able to verify it and run tests with it. You can do this with the `ContainerImage.extract()` function, which will return a promise:
```javascript
await myImage.extract();
```
> [!CAUTION]
> You **must** extract the image and wait for it to finish extracting before continuing. Since compression is not allowed in container images, this won't take long. Failure to do this **will** result in a runtime error.

## Verifying an image
You should use the `ContainerImage.verify()` function to verify a container image is valid before proceeding. This function will return a promise with either `true` (valid) or `false` (invalid).

```javascript
let isValid = await myImage.verify();
if (isValid) {
    // Continue
} else {
    // Throw an error
}
```

> [!WARNING]
> You should always verify your container image before engine execution, and halt if it is invalid. Failure to do so may result in a runtime error at any point during execution, which you will need to handle.

# Executing tests on the container engine

## Getting started
To begin, you must supply CPU and memory limits to the container engine. The `ContainerEngine` constructor will take three arguments: the `options` object, the container image handle, and the path to the submission; for example:

```javascript
const options = {
    cpus: 4, // Number of CPU cores allowed by submission
    mem: 256000000, // Maximum memory allowed to be allocated (in bytes)
}

const engineInstance = new ContainerEngine(options, myImage, "/path/to/submission");
```

## Running tests
To start running the tests in the background, you can use the `ContainerEngine.init()` function to connect to the `daemon` process. This will begin running the tests on the `daemon` process. This will also return a promise:

```javascript
await engineInstance.init(); // Starts the test in the background
```

> [!NOTE]
> This function will hold while connecting to `daemon` process, but will then immediately resolve while the test is running in the background. Therefore, you should always await this function to completion.

## Getting results

### Waiting for standard output
To get the test results, you must first wait for the test to complete. You can do this with the `ContainerEngine.waitForOutput()` function. This will return a promise that will resolve once the test has completed. This promise will resolve to the standard output of the test script, which you should handle; for example:

```javascript
let stdout = await engineInstance.waitForOutput(); // Wait for the test to complete and get the standard output
showMessage("Got the following output from the test: " + stdout);
```

> [!WARNING]
> You **must** wait for this function to resolve before getting the test result. Failure to do so may result in a runtime error, as the tests may not have yet completed.

> [!TIP]
> While the `ContainerEngine.init()` function should be run sequentially, you may use functions such as `Promise.all` on the `ContainerEngine.waitForOutput()` to concurrently await several tests, allowing you to run multiple tests in the background.

### Getting the test results
Finally, to get the actual test results, you can simply use the `ContainerEngine.getResults()` function to read them from the container image. This function will return a promise that will resolve to an array `TestOutput` objects, which is defined as:

```typescript
export interface TestOutput {
    passed: boolean;
    weight: number;
}
```

For example:
```javascript
let results = await engineInstance.getResults();
for (let i = 0; i < results.length; i++) {
    setPassed(i, results[i].passed);
    setWeight(i, results[i].weight);
}
```

> [!NOTE]
> It it up to you to manage the `passed` and `weight` keys. For example, you could add all the weights up and present each test as a percentage.

# Cleanup

You should use the `ContainerImage.cleanup()` and `ContainerEngine.cleanup()` functions to clean the container images once you are done. Both functions will return a promise:

```javascript
await engineInstance.cleanup();
await myImage.cleanup();
```

> [!IMPORTANT]
> It is up to you to call these functions once you are done. Failure to do so will leave extracted image rootfs files in your `/tmp` directory, which may or may not be cleaned up by the operating system.

> [!WARNING]
> If you are still spawning engine instances, do not call `ContainerImage.cleanup()` until you are done. Creating a new `ContainerEngine` with an image that has been cleaned will cause a runtime error.

# Complete end-to-end example
```javascript
const { ContainerEngine, ContainerImage } = require('./libcontainer/build');

async function runTests(imagePath, submissionsList) {
    const image = new ContainerImage(imagePath);
    await image.extract();

    let isImageOk = await image.verify();
    if (!isImageOk) {
        server.showError("Your image isn't valid"); // Show an error to the user
        return;
    }

    const options = {
        cpus: 4,
        mem: 256000000,
    }; // Get these from the user (i.e. via form upload)

    let enginePromises = [];
    for (const submission of submissionsList) {
        const engineInstance = new ContainerEngine(options, image, submission.path);
        await engineInstance.init(); // Make sure you sequentially initialise each engine!
        enginePromises.push(engineInstance); // We're storing our engine for later
    }

    // Here, we're running ContainerEngine.waitForOutput() concurrently, allowing us to run multiple tests in parallel
    // We're now waiting for all of the tests to complete and return their respective standard outputs
    let stdouts = await Promise.all(enginePromises.map(engine => engine.waitForOutput()));

    for (let i = 0; i < enginePromises.length; i++) {
        const engine = enginePromises[i]; // Now we can get our engine back
        
        server.showDialogueBox("Here's the test output: " + stdouts[i]); // Do something with the the standard output

        let testResults = await engine.getResults();
        for (result of testResults) {
            server.setResult(result.passed, result.weight); // You can handle these results has you please
        }

        await engine.cleanup(); // Make sure clean up after yourself!
    }

    await image.cleanup(); // Clean the image up at the end
}
```