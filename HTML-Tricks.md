CanvasTools includes a few features that administrators and teachers can utilize by just adding simple HTML.
### Content only visible with CanvasTools
***
If your content on Canvas requires a CanvasTools API function or you need the user to have CanvasTools, simply add:  
```
<p class="hidden canvastools">This message will only appear with CanvasTools</p>
```
to your HTML. This content will only show up if the user has CanvasTools. You can also have the opposite effect if you want to tell the users where to install CanvasTools or give them a notice they need to install it. Simply use this HTML:
```
<p class="canvastools">This content requires CanvasTools and it looks like you don't have it installed. <a href="https://jczstudios.github.io/canvastools/">Install it in a few seconds!</a></p>
```