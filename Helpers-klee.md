# Chargement des helpers klee
## url_helper.js
In the app/lib directory, there is a file url_helper.js, its role is to generate and parse urls calling the methods:
### generateUrl
```
var urlHelper = require('../lib/url_helper');
var url = urlHelper.generateUrl('rootName', {param1: "nom", param2: "nom2"}); 
//url = '#rootName/?param1=nom&param2=nom2'
```
### parseUrl

## form_helper.js
Allow the user to bind a model backbone to a html form, using ```data-name``` attribute. It uses data-* html5 attribute, to match model property.
### Backbone model
```
// Backbone model model
module.exports = Backbone.Model.extend({
    defaults: {
    	id: undefined,
    	startDate: undefined,
    	endDate: undefined,
    	name: undefined,
    }
});
```

### Html form
```
<form>
  <input name="inputName" data-name="id"/>
</form>
```

