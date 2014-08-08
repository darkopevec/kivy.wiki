# The Default Theme

The default Kivy theme is based on the Moblin?? <check> mobile interface. Although we consider it simple and elegant, it may not suit everones needs.

There are various approaches to giving Kivy a new and uniqe look. Here we will discuss some projects that attempt to do this, touching on some of the advantages and disadvantages.

# The Simplist Approach

The background images for all the Kivy widgets are all pulled from the png file `<KIVY_DATA_DIR>/images/defaulttheme-0.png` by using the .atlas file alongside it. You will also find other images in this folder that you can modify to change some other visual elements. Thier names should be self-explanatory.

The 'defaulttheme-0.png' is used together with the `<KIVY_DATA_DIR>/style.kv` file to apply the complete style - bitmaps + drawing instructions. This means that by altering these files, you can customize the look of your userterface.

## Pros
* Trivial to implement
* Guaranteed compatibility (assuming no broken kv!)
* Easy to swap out and share

## Cons
* Limited in customizability
* Bitmap usage may be limiting on hi-res displays

## More
