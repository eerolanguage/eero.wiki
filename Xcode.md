With a few limitations, Eero can be integrated with Xcode.

The [Xcode 4+ plugin](https://github.com/eerolanguage/eero/tree/master/xcodesupport/Xcode4) adds support for Eero's custom clang compiler, making it selectable in the project build settings. It assumes the compiler is installed at `/usr/local/eerolanguage/`. If you've installed it somewhere else, you can change it to a different location by modifying the ExecPath in file `Eero 1.0.xcspec`.

If you are building the eero clang compiler yourself (instead of using the [pre-built binaries](http://downloads.eerolanguage.org)), make sure to use the --prefix option when configuring the build. 

To install the plugin, simply copy the bundle to `~/Library/Application Support/Developer/Shared/Xcode/Plug-ins/`.

Once this is done, you can do builds and source-level debugging with eero source files for Mac and iOS applications (simulator and device).

