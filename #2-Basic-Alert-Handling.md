Because all alerts have the same superclass, the most basic methods are the same, no matter which alert you're using.
This superclass is the `MDialogWindow` class. Let's take a look at this class.

`MDialogWindow` controls the basic structure of the alert (header and buttons). It is recommended to not using this
class directly but the child classes, however you can use this class if there is no suitable alert for your need.

Only create a `MDialogWindow` object if you want to create your own alert. We're talk about that later. However, the
following methods are the most important ones and can be used all the time, by every alert.

### Methods.

**Add a button.**

    addButton(String text, javafx.event.EventHandler<javafx.event.ActionEvent> onClickEvent, boolean defaultButton)

Adds a button with a text, an `ActionEvent` and a default button boolean.

**Show alert**

    show()

**Close alert.**

    closeAlert();

#### Getter methods.

`getAlertImageView()`, `getAlertTitle()`, `getHeadline()`, `getSecondHeadline()` and `getStage()`. 

#### Setter methods.

**Set the alert image**

    setAlertImage(javafx.scene.image.Image image)

The image is shown in the header beside the headline.

**Set the alert title**

    setAlertTitle(String alertTitle)

**Set the headline**

    setHeadline(String headline)

**Set second headline**

    setSecondHeadline(String contentText)

**Set alert style**

    setMAlertStyle(MDialogWindow.MAlertStyle alertStyle)

The four `MAlertStyle`s: `LIGHT_CLASSIC`, `LIGHT_ROUNDED`, `DARK_CLASSIC` or `DARK_ROUNDED`.

**Use alert window owners icons**

    useRootWindowIcon(boolean b)

The window owner needs to be set.
