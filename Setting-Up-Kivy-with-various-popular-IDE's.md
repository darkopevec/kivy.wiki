
# General

Setting up an IDE to use Kivy generally involves pointing it to the appropriate interpreter and possibly configuring some environment variables.

If you have installed Kivy as you default Python interpreter, you can often just point your IDE to this interpreter and it should work.

# List of Content

 * [Setting up Kivy with PyCharm on Windows](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-with-pycharm-on-windows)
 * [Setting up Kivy with PyCharm on OSX](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-with-pycharm-on-osx)
 * [KV Lang Auto-completion and Highlighting](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#kv-lang-auto-completion-and-highlighting)
 * [Other IDE's](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#other-ides)

## Setting up Kivy with PyCharm on Windows
Since Kivy now installs into your normal Python interpreter, installation on Window is really straightforward.
 1. Install [Kivy for Windows](http://kivy.org/docs/installation/installation-windows.html).
 1. Open your project in PyCharm

That's normally all that is required. If you have multiple Python interpreters, you may need to select the one that you installed Kivy into.
 1. File -> Settings -> Project -> Project Interpreter
 1. Click the settings symbol to the right of the project interpreter drop down and select the appropriate interpreter.

That's it. Enjoy Kivy.

## Setting up Kivy with Pycharm on OSX

We recommend installing and using [homebrew](http://brew.sh) to installation Kivy. This is done using the Terminal on your Mac. The instructions here should be typed or pasted into an open terminal. Please note that some of these lines are long and should be copied and pasted in one go, even though the page here might show them word-wrapped.
For installation methods other than using brew and pip, please see the instructions on the appropriate websites.

 1. Install Homebrew

  /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

 1. Install Python 3

  brew install python3

 1. Install Git

  brew install git

 1. Install Kivy

  brew install hg sdl sdl2
  pip3 install --upgrade pip pip3 install cython
  pip3 install hg+http://bitbucket.org/pygame/pygame
  pip3 install kivy

 1. Install PyCharm

That's it. PyCharm should pick up your default Python interpreter, which now (hopefully) has Kivy installed in it.

Instructions for setting up older version Pycharm and Kivy can be found [here.](https://github.com/kivy/kivy/wiki/Setting-up-Pycharm-on-OSX-%28older-versions%29)

## KV Lang Auto-completion and Highlighting

Xuton has kindly developed a file type extension that gives you full syntax highlighting and auto-completion for KV files.

To install:

* Download this file https://github.com/Zen-CODE/kivybits/blob/master/IDE/PyCharm_kv_completion.jar?raw=true
* On Pycharm’s main menu, click "File"-> "Import" (or Import Settings)
* Select this file and PyCharm will present a dialog with filetypes ticked. Click OK.
* You are done. Restart PyCharm.

# Other IDE's

* [[How to use Python Tools for Visual Studio to develop and run Kivy Applications|http://www.ocularsoftware.com/2013/11/how-to-use-python-tools-for-visual-studio-to-develop-and-run-kivy-applications/]]
* [[kivy-eclipse-and-pydev-also-pypy|http://stackoverflow.com/questions/9768489/kivy-eclipse-and-pydev-also-pypy]]
* [[How to Set up Wing IDE for Kivy on Windows|http://www.blog.pythonlibrary.org/2013/11/18/how-to-set-up-wing-ide-for-kivy-on-windows/]]
* [[Kv language definition file for gedit|https://wiki.gnome.org/Projects/GtkSourceView/LanguageDefinitions?action=AttachFile&do=view&target=kv.lang]]
* In the [[eric6 IDE|http://eric-ide.python-projects.org/]] select the menu item `Plugins->Plugin Repository` and then select `Project, Kivy` and then click on `Download & Install` button.
