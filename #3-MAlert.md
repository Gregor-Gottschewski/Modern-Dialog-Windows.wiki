MAlert is the simplest alert of all Modern-Dialog-Windows alerts. It is comparable to the basic Alert of JavaFX.

## MAlertType

For the MAlert are four available MAlertTypes `ERROR`, `INFORMATION`, `CONFIRMATION` and `NONE`.
The only difference between them is the alert icon. If you do not want to use any alert icon, or you want to use your
own one, just use `NONE`.

You can see all icons [here](https://github.com/GregorGott/Modern-Dialog-Windows/tree/main/src/main/resources/com/gregorgott/mdialogwindows/images).

## Layers of Information.

You have three layers of information: title, headline, second headline and information. You can use these layers that way:

* title: What's the content of the alert? - "Error", "File Corrupt" or "License Information"
* headline: Main information/question. - "Error while reading file" or "Do you want to continue?"
* second headline: Error code or second information. - "Error E404" or "This action can not be undo."
* information: How can the user solve the problem or what happens if button pushed?. - "Send log to admin."

## Initialize and Declare.

MAlert has three constructors for every scenario. Always the `MAlertType` needs to be given.
Here is an example with an `ERROR` MAlertType.

    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR);

All following allowed declarations are based on this one and optional.

If you want to give a title, you can add it after the MAlertType, like this:

    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR, "My Title");

A root window can be given to avoid the user can click on the main or parent stage (owner) while the alert is shown:

    Stage stage = new Stage();
    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR, "My Title", stage);

## Adding Content and Buttons.
Please read the wiki about the main class [here]().

The MAlert has three labels: The two header labels and an information label for further information.
It is recommended to set at least the headline and information text. MAlert inherits from `MDialogWindow` the
`setHeadline()`, `setSecondHeadline()` and `addButton()` methods, chich can be used.
Use the `setInfoText()` to set the information label:

    MAlert mAlert = new MAlert(MAlert.MAlertType.ERROR, "My Title");
    mAlert.setHeadline("I love Pizza.");
    mAlert.setSecondHeadline("This is my second headline, and it looks nice.");
    mAlert.setInfoText("More information here!");
    mAlert.addButton("Button", x -> System.out.println("Hello World"), true);
    mAlert.show(); // don't forget to show the alert
