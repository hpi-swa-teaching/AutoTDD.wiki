This page contains some ideas on how the project can be further developed, so that it enables the user to run the local tests in a second Squeak Image for speed improvement (Parallelization). The main idea we had is based on a principle similar to how the [Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/) works.

## How it works

The main Squeak image which is visible to the user starts a second headless image. Within this second image a `WebServer` will be started that will allow communication between the two images.

Whenever code which is being observed by a [Watcher](https://github.com/hpi-swa-teaching/AutoTDD/wiki/2-Watcher-&-Runner) changes, the changes will be send to the second image via a `HttpRequest`. After receiving the changes within the second image the codebase contained within this image will be adapted to the changes and therefore trigger the tests to run. When the tests have finished the result can be send back via `HttpResponse` to the main image where they can be displayed as usual.

## Current state

Currently in `AutoTDD-Core` there is a class `ATDDTestingImage` which is responsible for opening a headless image and will additionally start a `WebServer` within the second image.

In order to do so, run `ATDDTestintImage start`.

## Compatibility Issues

<kbd>Windows</kbd>

The `ATDDTestingImage` does not work on Windows, because of the following 2 problems:

- Due to a bug in the [Squeak VM](https://wiki.squeak.org/squeak/1447) the image won't start headless, even though it should
- Windows has strict policies on locking working files, which will cause a permission issue when opening the second image. This can be solved by opening another image, so making a second image which has the sole purpose to be used by `ATDDTestingImage`

<kbd>Linux</kbd>

When closing the main image, we want the second image to close as well in order to avoid zombies. Therefore we are sending a `sigterm` to the second image which **should** close it. The second image does receive the `sigterm` but for some reason does not close it. We are guessing this is a bug within the [Squeak VM](https://wiki.squeak.org/squeak/1447) as well.

Maybe This can be solved by sending a `HttpRequest` that closes the second image through the `WebServer`.

<kbd>MacOS</kbd>

Believe it or not, everything works on MacOS...

![apple_it_just_works](https://user-images.githubusercontent.com/58258541/126907641-568c1902-9e98-4529-9fa2-15303dd94071.jpg)