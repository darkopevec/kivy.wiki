# Batch installer for windows
Everyone can mess things up even with simple installation or update. In version <code>1.8.0</code> there was a batch file for making things easier for beginners or regular users, but this file disappeared as the wheel came in. KivyInstaller is inspired by this <code>kivy.bat</code> file from old portable package with multiple extended functions:
- install python2/python3 with kivy stable or master
- update kivy stable, master or change version(stable<-->master)
- uninstall kivy with python
- all needed versions for debugging at one place

###### This batch isn't for not compiling!
Batch works with <code>pip</code> and builds from <code>.whl</code> files. KivyInstaller supports Windows 32bit and 64bit, you can easily download version you need. However, there's one catch. MSI Installers have a <code>Product code</code> for various reasons, for us it means you can install only one python with same build version x.x.B(the third number). Either change <code>Product code</code> in <code>.msi</code> file and run it again. Workaround seems to be using lower/higher build version, ie if you installed <code>2.7.11</code>, the another version would be <code>2.7.10</code> or <code>2.7.12</code>. You have to change build version in <code>kivy.bat</code>
<code>.msi</code> doesn't affect having python2 and python3 at the same time in separate folders.

Defaults: python versions `2.7.11` `3.4.4`, kivy-master `1.9.2`. Change them freely inside batch file if you need.
### How to use
##### [Get KivyInstaller](https://github.com/KeyWeeUsr/KivyInstaller)
##### Installation
- Create a folder for your python and place `kivy.bat` inside.
- Run `kivy.bat`, select your python and kivy versions, wait.
    - To select y/n you have to type and press <code>enter</code>(<code>return</code>)
- Enjoy!

##### Update
Batch uses kivy wheels for installation, it means: for stable [pypi](https://pypi.python.org/pypi/Kivy/1.9.1) and for master [google drive](https://drive.google.com/folderview?id=0B1_HB9J8mZepOV81UHpDbmg5SWM&usp=sharing)

###### stable
- `kivy update`

###### master
- `kivy updatemaster`

##### Uninstall
There's an option to remove python with kivy and other packages + cached pip files. However, this option works only if the whole path to folder with python is the same as used during installation - ie it relies on `.msi` python installer partially. You can delete msi after installation. If batch needs the msi, it'll download it.

### Tip
- Close `Touchtracer` example after installation with `Escape`, not with the "red X". X seems to prevent changing variable `first` in `kivy.bat` After successful installation variable `first` is equal to zero. If not, <code>kivy.bat</code> will act as installer once more.

### Problems
If you experience problems, use `issues` in this repo.
- can't download python `.msi` - probably missing [bitsadmin](https://www.microsoft.com/en-us/download/details.aspx?id=18546), run cmd and `bitsadmin`. If available and still not downloading, report issue.
- python installation doesn't work - `msi.log` from your folder is needed.
- [msvcr100.dll](https://www.microsoft.com/en-us/download/details.aspx?id=5555) is missing