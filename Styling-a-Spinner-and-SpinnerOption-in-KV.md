## Summary

* *author: brousch*
* *kivy: >= 1.4*

Creating a styled Spinner and matching SpinnerOption, including custom padding, font color, and background color. This snippet also demonstrates #:set for file-wide variables

## Files

#### mything.kv
```
#!text
#:kivy 1.7.2
#:import Factory kivy.factory.Factory
#:set color_button (0.784, 0.443, 0.216, 1)
#:set color_font   (0.957, 0.890, 0.843, 1)
#:set font_size_normal "24sp"
#:set pad 5
 
<MySpinnerOption@SpinnerOption>:
    font_size: font_size_normal
    height: self.texture_size[1] + (4 * sp(pad))
    background_color: color_button
    color: color_font
 
<MyThing>:
    padding: sp(pad), sp(pad)
    Spinner:
        text: "0"
        values: ["0", "1", "2"]
        font_size: font_size_normal
        height: self.texture_size[1] + (4 * root.padding[1])
        size_hint: None, None
        background_color: color_button
        color: color_font
        option_cls: Factory.get("MySpinnerOption")
```

##Comments
# Section for user comments

 