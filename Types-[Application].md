A CanvasTools Application that can be registered through the API.
### Body
***
* `name`: The name of the application.
* `description`: A description of what the application does.
* `owner`: The plain text name of the owner of the application.
* `homepageURL`: The URL of your application.
* `details`: We recommend using this field to explain to the user why you need to have account access.
* `token`: The token
* `tokenName`: The name of the token that will show up in Canvas settings.
* `tokenID`: ID of the token, should be stored inside a cookie or database for Application API calls.
* `site`: Partial URL of the site that called the register function.
