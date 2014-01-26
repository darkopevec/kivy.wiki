# Building Portable Package

## OSX

If you compile by default everything on Maverick (10.9), it will not work on previous OSX. Right now, the minimum to target is Lion (10.7). To be able to compile Python extension from 10.9 to 10.7, we need to be able to use `MACOSX_DEPLOYMENT_TARGET`, but by default, Python itself prevent it.

Instead of using and shipping a custom Python, we can hack the system one to remove this limitation. Go into `/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/distutils/`, and edit `spawn.py`. Search about `$MACOSX_DEPLOYMENT_TARGET mismatch`, and comment the message and the `raise DistutilsPlatformError` line. Save. Remove the `spawn.pyc` and `spawn.pyo`. Now Python will not bother anymore.

Install all the libs on the system with `brew`:

```
export MACOSX_DEPLOYMENT_TARGET=10.7
brew install sdl
brew install sdl_image
brew install sdl_ttf
```

Download Hg pygame, try to compile one time, edit the `Setup`, and uncomment the line about scrap.c. Scrap works, but pygame deactivate it because it try to compile with X11.

Install all the python deps needed (pygments for example). Compile Kivy with the same export.

Go into the `Kivy.app/Contents/Resources` and:

1. Copy the kivy directory into the current one
2. Remove all informations about .git, docs, examples, build
3. Copy all your `/usr/local/lib/` base libraries (`libSDL-1.2.0.dylib`, etc)
4. Execute `python build_lib_directory.py`
5. Check that CoreGraphics is not used at all anymore (`find . -type f -exec otool -L CoreGraphics {} \; | grep CoreGraphics`)
6. Ensure that our `kivy/graphics/transformations.so` doesn't reference `___sincos_stret`: `grep ___sincos_stret kivy/graphics/transformations.so`

Next, play with the `./script` file. Use `DYLD_PRINT_LIBRARIES=1 ./script /path/to/demo/main.py` and check that no `/usr/local` is used: everything should be self-contained, except the System frameworks.