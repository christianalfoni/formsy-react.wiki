For nested inputs to a form, use the `mapInputs` function.

In Coffeescript, this would look like this:

```coffeescript
mapInputs: (inputs) ->
  member:
    email: inputs.email
    first_name: inputs.first_name
    last_name: inputs.last_name
```

For background, see this [issue](https://github.com/christianalfoni/formsy-react/issues/76)