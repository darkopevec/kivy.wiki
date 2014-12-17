# General

Setting up an IDE to use Kivy generally involves pointing it to the appropriate interpreter and possibly configuring some environment variables.

If you have installed Kivy as you default Python interpreter, you can often just point your IDE to this interpreter and it should work.

## Setting up Kivy with PyCharm 4 on Windows
 1. Go to where you placed the [Kivy for Windows package](http://kivy.org/docs/installation/installation-windows.html).
 1. Copy kivy.bat to python.bat
 1. Open your project in PyCharm
 1. File -> Settings -> Project -> Project Interpreter
 1. Click the settings symbol to the right of the project interpreter drop down
 1. Add local
 1. Select the python.bat you created earlier
 1. OK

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