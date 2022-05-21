PopTable is a powerful replacement for Window, Dialog, and TextToolTip.

# PopTableStyle

# Code

## PopTable

### Creating a PopTable

### Manipulating the table

The power of PopTable lies in the methods you can call on it to make it behave in various ways.

#### Attaching to actors  
Once a PopTable is added to the stage, it can be freely positioned with `setPosition(x,y)` and related methods. If you want to align the table to the position of another actor added to the stage, use `attachToActor(actor, edge, alignment, offsetX, offsetY)`  
**edge** is an integer from the Align class. This determines the side of the target actor that the table will be attached to.  
**alignment** is an integer from the Align class. This determines the alignment of the PopTable in relation to the selected edge of the target actor.  
For instance, an edge set to `Align.bottomRight` and an alignment set to `Align.topLeft` will appear like this:  

An edge set to `Align.top` and an alignment set to `Align.center` will appear like this:  

You can further modify the placement of the table by changing the **offsetX** and **offsetY**:

Once a PopTable is attached to an actor, it will follow that actor as it moves across the stage and when the viewport is resized. To stop this auto-alignment, call `removeAttachToActor()`

#### Dragging and keep within the stage

Besides changing the position of the PopTable manually, you can allow the user to drag it with `setDraggable(draggable)`. It will follow the movements of the mouse as long as the user is dragging directly on the table and no child widget is capturing the input.

The user may drag it out of the stage. To move it back in, call `moveToInsideStage()`. It will move back to the closest edge.

Perhaps you want to prevent it from leaving the stage at all. To do that, call `setKeepSizedWithinStage(keepSizedWithinStage)`. That will prevent the table from being moved or resized beyond the edges of the stage.

If you just want the table to be centered in the middle of the stage at all times, call `setKeepCenteredInWindow(keepCenteredInWindow)`.


* setHideOnUnfocus(boolean hideOnUnfocus)
* setAutomaticallyResized(boolean automaticallyResized)
* setModal(boolean modal)
* setHighlightActor(Actor highlightActor)
* setHighlightAlpha(float highlightAlpha)
* KeyListener

## PopTableClickListener

## PopTableHoverListener