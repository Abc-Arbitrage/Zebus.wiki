This page will walk you through the necessary steps to have a Bus working between two applications.

## Creating the solution
First create two applications, along with their test projects, and add one Class Library per application to share Messages between apps (we use the convention `<Application>.Messages` but you can name it whatever you want).

Then add a reference to the `Zebus` package in your projects and a reference to `Protobuf-net` in your Messages projects.

<image here>

