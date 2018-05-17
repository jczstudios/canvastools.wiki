A CanvasTools Application that can be registered through the API.
### Body
***
* `name`: The name of the application.
* `owner`: The plain text name of the owner of the application.
* `homepageURL`: The URL of your application.
* `description`: A description of what the application does.
* `site`: Partial URL of the site that called the register function.
* `details`: We recommend using this field to explain to the user why you need to have account access.
* `token`: The token
* `tokenID`: The ID of the token, this is required for future CanvasTools API calls. We recommend storing it in your database or in cookies.
* `tokenName`: The name of the token that will show up in Canvas settings.
* `userID`: The ID of the Canvas LMS user. This will be needed to perform any actions on the user.
* `canvasDomain`: Needed for all API calls, this is the domain you call from. (**https://canvas.instructure.com**)
* `content`: The content displayed in the Applications section of the CanvasTools Control Panel. Set using Application.setContent API.

