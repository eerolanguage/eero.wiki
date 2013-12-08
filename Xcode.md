With a few limitations, Eero can be integrated with __Xcode 5 on Mavericks__.

The [Eero Support for Xcode](http://downloads.eerolanguage.org/easy%20installer/) 
plugin supports building, source-level debugging, static analysis, syntax coloring, autocompletion, and basic jump-to-definition. All target types are supported, including OS X and iOS (simulator and device).

### Limitations

* Full indexing doesn't currently work, so syntax coloring is limited to lexical (keyword-based) parsing.
Semantic recognition of non-built-in types, functions, etc., is not supported yet.

* "Live issues" is not currently supported.

* Autocompletion and jump-to-definition within header files is not supported yet.

These features are under investigation, so please stay tuned. Or better yet, feel free to [contribute these
capabilities yourself!](https://github.com/eerolanguage/eero/tree/master/xcodesupport/Xcode5/Eero%20Xcode%20Plugin/Eero%20Xcode%20Plugin)


