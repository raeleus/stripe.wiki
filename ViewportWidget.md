# ViewportWidget

The ViewportWidget allows you to embed an entire viewport within your UI. This is an excellent tool to integrate your games into a UI instead of just overlaying the UI on top of it. Use layout controls to dynamically position and resize your viewport or apply Actions for fun effects.

## How to use ViewportWidget

ViewportWidget is a very simple class. You will be using two Viewports: one for your game (or whatever you are rendering) and one for your UI:
```java
stage = new Stage(new ScreenViewport());
gameViewport = new StretchViewport(800, 800);
```

You can employ any kind of Viewport you desire for either one. Create a ViewportWidget then add it to your layout:
```java
ViewportWidget viewportWidget = new ViewportWidget(gameViewport);
table.add(viewportWidget);
```

Ensure that you are rendering the viewports in the order that you intend. You won't be able to see your game if it's completely obscured by your UI and vice versa. It is not rendered in the depth specified by Scene2D. Follow the typical instructions to render your game and switch between ViewPorts:
```java
        //Conduct your game logic and make sure the stage is updated before the viewports are drawn
        stage.act();

        stage.getViewport().apply();
        stage.draw();

        gameViewport.apply(true);
        spriteBatch.setProjectionMatrix(gameViewport.getCamera().combined);
        TextureRegion textureRegion = skin.getRegion("island");
        spriteBatch.begin();
        //draw your game here
        spriteBatch.draw(textureRegion, 0, 0);
        spriteBatch.end();
```
![image](https://user-images.githubusercontent.com/12948924/132102188-0b5f3289-cae5-4262-8af0-fae82cbc548c.png)

See the [ViewportWidgetTest](https://github.com/raeleus/stripe/blob/master/test/src/com/ray3k/stripe/test/ViewportWidgetTest.java) for a resizable example.