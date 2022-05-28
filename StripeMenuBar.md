StripeMenuBar is an easy to implement solution that allows you to build drop down menus in your Scene2D.UI layouts.

# StripeMenuBarStyle

A StripeMenuBarStyle is necessary to build a menu. This controls the appearance of the bar and associated menus.

```java
StripeMenuBarStyle style = new StripeMenuBarStyle();
```

`itemFont` is a required field.

```java
style.itemFont = skin.getFont("somefont");
```

The rest of the fields are optional, but you will likely want to utilize all of them if you want a discernable menu.

`menuBar` is a drawable for the bar that goes across the top of the stage.

`subMenuBackground` is a drawable for the background of each pop up menu.

`itemUp` is a drawable for the background of each clickable menu item. This is the normal, unclicked state of the item.

`itemOver` is a drawable for the background of each clickable menu item. This is the hover state when the mouse is over the item.

`itemDown` is a drawable for the background of each clickable menu item. This is the pressed state when the user clicks the item.

`itemOpen` is a drawable for the background of each clickable menu item. This is the open state when the item is selected.

`itemDisabled` is a drawable for the background of each clickable menu item. This is the disabled state when the item is disabled.

`menuUp` is a drawable for the background of each clickable top level menu. This is the normal, unclicked state of the item. If it is not provided, it is defaulted to the `itemUp` d

# Building a StripeMenuBar