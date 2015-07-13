# Getting started

In this tutorial we'll demonstrate how JSONForms can be integrated into an existing AngularJS application and how it eases the development process of web forms. We’ll create a simple form for a user based on a JSON schema and a custom UI schema. The rendered result will be bound to the underlying model by making use of Angular’s two-way-databinding. At the end we’ll change the UI schema to demonstrate the benefits of the declarative approach.

So, let’s get started. First of all, please clone this github repository:

[https://github.com/edgarmueller/jsonforms-seed.git](https://github.com/edgarmueller/jsonforms-seed.git)

This repository contains a basic JSONForms project template to get you started. It contains an `index.html,` CSS stylesheets as well as an `app.js` file containing the application logic. The `index.html` specifies all relevant dependencies as well as some boilerplate HTML. To retrieve all dependencies we’ll use Bower. If you don’t have bower yet installed (or never heard of it) please follow [these instructions](http://bower.io/) to install it. Then, navigate to the cloned repository and execute the following command from with your shell:

`bower install`

This will install all relevant dependencies.

Now open the `js/app.js` file. You’ll see that the controller already contains a predefined controller called `MyController` with a schema describing a user. In this example we’ll use a stripped-down version of the schema we outlined last time, where a user has only four properties: name, age, gender and birth date. To extend this project template with forms that allow to show and edit instances of users, we’ll add the UI schema to the controller describing our form and bind it to schema. You can just copy and paste the UI schema into the controller for now. Writing schemas by hand shouldn’t happen very often, since we will provide tooling for creating UI schemas, but it is beneficial to know that the UI schemas are just regular JSON.

```javascript
app.controller('MyController', ['$scope', function($scope) {

  // [..] 
  // schema and data definition

  $scope.uiSchema = {
     "elements": [
       {
         "type": "HorizontalLayout",
         "elements": [
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "Control",
                  "label": "Name",
                  "scope": {
                    "$ref": "#/properties/name"
                  }
                },
                {
                  "type": "Control",
                  "label": "Age",
                  "scope": {
                    "$ref": "#/properties/age"
                  }
                }
              ]
            },
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "Control",
                  "label": "Height",
                  "scope": {
                    "$ref": "#/properties/height"
                  }
                },
                {
                  "type": "Control",
                  "label": "Gender",
                  "scope": {
                    "$ref": "#/properties/gender"
                  }
                }
              ]
            }
         ]
       }
     ]
   };
}
```

The layout above can be best illustrated with this image:

![Example layout](http://eclipsesource.com/blogs/wp-content/uploads/2015/07/image00.png)

As one might expect, the `VerticalLayout` layouts all its children vertically while the `HorizontalLayout` orders its children horizontally.

Having the UI schema, all there is left to do, is to wind things up. This happens via the usage of a custom directive provided by JSONForms. Open the index.html and replace the TODO comment with this line:

```html 
<jsonforms schema="schema" ui-schema="uiSchema" data="data"/>
```

The `schema` and `ui-schema` attributes specify the (data) schema and the UI schema to be generated, respectively. The `data` attribute specifies the JSON instance that should be bound to the generated form. Note that JSONForms makes use of Angular two-way-databinding for the data attribute, hence the underlying model will change while editing the form. 
Also, you might have noticed the `jsf` class attribute in the div that wraps the `jsonforms` element in the template. Setting this CSS style (which is part of the `jsonforms.css`) is crucial for every JSONForms application since it is needed to layout the generated form. 

Once the `jsonforms` directive has been added, you can already run this example and try out the generated form. Open the `index.html` in a browser and you should see the following page. You can perform any changes within the form and the actual data which is visualized as a JSON object will update.

![Generated form](http://eclipsesource.com/blogs/wp-content/uploads/2015/07/image03.png)

If we now want to rearrange the form, for instance, to align all elements vertically, we can do so by changing a single line in the UI schema. Change the type property of the top-level element from `VerticalLayout` to `HorizontalLayout` and you’ll see the form pictured beneath.

![Generated form with different layout](http://eclipsesource.com/blogs/wp-content/uploads/2015/07/image01.png)

This should give you a good impression about why one would like to use JSONForms: Changes to the UI are easy to be made and HTML templates don’t have to be touched. Also, once tooling support for creating UI schemas is available, writing complex forms will be a lot less time-consuming.

You are encouraged to play around with the UI schema and move elements around. We would be happy abount any feedback.

In the next blog post, we’ll have a look at how JSONForms can be integrated with REST services.
















