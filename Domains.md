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