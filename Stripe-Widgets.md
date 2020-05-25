Stripe Widgets is a collection of Scene2D.UI custom widgets. Design is in a very early stage, so support is limited. Please stay tuned for updates.

**DraggableList**: Similar to List, you can implement a clickable list of objects. However, this list can be comprised of any kind of widget, not just labels. These items can be dragged within the list, allowing the order of items to be changed by the user.

**DraggableTextList**: A convenience class derived from DraggableList using Labels. Most designers will want to use this class for simplicity.

**PopTable**: A replacement for Window, Dialog, and TextTooltip. Creates a pop up table that can be shown or hidden at any time. Positioning can be automatic or anchored to an actor on the screen. Various options are available including modality and hide on unfocus.

**PopTableClickListener**: A PopTable that is automatically shown and attached to an Actor when it is clicked on.

**PopTableHoverListener**: A PopTable that is automatically shown and attached to an Actor when it is hovered over.

**PopTableTooltipListener**: A PopTable that is automatically shown when an Actor is hovered over. Positioning is tied to the mouse position. The PopTable is automatically hidden when the mouse exits the Actor.

**RangeSlider**: A Slider with two knobs that allows a user to specify a range instead of a single value.

**Spinner**: A poorly implemented number spinner that allows users to select a value. Please wait for functionality to improve.