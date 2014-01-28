# General

Setting up an IDE to use Kivy generally involves pointing it to the appropriate interpreter and possibly configuring some environment variables.

If you have installed Kivy as you default Python interpreter, you can often just point your IDE to this interpreter and it should work. If you are using the Windows portable package, you will need to add the following to your environment variables.

Replacing "C:\kivy" with your path to your kivy package
* GST_REGISTRY = c:\kivy\gstreamer\registry.bin
* GST_PLUGIN_PATH = c:\kivy\gstreamer\lib\gstreamer-0.10
* PATH = c:\kivy;c:\kivy\Python;c:\kivy\gstreamer\bin;c:\kivy\MinGW\bin;%PATH%
* PYTHONPATH = c:\kivy\kivy;%PYTHONPATH%

In order to get Kivy package auto-complete in the IDE, it is sometimes necessary to copy C:\kivy\kivy\kivy into C:\kivy\Python\Lib\site-packages or make an equivalent symlink/junction. We recommend the latter as it prevents duplication and makes this code easier to update/edit.

# Specific

* [[How to use Python Tools for Visual Studio to develop and run Kivy Applications|http://www.ocularsoftware.com/2013/11/how-to-use-python-tools-for-visual-studio-to-develop-and-run-kivy-applications/]]
* [[kivy-eclipse-and-pydev-also-pypy|http://stackoverflow.com/questions/9768489/kivy-eclipse-and-pydev-also-pypy]]
* [[How to Set up Wing IDE for Kivy on Windows|http://www.blog.pythonlibrary.org/2013/11/18/how-to-set-up-wing-ide-for-kivy-on-windows/]]