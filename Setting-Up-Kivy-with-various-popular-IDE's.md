# General

Setting up an IDE to use Kivy generally involves pointing it to the appropriate interpreter and possibly configuring some environment variables.

If you have installed Kivy as you default Python interpreter, you can often just point your IDE to this interpreter and it should work.

# List of Content

 * [Setting up Kivy with PyCharm on Windows](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-with-pycharm-on-windows)
 * [Setting up Kivy 1.8 with PyCharm 4 on OS/X](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-18-with-pycharm-4-on-osx)
 * [Setting up Kivy 1.9.0 with PyCharm 4.5 EAP on OS X 10.10.3](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-190-with-pycharm-45-eap-on-os-x-10103)
 * [KV Lang Auto-completion and Highlighting](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#kv-lang-auto-completion-and-highlighting)
 * [Other IDE's](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#other-ides)

## Setting up Kivy with PyCharm on Windows
Since Kivy now installs into your normal Python interpreter, installation on Window is really straightforward.
 1. Install [Kivy for Windows](http://kivy.org/docs/installation/installation-windows.html).
 1. Open your project in PyCharm

That's normally all that is required. If you have multiple Python interpreters, you may need to select the one that you installed Kivy into.
 1. File -> Settings -> Project -> Project Interpreter
 1. Click the settings symbol to the right of the project interpreter drop down and select the appropriate interpreter.

That's it. If "invalid output format" will appear, you can safely ignore them.

## Setting up Kivy 1.8 with PyCharm 4 on OS/X
1.  Open your project in PyCharm
2.  Run -> Edit Configurations -> Environment Variables
![Where to click to edit variables](https://cloud.githubusercontent.com/assets/159998/5813493/38e62386-a033-11e4-91af-a5502565f856.png)

3.  Add entries for the several required variables.
![required enviornment variables](https://cloud.githubusercontent.com/assets/159998/5813513/aad293c6-a033-11e4-9779-11c0bb5bf903.png)

4.  If you have a non-standard installation, you can get the updated environment variables by running the kivy script interactively:  
![example using kivy shell](https://cloud.githubusercontent.com/assets/159998/5813631/50fa9b3a-a035-11e4-99ce-9770ae8e5de3.png)

## Setting up Kivy 1.9.0 with PyCharm 4.5 EAP on OS X 10.10.3

0. Install Kivy 1.9.0

    We assume you have copied the `Kivy.app` folder as found in [Kivy-1.9.0-rev3-osx.dmg](http://kivy.org/downloads/1.9.0/Kivy-1.9.0-rev3-osx.dmg) into the `/Applications` folder.

0. Make kivy known to PyCharm

    Add a link to the kivy package in the `site-packages` folder of the interpreter that kivy uses:
 ```
 cd /Applications/Kivy.app/Contents/Resources/venv/lib/python2.7/site-packages
 ln -s /Applications/Kivy.app/Contents/Resources/kivy/kivy kivy
 ```
PyCharm scans the `site-packages` folder to help you with auto-complete.
We'll check this in a later step.

0. Configure a Project Interpreter

    * Start PyCharm.

    * Close any project you may have open (`File->Close Project`).

    * At the bottom of the _Welcome screen_, choose `Configure -> Preferences`. (Alternatively, press
`CMD-,`).

    * In the _Default Preferences_ window, choose `Default Project -> Project Interpreter`.  
Click the `clog` icon in the upper right corner, and in the drop-down list, choose `More...`  
In the _Project Interpreters_ window, click the `plus` icon, and in the drop-down list, choose `Add Local`.

    * In the _Select Python Interpreter_ window, delete the path of the currently selected python interpreter (in my case, this was /usr/bin/python) and navigate to (or copy that path into the address bar): 

    ```
    /Applications/Kivy.app/Contents/Resources/python
    ```
    * Click `OK` to close the _Select Python Interpreter_ window.  
Optional: give the interpreter a nicer name, by clicking the `pencil` icon in the _Project Interpreters_ window: in the _Edit Python Interpreter_ window's `Name` field, add 'KIVY' between 'Python' and '2.7.6'. This will make the kivy interpreter more easily recognizable later on.

    * Click `OK` to close the _Project Interpreters_ window.

    * Click `Apply` at the bottom of the _Default Preferences_ window.  

    * Click `OK` to close the _Default Preferences_ window.

0. Set the interpreter of your project

    * Either open a project you already created, or create a new one. Here, I will create a new one (a Pure Python project).  
    * In the pane that appears after choosing `New Project`, in the drop-down list that accompanies the `Interpreter` field, select the KIVY interpreter we created in the preceding step.  
Click the `Create` button.  
    * If you chose to open an existing project: open up the `PyCharm-EAP->Preferences...` menu in the main menu (or use `CMD-,`); in the _Preferences_ window choose `Project: *your_existing_project*->Project Interpreter` and use the drop-down list to select the KIVY interpreter. Click `Apply` and then click `OK`. 

0. Check that auto-complete works

    Create a new Python file in your project and start typing, e.g. let's begin with an import:
 ```import kiv``` and note the pop-up. Yay!

0. Configure a Run/Debug configuration

    From the main menu bar of PyCharm, choose `Run->Edit Configurations...`  

    * In the _Run/Debug Configurations_, click the `plus` icon (or, use the keyboard shortcut `CMD-N`), and choose `Python` from the drop-down list to create a new configuration.  
Note that the `Python interpreter` field already shows the KIVY interpreter filled in.  

    * Fill out the `Name`, `Script`, and other fields you would normally need to fill. 
 
    * Click the `ellipsis` icon (...) that accompanies the `Environment variables` field.  

    * In the _Environment Variables_ field, use the `plus` icon or `CMD-N` keyboard short-cut to add the following environment variables -- as found in `/Applications/Kivy.app/Contents/Resources/script` -- (you can copy the whole block and paste it with the `clipboard` icon):

 ```
PYTHONPATH=/Applications/Kivy.app/Contents/Resources/kivy:${PYTHONPATH}
GST_PLUGIN_SCANNER=/Applications/Kivy.app/Contents/Resources/gst-plugin-scanner
GIO_EXTRA_MODULES=/Applications/Kivy.app/Contents/Frameworks/GStreamer.framework/Versions/Current/lib/gio/modules
LD_PRELOAD_PATH=/Applications/Kivy.app/Contents/Resources/lib
GST_PLUGIN_SYSTEM_PATH=/Applications/Kivy.app/Contents/Frameworks/GStreamer.framework/Versions/Current/lib/gstreamer-1.0
KIVY_HOME=/Applications/Kivy.app/Contents/Resources/.kivy
GTK_PATH=/Applications/Kivy.app/Contents/Frameworks/GStreamer.framework/Versions/Current
DYLD_FALLBACK_LIBRARY_PATH=/Applications/Kivy.app/Contents/Resources/lib
GST_REGISTRY=/Applications/Kivy.app/Contents/Resources/gst.registry
 ```
Note: because of the link we created in the `site-packages` folder, I think the PYTHONPATH adaptation is not needed (_need to check_)  
Note: I filed an issue with respect to seemingly non-existing `${SCRIPT_PATH}/lib` folder usage  
Note: I'm not sure if `KIVY_HOME` is somehow overridden to be `${USER}/.kivy` where I find my Kivy configuration settings and log files.

    * Finally click the `Apply` button and then the `OK` button in the _Run/Debug Configurations_ window.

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