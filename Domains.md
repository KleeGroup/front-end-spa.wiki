## Domains definitions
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
    "type": "name",
    "value": "date"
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