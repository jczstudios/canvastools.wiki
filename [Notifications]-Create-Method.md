Currently the only method available for notifications is create. You can specify a title, text, and make the notification require user dismissal. All three of these parameters must be specified.
### [Demo](https://canvastools-demo.glitch.me/)
```
// The ID of the CanvasTools Chrome Extension (Don't change this)
var editorExtensionId = "gmdmngbeceipkojacdoljnllcnfpdgce";
var notification = {
    create: {
        title: "Notification Test",
        message: "Greeting CanvasTools from Canvas!",
        requireInteraction: false
    }
}
chrome.runtime.sendMessage(editorExtensionId, {notification: notification}, function(response) {
    if (response.notification.create)
        // The notification was created successfully
        console.log('Notification Created Successfully!')
});
```