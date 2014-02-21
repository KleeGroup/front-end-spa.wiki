## Domains definitions
A domain has many attributes: 
- **type**: Javascript type _boolean_, _number_, _string_.
- **validation**: An array of the validation attributes with the following types: _regex_, _number_, _string_, _function_

### number
The number sould have .

### string

### regex
Define .
### function
```
//Define a function.
function(propertyValue, options){
  return prop === true;
}
```
## Example
```JavaScript
"DO_ENTIER": {
  "type": "number",
  "validation": [{
    "type": "regex",
    "value": "^\\d+$",
    "options": {}
  }],
},
"DO_DATE": {
  "type": "date",
  "validation": [{
    "type": "date"
  }]
},
"DO_LABEL_30": {
  "type": "string",
  "validation": [{
    "type": "string",
    "options": {
      "maxLength": 30
    } 
  }]
},
"DO_CUSTOM": {
  "type": "date",
  "validation": [{
    "type": "function",
    "value": function(propertyValue, options){
      return prop === true;
    }
  }]
},
```