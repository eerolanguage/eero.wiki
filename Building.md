## Patching and building the Clang compiler with Eero support
The patches are for specific Clang releases (currently only tag RELEASE_29/final).

To build the patched compiler, please start at LLVM's  [Getting Started: Building and Running Clang](http://clang.llvm.org/get_started.html). However, please make sure to pull the sources from **tag RELEASE_29/final** for *both* llvm and clang, **not trunk**.

Next, to fetch the Eero patch, cd to your clang directory and run:

    svn co https://github.com/eerolanguage/eero/trunk/clang_RELEASE_29/trunk eero

From there, apply the patch by running:

    patch -p0 -i eero/eero-clang.patch

Now you can rebuild clang. You don’t need to rebuild all of llvm.

The patched compiler recognizes files with extension .ero as Eero source files.

Please keep in mind that this is currently **beta** software, so it is not recommended (yet!) for production use.