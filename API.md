## Introduction
Welcome to the CanvasTools API documentation wiki. The CanvasTools API was created to allow administrators on Canvas the ability to interact with CanvasTools.
## How It Works
This API requires you to add Javascript to HTML pages. Simply create the script and add it to your HTML.
## Notifications
The CanvasTools Notification API allows you to display notifications to the user through CanvasTools. Instead of using the Chrome Notification API and asking for notification permissions, you can use the CanvasTools Notification API.
### Create Method
Currently the only method available for notifications is create. You can specify a title, text, and make the notification require user dismissal.
```
// The ID of the CanvasTools Chrome Extension (Don't change this)
var editorExtensionId = "gmdmngbeceipkojacdoljnllcnfpdgce";
var notification = {
    title: "Notification Test",
    message: "Greeting CanvasTools from Canvas!"
}
chrome.runtime.sendMessage(editorExtensionId, notification, function(response) {
    if (response.notification)
        // The notification was created successfully
        console.log('Notification Created Successfully!')
});
```