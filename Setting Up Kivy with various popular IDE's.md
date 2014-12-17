# General

Setting up an IDE to use Kivy generally involves pointing it to the appropriate interpreter and possibly configuring some environment variables.

If you have installed Kivy as you default Python interpreter, you can often just point your IDE to this interpreter and it should work.


## Setting up PyCharm on Windows (New)

An alternative way of setting up PyCharm with the [pre-packaged Kivy Python interpreter](http://kivy.org/#download) involves configuring two different project interpreters once and then using them for Kivy projects. One is the bootstrapper, which will run the Kivy application and one is the project interpreter, which takes care of autocompletion etc. for the project.

 - Unpack the Kivy package into a folder.
 - [Create a symbolic link](http://www.howtogeek.com/howto/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/) for "kivy.bat" pointing to "python.bat" in the same directory (mklink python.bat kivy.bat).
 - Add 2 new Python interpreters in PyCharm.
  - Bootstrapper: Choose the earlier created "python.bat" from the Kivy package folder.
  - Project Interpreter: Choose the "python.exe" from the Python subdirectory in the Kivy package folder.
 - For the project interpreter click on the paths-tab and add the path to the "kivy" directory directly contained in the Kivy package folder.
 - Save all settings and ignore warnings about "Invalid output format". ([Screenshot](http://i.imgur.com/YGtQEfr.png))
 - Make sure that the project interpreter is set to our earlier created configuration.
 - Create a new run configuration and set the Python interpreter to our earlier created bootstrapper. ([Screenshot](http://i.imgur.com/NUaCkxh.png))
 - Simply run the configuration to execute your script. (Screenshot [1](http://i.imgur.com/uPjKxZw.png), [2](http://i.imgur.com/3cXnVqm.png))


## Setting up PyCharm on Windows (Old)

If you are using the Windows portable package, you will need to add the following to your environment variables.

Replacing "C:\kivy" with your path to your kivy package
* GST_REGISTRY = c:\kivy\gstreamer\registry.bin
* GST_PLUGIN_PATH = c:\kivy\gstreamer\lib\gstreamer-0.10
* PATH = c:\kivy;c:\kivy\Python;c:\kivy\gstreamer\bin;c:\kivy\MinGW\bin;%PATH%
* PYTHONPATH = c:\kivy\kivy\kivy;%PYTHONPATH%

In order to get Kivy package auto-complete in the IDE, it is sometimes necessary to copy C:\kivy\kivy\kivy into C:\kivy\Python\Lib\site-packages or make an equivalent symlink/junction. We recommend the latter as it prevents duplication and makes this code easier to update/edit.

## KV Lang Auto-completion and Highlighting

Xuton has kindly developed a file type extension that gives you full syntax highlighting and auto-completion for KV files.

To install:

* Download this file https://github.com/Zen-CODE/kivybits/blob/master/IDE/PyCharm_kv_completion.jar
* On Pycharm’s main menu, click "File"-> "Import" (or Import Settings)
* Select this file and PyCharm will present a dialog with filetypes ticked. Click OK.
* You are done. Restart PyCharm.

# Other IDE's

* [[How to use Python Tools for Visual Studio to develop and run Kivy Applications|http://www.ocularsoftware.com/2013/11/how-to-use-python-tools-for-visual-studio-to-develop-and-run-kivy-applications/]]
* [[kivy-eclipse-and-pydev-also-pypy|http://stackoverflow.com/questions/9768489/kivy-eclipse-and-pydev-also-pypy]]
* [[How to Set up Wing IDE for Kivy on Windows|http://www.blog.pythonlibrary.org/2013/11/18/how-to-set-up-wing-ide-for-kivy-on-windows/]]
* [[Kv language definition file for gedit|https://wiki.gnome.org/Projects/GtkSourceView/LanguageDefinitions?action=AttachFile&do=view&target=kv.lang]]