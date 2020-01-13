Currently we are in the process of moving the creation of fake roots to be a Fyne Window per screen - rather than one Fyne Window that layouts contents per screen.

The design is as follows:
Fyne desktop provides a screens provider that is accessible to the UI.  The wm sets up the screens provider with relative information such as the number of screens, their size, and their scale.  The UI can then request that information and create root windows based off that information.  The WM can then request a RootForScreen() from the UI to determine which window the UI set up for the intention of being on which screen.  In this manner, the wm can then layout the windows accordingly using the screen information that it has.S

* When the desktop is created - the screens provider is initialized
* The UI then sets up root windows based on screen information such as scale
* A background is placed on every window
* The widget panel and app bar are placed on the window created for the primary screen
* The UI keeps a map of which window was created for which screen
* The UI provides an exported method RootForScreen to make this relationship accessible
* The WM receives configure requests for the root windows when they are shown
* The WM traverses it's screens calling RootForScreen() and comparing window titles to find out if the window provided to the configure request is a root window.
* If the WM determines it is a root window - it will layout the window according to the screen geometry and save a relationship between the x window id and the actual screen using a map
* The WM can then use it's map of window ids and screens to keep the layout accurate and avoid traverses to check for matches by knowing which ids are roots.

So the responsibilities of each package are:
* Screens Provider - Share information about screens with UI and WM
* UI - Create fyne windows for each screen according to size and scale
* WM - Layout root fyne windows according to position and size