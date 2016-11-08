We will use this library for validation inputs on client's side: [Validate.js]( https://validatejs.org/)

It's very simple and supports a lot of default validation rules and custom validators.

Example of use you can found in `/app/js/controllers/LoginController.js`

First of all, we need to create validation rule set:

``` js
const constraints = {
	email: {
		presence: {
			message: 'Пожалуйста, введите e-mail'
		},
		email: {
			message: 'Неправильный формат e-mail'
		}
	},
	password: {
		presence: {
			message: 'Пожалуйста, введите пароль'
		}
	},
};
```

After that we just need to call `validate` function with 2 parameters: data source and rules

``` js
let errors = validate(data, constraints);
```

Thats all, we will have all validation errors in one object