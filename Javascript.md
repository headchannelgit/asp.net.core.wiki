#### 3. Javascript (jQuery)
 
- Dodaj biblioteki w bower.json
 
 ```json
	"jquery": "~3.1.1",
	"jquery-validation": "~1.16.0",
	"jquery-validation-unobtrusive": "~3.2.6"
```
- Dodaj script w contact.cshtml

	```html
	<script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
	<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
	...
	<div asp-validation-summary="ModelOnly"></div>
	...
	<span asp-validation-for="Name"></span>
	```
	
- Zmodyfikuj kontroler