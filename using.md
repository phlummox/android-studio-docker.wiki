## Using android-studio-docker

* Go to <https://gitpod.io/#https://github.com/phlummox/android-studio-docker>

  You should see it building the Docker container it needs to run:

  [[using_images/building-workspace-image.png]]

  May take a few minutes, if it hasn't been recently built prior.

* Eventually it should build, and you should see something like this:

  [[using_images/running-gitpod.svg]]

  This is Gitpod running [Theia][theia], a cloud-based IDE which borrows
  its design heavily from Microsoft's VS Code (and in fact, can even run VS Code
  extensions).

  [theia]: https://theia-ide.org/

* We won't be using it. (Though some of the menus are worth
  investigating -- they let you do things like, e.g., download files from
  the IDE workspace to your computer.)

* Instead, go to the pop up message that says "A service is available
  on port 6080", in the lower right corner, and click on "Open Browser".

  Gitpod is running a full X Window session and a VNC server,
  and makes this available via port 6080. (VNC users might 
  recognize port 5900 as being the usual server port for VNC --
  but the VNC server is running inside a docker container, and
  from *outside* the container, the server is accessible in port 6080.)

  When you click on the button, a new browser tab should open up, showing
  the desktop manager for this X Window session.

* Which is mostly black. The desktop manager being used is
  [OpenBox][openbox], which starts of with a fairly minimal desktop.

  But if you right-click, you should see a context menu with a
  "Terminal emulator" menu item -- click it to bring up an xterm
  window.

  [openbox]: http://openbox.org/wiki/Main_Page 

* In the terminal window, type "`android_studio`" and hit return,
  and Android Studio should start.

  <img src="using_images/studio-starting.png" width="60%"
    style="display: block; margin-left: auto; margin-right: auto;"
  > 



