With a few limitations, Eero can be integrated with Xcode.

<hr />
***A new plugin architecture -- specifically tailored to Xcode 5 -- is currently in work, offering more functionality and much easier installation. Stay tuned!***
<hr />

The [Xcode 4+ plugin](https://github.com/eerolanguage/eero/tree/master/xcodesupport/Xcode4+) adds support for Eero's custom clang compiler, making it selectable in the project build settings. It assumes the compiler is installed at `/usr/local/eerolanguage/`. If you've installed it somewhere else, you can change it to a different location by modifying the ExecPath in file `Eero.xcspec`.

If you are building the eero clang compiler yourself (instead of using the [pre-built binaries](http://downloads.eerolanguage.org)), make sure to use the --prefix option when configuring the build. 

To install the plugin, simply copy the bundle to `~/Library/Application Support/Developer/Shared/Xcode/Plug-ins/`.

Once this is done, you can do builds and source-level debugging with eero source files for Mac and iOS applications (simulator and device).

### Syntax highlighter

The plugin does not enable syntax highlighting/coloring. You can add basic keyword-based highlighting (and code folding based on indentation levels) by running the [eero_colors_xcode.sh](https://github.com/eerolanguage/eero/tree/master/xcodesupport/Xcode4+/Colorizer) script (thanks to the Google Go project for [their script](http://golang.org/misc/xcode/4/go.xclangspec)). Before running it, make sure the desired installation of Xcode is selected for the system using OS X's [xcode-select](http://developer.apple.com/library/mac/#documentation/Darwin/Reference/ManPages/man1/xcode-select.1.html) command.

### Static analyzer

The plugin also doesn't automatically enable the static analyzer to recognize eero source code. However, this is easy to do using a script from the LLVM project. Start by downloading the binary files from their [Clang Static Analyzer](http://clang-analyzer.llvm.org) page. Then, follow the instructions on their [Running the analyzer within Xcode](http://clang-analyzer.llvm.org/xcode.html) page to point to your installed eero compiler &mdash; usually `/usr/local/eerolanguage/bin/clang`. As was the case with the colorizer, make sure the right Xcode version is selected using [xcode-select](http://developer.apple.com/library/mac/#documentation/Darwin/Reference/ManPages/man1/xcode-select.1.html).

```
$ sudo set-xcode-analyzer --use-checker-build=/usr/local/eerolanguage/bin/clang
```

Note that the eero version of the clang compiler is based on the latest open source clang builds, so using it for static analysis has the advantages (and disadvantages) described in the "Why try open source builds?" section of the page.

### Limitations

* Syntax coloring is limited to lexical (keyword-based) parsing. Semantic recognition of types, functions, etc., is not supported.
* Autocompletion is not fully supported. Xcode will autocomplete certain identifiers, but there isn't full recognition of classes and their methods.
* "Live issues" (on-the-fly compiling) is not currently supported.