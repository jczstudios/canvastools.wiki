Each application has its own content area in the CanvasTools Control Panel. Applications can set text inside that can be updated on the fly as well as adding custom buttons to perform actions.
### Request Body
***
* `tokenID`: `String` Submit the ID of the token you received when you first used the register API on your application.
* `content`: `String` A body of text that will be displayed to the user. You can use this to provide details on the status of your application, the user's information, etc.
* `buttons`: `Array` An array of `button`s your application will contain.
* `button`: `Object` An object that goes inside the `buttons` array.
* `button.name`: `String` The name of the button that will be displayed to the user.
* `button.link`: `String` The URL the button will navigate to when clicked.

### Response Body
***

### API Use
***
```
// The ID of the CanvasTools Chrome Extension (Don't change this)
var editorExtensionId = "gmdmngbeceipkojacdoljnllcnfpdgce";
  var application = {
    register: {
      details: 'In order to use your Canvas account for a demo.',
      owner: 'CanvasTools Demo',
      homepageURL: 'https://canvastools-demo.glitch.me/',
      description: 'CanvasTools Demo allows user to see what CanvasTools Applications looks like in action!',
      tokenName: 'CanvasTools Demo',
      name: 'CanvasTools Demo'
    }
  }
  chrome.runtime.sendMessage(editorExtensionId, {application: application}, function(response) {
    if (response === false) {
      // The user clicked the "Deny" button. 
    } else {
      console.log(response);
    }
  });
```
Executing the above code would result in a message popup that looks like this:
![](https://i.imgur.com/mRaCEQ9.png)