## Domains definitions
A domain has many attributes: 
- **type**: Javascript type _boolean_, _number_, _string_.
- **validation**: An array of the validation attributes with the following types: _regex_, _number_, _string_, _function_
Example:
```json
{
 "DO_LABEL_30": {
  "type": "string",
  "validation": [{
    "type": "string",
    "options": {
      "maxLength": 30
    } 
  }]
}
```

## The validation
### Object structure
The validation has to have the following structure: 
```javascript
{
 'type': 'validationType', //number, string, date, function, string, regex.
 'value': valiationValue, //Optional but when need it is the value of the validator
 'options': {'opt1': opt1Value, 'opt2': opt2Value, label: "property.name"} //Optional as its name says.
}
```
### number
The number mean the property has to be a number, it will go through a `isNaN` function after a cast into a int value with the + operator.
This validation takes the following options:
- **max**: The maximum value authorize
- **min**: The minimum value authorize.
```javascript
{"type":"number", "options": {"min": 1, "max": 30}}
```
### string
The string validation will check that the property is a string.
It takes the following options:
- **minLength**: The minimum length options, has to be an integer.
- **maxLength**: The maximum length options, has to be an integer.
Example of declaration: 
```json
{"type":"string", "options": {"minLength": 1, "maxLength": 30}}
```
### regex
This validation will takes the regex define into the **value** field and apply the following to test if the property value match the _Regex_: `regexValue.test(propertyValue)`.
Note that regex takes no options.

Example of declaration: 
```json
{"type":"regex", "value": /^[a-zA-Z0-9][a-zA-Z0-9-]{1,61}[a-zA-Z0-9]\.[a-zA-Z]{2,}$/ }
```


### function
```javascript
//Define a function.
function(propertyValue, options){
  return prop === true;
}
```
## Example
```json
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