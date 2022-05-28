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

'subMenuBackground` is a

# Building a StripeMenuBar