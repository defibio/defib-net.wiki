# Compiling the library
In order to get started with Heartbeat.NET (the defib.io .NET wrapper) you will have to compile the latest libraries yourself for the newest features in the library.

In order to do so you must install Visual Studio 2015 or newer, only Visual Studio 2015 has been tested. Mono is not supported at the moment of writing this wiki page.

The solution opens in the HeartbeatTest project by default, switch over to the HeartbeatDotNet project and make sure your build configuration is as follows:
![](http://image.prntscr.com/image/2a0d2bda13414c3fb1c58209c82954be.png)

If this is the case, right click on the project and select "Build".
![](http://image.prntscr.com/image/469b4945a2894b3c9535f8bd6c7ca24b.png)

Now you are all set to use the library, the compiled library should be located in the path were you cloned the repository under HeartbeatDotNet/bin/Release.

# Using the library in a project
In order to get started with the library, you must add a reference to your project.

It might be needed to ship the compiled library with your project if you intend to distribute it. It is however advised that you never ship heartbeat keys with your products.

In order to add a reference go to your project, select References and click Add Reference.
![](http://image.prntscr.com/image/78e7e52a802444d184d8e38fb9d93f02.png)

In my case I have already added the library to my references and it is already known by Visual Studio, however you may have to click "Browse" and select the library manually.
![](http://image.prntscr.com/image/dfab4f37c1e642a5a191576ea93c408b.png)

Now you are all set to use HeartbeatDotNet in your project! For a sample in C# you may check out the HeartbeatTest project, as it provides a working example.