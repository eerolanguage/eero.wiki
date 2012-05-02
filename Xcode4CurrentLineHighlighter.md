
###_NOTE!_
_**If you're just looking for a current line highlighter for Xcode, please go to <a href="https://github.com/davekeck/Xcode-4-Fixins">Xcode-4-Fixins</a>. There you'll find a current version of this code, in plugin form, as well as more useful plugins.**_
<br />
## Current line highlighting for Xcode 4
This example dynamic library provides current line highlighting for Xcode 4. In other words, the entire line of the insertion point (text cursor) has a special background color, chosen by the user. This makes visually tracking the current insertion point easier; many editors have this feature. Xcode 4 does not currently officially support any type of end-user-defined plugins <sup>[1](#footnote1)</sup>, so the DYLD_INSERT_LIBRARIES environment variable is used. This environment variable allows arbitrary dynamic libraries to be preloaded for any executables run where it is defined. See the manpage for *dyld* for more information.

The source for two versions of the library, one written in Eero, the other in Objective-C, is in the [Eero source repository](https://github.com/eerolanguage/eero/tree/master/examples/Xcode4CurrentLineHighlighter).

To build the Eero version (using the Eero patched version of clang, of course):

    $  clang -Wall -O0 -g -fobjc-gc -dynamiclib -o CurrentLineHighlighter.dylib XCodeCurrentLineHighlighter.ero -framework Cocoa

To build the Objective-C version, you can use either clang or gcc, and use either the Xcode project or the command line:

    $  clang -Wall -O0 -g -fobjc-gc -dynamiclib -o CurrentLineHighlighter.dylib XCodeCurrentLineHighlighter.m -framework Cocoa

or

    $  gcc -Wall -O0 -g -fobjc-gc -dynamiclib -o CurrentLineHighlighter.dylib XCodeCurrentLineHighlighter.m -framework Cocoa

Once built, the library can run with Xcode either from the command line (not very convenient), or as a regular part of Xcode's lauching by following a couple short steps.

To simply run Xcode 4 with the library from the command line:

    $  DYLD_INSERT_LIBRARIES=/PATH/TO/CurrentLineHighlighter.dylib open /PATH/TO/Xcode.app

To make the library load along with Xcode 4 each time it is launched, copy CurrentLineHighlighter.dylib to a directory of your choice, and perform the following commands. Make sure to use the appropriate locations of your Xcode 4 application and the highlighter library. Also make sure Xcode is not running while issuing these commands. They do not need to be run as root unless some of these files are in system directories (not normally the case).

    $  defaults write /PATH/TO/Xcode.app/Contents/Info LSEnvironment -dict DYLD_INSERT_LIBRARIES /PATH/TO/CurrentLineHighlighter.dylib

    $  /System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -v -f /PATH/TO/Xcode.app

Once Xcode is launched, open a source editor window. In the "Editor" menu (main app menu), there should now be a new item called "Current Line Highlight Color...". Use it to select the highlight color, and you should see the current line highlighting in your editor immediately. If the menu item does not show up, try selecting a different Xcode view (such as the plist editor or a target view), and then go back to the source editor view and check again. The highlight color is saved as part of your Xcode settings and will be present whenever you launch Xcode and edit a source file.

**NOTE:**

* This is only example code and not intended to be production quality, so please use at your own risk.
Only tested with Xcode 4.0.2 on Snow Leopard.
* No binary version of this library will be provided on this site. This type of dynamic library preloading can be a security risk if you don't know what you are loading, so only source code is being made available here.

<a name="footnote1"></a><sup>1</sup> While there isn't *official* third-party plugin support, see [this](https://github.com/0xced/CLITool-InfoPlist) for an example of how to do it, including for Xcode 4. Thanks to [Cédric Luthi](http://0xced.blogspot.com/).

