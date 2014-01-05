## How do I get the Validarium object after it was initialized?
Easy: `$("form").validarium();` will return it. Take care because it is a list (because your query may have multiple forms), so you most likely would want something like

```
var validarium = $("#myform").validarium()[0];
```

## How do I get my callback called on form submission?
Use `settings.submitHandler`:

```
$(form).validarium({
	invalidHandler: function(frm, validarium) {
		....
	},
	submitHandler: function(frm, validarium) {
		....
	},
});
``` 

If you have already initialized Validarium, you can do something like

```
var validarium = $('#myform').validarium()[0];
validarium.settings.submitHandler = function(form, validarium) { ... };
```