Let's suppose you want 

         <input type="text" data-rule-mycheck="xyz"/>

Here is a sample code

		$.validarium.addMethod(
			'mycheck',  // same as the data-rule-xxxx
			function(value, element, key) {
				if (!value) {
					return false;
				}
				// do something here with value (the element value), element (the actual element) of key (the value of the data-rule, in this case xyz
				return true;
			}, 
			'Invalid mycheck.', // error message
			['onblur', 'onsubmit'] // events that trigger this check.
		);
