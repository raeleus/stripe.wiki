PopColorPicker is an advanced color picker for use with Scene2D. It allows you to mix your own color using HSB or HSL color models. You can also select from preconfigured color swatches or create your own. It is built on top of the PopTable class, so make sure to check the documentation for all the available options.

# PopColorPickerStyle

# Showing the PopColorPicker

Once you have created the PopColorPickerStyle or added it to your Skin, simply create an instance of the PopColorPicker.

```java
PopColorPicker popColorPicker = new PopColorPicker(originalColor, style);
```

**originalColor** is the color that you want the picker to start with. It will be displayed as the "old" color in the interface while the user mixes a new one. If you don't want the 

# PopColorPickerListener