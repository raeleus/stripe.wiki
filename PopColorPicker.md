PopColorPicker is an advanced color picker for use with Scene2D. It allows you to mix your own color using HSB or HSL color models. You can also select from preconfigured color swatches or create your own. It is built on top of the PopTable class, so make sure to check the documentation for all the available options.

# PopColorPickerStyle
The PopColorPicker is comprised of many component widgets, so the style is fairly large:

### titleBarBackground  
This is the background for the title and buttons along the top of the widget.

### labelStyle
This is the style used to draw the majority of labels in the widget.

### textButtonStyle
This is the style used for the "OK" and "Cancel" buttons.

### fileTextButtonStyle
### scrollPaneStyle
### colorSwatch
### colorSwatchNew
### colorSwatchPopBackground
### previewSwatchBackground
### previewSwatchOld
### previewSwatchNew
### previewSwatchSingleBackground
### previewSwatchSingle
### textFieldStyle
### hexTextFieldStyle
### colorSwatchPopPreview
### colorSliderBackground
### colorSliderKnobHorizontal
### colorSliderKnobVertical
### colorKnobCircleBackground
### colorKnobCircleForeground
### radioButtonStyle
### increaseButtonStyle
### decreaseButtonStyle
### checkerBackground

# Showing the PopColorPicker

Once you have created the PopColorPickerStyle or added it to your Skin, simply create an instance of the PopColorPicker.

```java
PopColorPicker popColorPicker = new PopColorPicker(originalColor, style);
```

**originalColor** is the color that you want the picker to start with. It will be displayed as the "old" color in the interface while the user mixes a new one. If you don't want to display an old color, set originalColor to null.

To display the color picker, call the show(...) method.

```java
popColorPicker.show(stage)
```

This will fade in the picker. If you want to create your own transition, use the following overloaded method:

```java
picker.show(stage, Actions.sequence(Actions.movetoAligned(0, stage.getHeight / 2, Align.right), Actions.moveToAligned(stage.getWidth / 2, stage.getHeight / 2, Align.center)));

```

# PopColorPickerListener

To react to the user's selection, you must create a PopColorPickerListener and add it to the picker.
```java
colorPicker.addListener(new PopColorPickerListener() {
    picked(Color color) {
        ...
    }

    cancelled() {
        ...
    }
}
```

The picked(...) method is called when the user selects a color and clicks "OK". The color parameter is the color that user selected. The cancelled() method is called when the user clicks "Cancel".