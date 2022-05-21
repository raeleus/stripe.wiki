PopTable is a powerful replacement for Window, Dialog, and TextToolTip.

# PopTableStyle

# Code

## PopTable

### Creating a PopTable

### Manipulating the table

* Aligning to actors  
Once a PopTable is added to the stage, it can be freely positioned with `setPosition(x,y)` and related methods. If you want to align the table to the position of another actor added to the stage, use `alignToActorEdge(actor, edge, alignment, offsetX, offsetY)`  
**edge** is an integer from the Align class. This determines the side of the target actor that the table will be attached to.  
**alignment** is an integer from the Align class. This determines the alignment of the PopTable in relation to the selected edge of the target actor.  
For instance, an edge set to `Align.bottomRight` and an alignment set to `Align.topLeft` will appear like this:  

An edge set to `Align.top` and an alignment set to `Align.center`

* Align table to the edge of an actor: 

* alignToActorEdge(Actor actor, int edge, int alignment, float offsetX, float offsetY) 
* moveToInsideStage()
* setHideOnUnfocus(boolean hideOnUnfocus)
* setAttachOffsetX(float attachOffsetX)
* setAttachOffsetY(float attachOffsetY)
* setKeepSizedWithinStage(boolean keepSizedWithinStage)
* setAutomaticallyResized(boolean automaticallyResized)
* setKeepCenteredInWindow(boolean keepCenteredInWindow)
* attachToActor(Actor attachToActor, int edge, int align, float offsetX, float offsetY) 
* setModal(boolean modal)
* setHighlightActor(Actor highlightActor)
* setHighlightAlpha(float highlightAlpha)
* setDraggable(boolean draggable)
* KeyListener

## PopTableClickListener

## PopTableHoverListener