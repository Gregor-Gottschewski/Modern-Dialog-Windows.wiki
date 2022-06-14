MAlert is the simplest alert of all Modern-Dialog-Windows alerts. It is comparable to the basic
Alert of JavaFX. In this wiki, the use of MAlert is explained.

## MAlertType

For the MAlert are four available MAlertTypes `ERROR`, `INFORMATION`, `CONFIRMATION` and `NONE`.
The only difference between them is the alert icon. If you do not want to use any alert icon or
you want to use your one, just use `NONE`.

You can see all icons [here](https://github.com/GregorGott/Modern-Dialog-Windows/tree/main/src/main/resources/com/gregorgott/mdialogwindows/images).

## Initialize and Declare.

MAlert has three constructors for every scenario. Always the `MAlertType` needs to be given.
Here is an example with an `ERROR` MAlertType.

```java
    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR);
```

All following allowed declarations are based on this one and optional.

If you want to give a title, you can add it after the MAlertType, like this:

```java
    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR, "My Title");
```

To avoid the user can click on the main or parent stage while the alert is shown,
a root window can be given:

```java
    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR, "My Title", stage.getScene().getWindow());
```

## MAlertStyle

A major feature of Modern-Dialog-Windows is the design. You can set the design with the `MAlertStyle`.
There are four available MAlertStyles: `LIGHT_ROUNDED`, `LIGHT_CLASSIC`, `DARK_ROUNDED` and `DARK_CLASSIC`.

You can apply these with the following line of code:

```java
    mAlert.setMAlertStyle(MAlert.MAlertStyle.DARK_ROUNDED);
```

## Adding Content and Buttons.
Please read the wiki about the main class [here]().

To add a header, content text and buttons you need to use the parent class' methods.
Example:

```java
    mAlert.setHeadline("I love Pizza.");
    mAlert.setContentText("This is my content text, and it looks so nice.");
```


## Show the Stage.
There are two possible ways available.
The shortest way is to use the `show()` method, which is available in all
Modern-Dialog-Windows.
```java
    mAlert.show();
```

You can also use the `getStage()` method, which returns the alert as Stage.
A suggested way is to do it like this:

```java
    mAlert.getStage().show();
```

## Additional Methods.
You can use all methods from the superclass. A wiki on how to use the superclass can be found [here](https://github.com/GregorGott/Modern-Dialog-Windows/wiki/MDialogWindow).