Include jQuery and Validarium js files:

```
<script src="jquery.js"></script>
<script src="jquery.validarium.js"></script>
```

Then apply Validarium to the form:

```html
<form>
    <input type="text" data-rules-required="true" />
    ....
</form>
<script>
$(document).ready(function() {
	$("form").validarium();
});
</script>
```

That's it. The list of _data-rules_ is at [[Home]].