In order to be able to display your first page you need to perform differents actions:
- Create a [model](http://backbonejs.org/#Model) which represents the data you want to display and the actions you might want to perform.
- Create a [view](http://backbonejs.org/#View) for your page which use your model
- Create a template for your view. The templating language we will use is [Handlebars](http://handlebarsjs.com/)

We will take as an example the problem of displaying a contact on a screen, and a list of contact.
A contact has the following attributes: 
- FirstName
- LastName
- Email


## Define the model
A model has to extend an existing Backbone.Model which could be the default Backbone.Model.
```JavaScript
var ContactModel = Backbone.Model.extend({
  default: {
    firstName: undefined,
    lastName: undefined,
    email: undefined
  },
  name: function displayFirstNameLastName(){
    return this.get('firstName') + ' ' + this.get('lastName');
  }
});
```