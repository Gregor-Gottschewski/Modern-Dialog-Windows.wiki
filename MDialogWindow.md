MDialogWindow is the parent class of all alerts. It contains basic methods, which you
can use with every alert. In this wiki, the basic use of MDialogWindow is
explained.

## MDialogWindow

The title, header, content text and the alert image can be set with
MDialogWindow. The class also controls buttons and the
stylesheet for the selected `MAlertStyle`.

## Available Methods to Configure Your Alert.

### Methods Without Return values:

| Method                                                                                  | Explanation                                                          |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `setMAlertStyle(MAlertStyle mAlertStyle)`                                               | Sets the MAlertStyle to change the alerts look.                      |
| `setAlertTitle(String alertTitle)`                                                      | Sets the alert title. The title is shown in the top of the frame.    |
| `setAlertImage(Image image)`                                                            | Sets the alert image, which is shown beside the header.              |
| `setHeadline(String headline)`                                                          | Sets the header in the top of the Stage.                             |
| `setContentText(String contentText)`                                                    | Sets the main info text which e.g. describes the error.              |
| `addButton(String text, EventHandler<ActionEvent> onClickEvent, boolean defaultButton)` | Adds a button with text, action event and a default button property. |
| `closeAlert()`                                                                          | Closes the alert by closing the Stage.                               |

### Methods With Return Values:

| Method                | Return value       | Explanation                                                                    |
|-----------------------|--------------------|--------------------------------------------------------------------------------|
| `getStage()`          | Stage              | Returns the alert as Stage to e.g. configure dimensions, stylesheets and more. |
| `getMAlertStyle()`    | MAlertStyle        | Returns the MAlertStyle.                                                       |
| `getAlertTitle()`     | String             | Returns the alert title as String.                                             |
| `getAlertImageView()` | ImageView          | Returns the alert image view to e.g. change the dimensions.                    |
| `getHeadline()`       | String             | Returns the alert header (needs to be set before).                             |
| `getContentText()`    | String             | Returns the content text (needs to be set before).                             |
| `getButtonArrayList`  | ArrayList\<Button> | Returns all added buttons.                                                     |
| `getButtons()`        | Node               | Get all buttons in a HBox to add them to the alert.                            |

You can apply these methods to all available alerts. And if you are a developer, and you want to add a new
alert, please extend your class with `MDialogWindow`!

Let us have a look at the header implementation in MAlert in the `setStage()` method:

```java
class MAlert {
    private void setStage() {
        Label headlineLabel = new Label(getHeadline()); // Get set headline
        headlineLabel.setFont(new Font("Helvetica", 16));

        // More code here ...
    }
}
```

You see, that the header text is set with the return value of the `getHeadline()` method, which is the
value you can set with `setHeadline("My Headline")`.

## Add a Button to Your Alert.

Adding a button is as easy as possible because you only need one line of code. All MAlerts are using
normal buttons and no ButtonType like the JavaFX default alerts.

Let us create a basic confirmation MAlert with two buttons: "Pizza" and "Burger".

```java
import com.gregorgott.mdialogwindows.MAlert;

class MyClass {
    public MyClas() {
        MAlert mAlert = new MAlert(MAlert.MAlertType.CONFIRMATION, "Favourite Food");
        mAlert.setHeadline("What's your favourite food?");
        mAlert.setContentText("Please decide between pizza and burger.");
        mAlert.addButton("Pizza", x -> System.out.println("Pizza is the best!"), false);
        mAlert.addButton("Burger", x -> System.out.println("Really, Burger?!"), false);
        mAlert.show();
    }
}
```

Most important are the `addButton(...)` lines. We are creating two buttons with title, action event and
the default property:

1. Add a Button with the text: "Pizza". With an action event, which is printing "Pizza is the best!" to the console.
2. Add a Button with the text: "Burger". With an action event, which is printing "Really, Burger?!" to the console.

Both buttons are not the default buttons!

## How to Deal With This Superclass?

If you want to create your own alert please use the `MDialogWindow` methods how often you can.
If you want to use another stylesheet or `MAlertStyle` you can override the superclass methods, like
in the `MImageAlert`.

Here is a small possible way to do that (from `MImageAlert`)

```java
public String getStylesheet(MAlertStyle mAlertStyle) {
    String css = null;

    switch(mAlertStyle){
        case LIGHT_CLASSIC,LIGHT_ROUNDED->css=Objects.requireNonNull(getClass().getResource(
            "stylesheets/stylesheet-image-alert-light.css")).toExternalForm();
        case DARK_CLASSIC,DARK_ROUNDED->css=Objects.requireNonNull(getClass().getResource(
            "stylesheets/stylesheet-image-alert-dark.css")).toExternalForm();
    }

    return css;
}
```

The content of this method is not important. However, it overrides the superclass method `getStylesheet()`,
because MImageAlert uses other stylesheets.