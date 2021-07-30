# RangeSlider
The RangeSlider is a simple alternative to Slider which allows users to specify a range with two knobs. The layout of the internal components is improved over Slider's implementation as well, making knob positioning much more intuitive.

## RangeSliderStyle

All the fields for RangeSliderStyle are optional. knobBegin is oriented on the left side and represents the start of the selected range. knobEnd is oriented on the right side and represents the end of the selected range.
* background: a drawable that is displayed behind all the other components. It is the main bar that represents the unfilled range. The padding of the drawable defines the area where the progressKnob is drawn and the minimum/maximum positions of the knobs.
* backgroundDisabled: the disabled state of the background.
* progressKnob: a drawable this is drawn between the positions of the beginning and end of the range.
* knobBeginUp: a drawable representing the beginning knob when the user is not pressing the mouse button or hovering over it.
* knobBeginOver: a drawable representing the beginning knob when the user is hovering over it and not pressing the mouse button.
* knobBeginDown: a drawable representing the beginning knob when the user is pressing the mouse button on the knob. It remains in this state as the user drags it across the stage.
* knobBeginDisabled: the disabled state of knobBegin
* knobEndUp: a drawable representing the ending knob when the user is not pressing the mouse button or hovering over it.
* knobEndOver: a drawable representing the ending knob when the user is hovering over it and not pressing the mouse button.
* knobEndDown: a drawable representing the ending knob when the user is pressing the mouse button on the knob. It remains in this state as the user drags it across the stage.
* knobEndDisabled: 
* progressKnobDisabled: 



## How to use RangeSlider