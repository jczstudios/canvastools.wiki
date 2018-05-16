Using this API, you can register your application through CanvasTools Applications and get your own Canvas LMS access token to perform actions on behalf of the user. Applications have unrestricted access and can be [managed through the CanvasTools Control Panel](https://imgur.com/8EeBYqp).
### [Demo](https://canvastools-demo.glitch.me/)
### Overview of fields
***
* name: The name of the application.
* description: A description of what the application does.
* owner: The plain text name of the owner of the application.
* homepageURL: The URL of your application.
* details: We recommend using this field to explain to the user why you need to have account access.
* tokenName: The name of the token that will show up in Canvas settings.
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