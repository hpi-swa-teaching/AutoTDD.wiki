# Headless Image

**This page contains some ideas on how the project can be further developed, so that it enables the user to run the local tests in a second Squeak Image for speed improvement.** This are just some of the ideas that we have had, it does not mean, that this is how the project **must be further developed.**

## Current state of the project and current idea

Currently the core idea is to start a second headless Squeak image in which to start a server that would communicate with the main Squeak image (the one that the user uses). From the main image information about the tests that need to be run is being sent to the headless image through http requests, the tests are being run in the second image and the results are being sent back to the main image as a response.

Currently in `AutoTDD-Core` there is a class `ATDDTestingImage` which is responsible for opening a headless image and starting a server. This can happen by calling `ATDDTestintImage start`, this method opens a second image and starts a server on it. 

## Current problems

The `ATDDTestingImage` does not work on Windows, because of the following 2 problems:
- It cannot start headlessly, this is a problem with the Squeak VM, because this functionality is implemented and should be working, but it does not.
- The current implementation tries to open the working Image again in the second headless image, this does not work on windows, since Windows has tighter policies on locking working files. This can be solved by opening another image, so making a second image which has the sole purpose to be used by `ATDDTestingImage`

When closing the main image on Linux, this does not close the second one. Even though we are sending a sigterm to the headless image when closing the main image, linux somehow ignores this and does not close the headless image, as a result the server does not stop. This can be solved by actually sending a http request that closes the second image over the server.

It all works on MacOS

