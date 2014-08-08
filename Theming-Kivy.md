# The Default Theme

The default Kivy theme is based on the Moblin?? <check> mobile interface. Although we consider it simple and elegant, it may not suit everones needs.

There are various approaches to giving Kivy a new and uniqe look. Here we will discuss some projects that attempt to do this, touching on some of the advantages and disadvantages.

# The Simplist Approach

The background images for all the Kivy widgets are all pulled from the png file `<KIVY_DATA_DIR>/images/defaulttheme-0.png` by using the .atlas file alongside it. You will also find other images in this folder that you can modify to change some other visual elements. Thier names should be self-explanatory.

The 'defaulttheme-0.png' is used together with the `<KIVY_DATA_DIR>/style.kv` file to apply the complete style - bitmaps and drawing instructions. This means that by altering these files, you can customize the look of your user interface.

## Pros
* Trivial to implement
* Guaranteed compatibility (assuming no broken kv!)
* Easy to swap out and share

## Cons
* Limited in customizability
* Bitmap usage may be limiting on hi-res displays

## Resources
* The list of default individual images can be found on the [tools/theming](https://github.com/kivy/kivy/tree/master/kivy/tools/theming) subfolder.
* Milos Bulatovic has prepared [some themes](https://github.com/squarrel/kivy-themes) which are freely available on his [github account](https://github.com/squarrel)
* An article on [Theming in Kivy](http://radar.oreilly.com/2014/05/theming-in-kivy.html) by Dusty Phillips covers some important concepts.

# FlatKivy
Heavily based on concepts on display in [Google's Material Design](http://www.google.com/design/spec/material-design/introduction.html) concept and the Windows "Modern" interface, this effort goes a little beyond just retheming the existing UI elements.  A preview can be found on [youtube](https://www.youtube.com/watch?v=QXazKXy_OZo).

. You can check out the theme in the app here: https://www.youtube.com/watch?v=QXazKXy_OZo

