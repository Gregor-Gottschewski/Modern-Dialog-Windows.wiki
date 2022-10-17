The `MTextFieldAlert` shows a simple alert box with a text field.

## Information Layers and Input
The `MTextFieldAlert` has similar information layers as the `MAlert`:

* title: Action - "New File" or "License"
* headline: For what is the input box? - "New document name." or "What's your name?"
* second headline: For what is the information used - "Creates a new file in ..."
* information: Textfield explanation. - "Your name" or "File name"

The input can be received via `getText()`. If you want to get the `TextField` as a `Node` use `getTextField()`.

## Initialize and Declare.

The `MTextFieldAlert` class does not need any parameter to be initialized. However, you can give a name and owner window
if you want. So here are the three possible ways:

    MTextFieldAlert textFieldAlert = new MTextFieldAlert();

Creates a `MTextFieldAlert` without title and window owner.

    MTextFieldAlert textFieldAlert = new MTextFieldAlert("Pizza Question");

Creates a `MTextFieldAlert` with a title ("Pizza Question"), but without a window owner.

    MTextFieldAlert textFieldAlert = new MTextFieldAlert("Pizza Question", myStage);

Creates a `MTextFieldAlert` with a title ("Pizza Question") and a window owner (`myStage`).

## Information Text

The information text beside the `TextField` can be set via `setInfoText()`.

## Example

Let's create a simple `MTextFieldAlert` which asks the user for the favorite pizza and prints it out in the console.

    MTextFieldAlert textFieldAlert = new MTextFieldAlert("Pizza Question");
    textFieldAlert.setHeadline("What is your favourite pizza?");
    textFieldAlert.setSecondHeadline("Did you know that the histrory of pizza can be traced back to the 18th centrury?");
    textFieldAlert.setInfoText("Favorite pizza:");
    textFieldAlert.addButton("Cancel", x-> textFieldAlert.closeAlert(), false); // closes the alert if "Cancel" pushed
    textFieldAlert.addButton("Send", x -> System.out.println("You like " + textFieldAlert.getText()), true); // logs the favorite pizza to the console
    textFieldAlert.show();
