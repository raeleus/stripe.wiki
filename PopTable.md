PopTable is a powerful replacement for Window, Dialog, and TextToolTip.

# PopTableStyle

# Code

## PopTable

### Creating a PopTable

### Manipulating the table

#### Attaching to actors  
Once a PopTable is added to the stage, it can be freely positioned with `setPosition(x,y)` and related methods. If you want to align the table to the position of another actor added to the stage, use `attachToActor(actor, edge, alignment, offsetX, offsetY)`  
**edge** is an integer from the Align class. This determines the side of the target actor that the table will be attached to.  
**alignment** is an integer from the Align class. This determines the alignment of the PopTable in relation to the selected edge of the target actor.  
For instance, an edge set to `Align.bottomRight` and an alignment set to `Align.topLeft` will appear like this:  

An edge set to `Align.top` and an alignment set to `Align.center` will appear like this:  

You can further modify the placement of the table by changing the **offsetX** and **offsetY**:

Once a PopTable is attached to an actor, it will follow that actor as it moves across the stage and when the viewport is resized. To stop this auto-alignment, call `removeAttachToActor()`

* Keeping the 
* setHideOnUnfocus(boolean hideOnUnfocus)
* setKeepSizedWithinStage(boolean keepSizedWithinStage)
* setAutomaticallyResized(boolean automaticallyResized)
* setKeepCenteredInWindow(boolean keepCenteredInWindow)
* setModal(boolean modal)
* setHighlightActor(Actor highlightActor)
* setHighlightAlpha(float highlightAlpha)
* setDraggable(boolean draggable)
* KeyListener

## PopTableClickListener

## PopTableHoverListener