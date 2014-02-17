## pagination
https://github.com/backbone-paginator/backbone-pageable
Ou
https://github.com/backbone-paginator/backbone.paginator

## Validation
Passer à une validation par promesse, voir le fichier mixin de **Backbone.Validation**.
```JavaScript
// Trigger validated events.
  // Need to defer this so the model is actually updated before
  // the event is triggered.
  //Return a promise of the validation.
  return new Promise(function promiseValidation(resolve, reject) {
    model._isValid ? resolve(model) : reject(result.invalidAttrs);
  });
```

## Generator
[Generate view](https://github.com/paulmillr/scaffolt)