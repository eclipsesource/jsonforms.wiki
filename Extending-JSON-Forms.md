# Render architecture

**_Disclaimer_:** This is only a draft, it's likely things change. Nevertheless it should give readers a good starting point.

Before we get started, it’s beneficial to explain how renderers in JSON Forms basically work. At the core we have instaces of `IRenderer`. A renderer is responsible for displaying a single UI schema element and also maintaining its state, if it has any (e.g. validation markers and the like). 

A renderer needs to conform to the following (preliminary) interface (TypeScript):

```Typescript
interface IRenderer {
  isApplicable(element: IUISchemaElement, schema: SchemaElement, schemaPath: string): boolean

  render(element: IUISchemaElement, subSchema: SchemaElement,  
         schemaPath: string, dataProvider: IDataProvider): IRenderDescription

  priority: number
}
```

All renderers need to be registered at the `RenderService`, which basically knows about all available renderers and is the entry point to actually `render` any form in JSON Forms.

When the `RenderService`’s `render` method is called it gets passed a UI Schema element (e.g. a Control) to be rendered. Additionally, it also receives the schema, the current schema path, if the UI schema element is a control, and the actual data. Then every registered renderer is checked whether it is able to render the current UI Schema element. If multiple renderers are applicable, the one with the highest priority is selected and triggered.

The `isApplicable` method determines whether the renderer is capable of rendering the current UI schema element. The current UI schema element hereby refers to the currently visited part of the UI schema since the whole UI schema is traversed in a depth-first fashion. 
If the UI schema element is a Control, i.e. whether it refers to a specific sub part of the schema via the control's `scope` property, the `isApplicable` method is also passed that specific sub part of the schema together with the according schema path.

Here’s an exemplary implementation of the `isApplicable` method taken from the default `IntegerControl`:

```Typescript
isApplicable(uiElement: IUISchemaElement, subSchema: SchemaElement, schemaPath: string):boolean {
  // note that the subSchema can actually be undefined!
  return uiElement.type == 'Control' && subSchema != undefined && subSchema.type == 'integer';
}
```

Note that the `subSchema` parameter may be undefined: that's the case if the current UI schema element has no `scope` property like it is the case with layouts, for instance.

When the most appropriate renderer has been selected by the `RenderService`, its `render` method will be called. render gets passed the same parameters as isApplicable as well as one additional parameter, which is the `DataProvider`. The `DataProvider` is responsible for maintaining the currently available data and also for asynchronously updating it, if required. For now it’s enough to know that we can grab the current data via its `data` attribute, but we’ll come back to it in a future blog post. 

The `render`'s method return type is an `IRenderDescription` object, which needs to have the following properties set:

* `type`: determines the type, which currently can be either `Control` or `Layout`
* `size`: a value ranging from 0 - 99 that determines how much horizontal space this widget should occupy, where `99` determines all available space
* `template` or `templateUrl`: the actual template HTML string to be rendered or a relative path to the file containing it

For controls (type `Control`), you need to set some more properties:
* `instance`: the instance to be rendered
* `schemaPath`: the schema path to the property which should be rendered. This will hence point to a specific property of the `instance`.
* `schema`: the overall schema

Because it seems likely to forget one of these properties when creating a control, JSON Forms also provides helper classes. One such class is the `RenderDescriptionFactory`. Below is an example that is taken from the implementation of the `IntegerControl`.

```Typescript
render(element:jsonforms.services.UISchemaElement, subSchema: SchemaElement, 
       schemaPath: string, dataProvider: jsonforms.services.IDataProvider) {

       var control =  RenderDescriptionFactory.createControlDescription(dataProvider.data, subSchema, schemaPath);
       control['template'] = 
       `<control>
          <input type="number" step="1" id="${schemaPath}"
                 class="form-control jsf-control jsf-control-integer" 
                 data-jsonforms-validation 
                 data-jsonforms-model/>
       </control>`;
       return control;
}
```

As you can see you only need to set the `template` property and you are good to go.
If looking at the template you might have noticed the `data-jsonforms-validation` and `data-jsonforms-model` attributes which you’ll need to add if you want validation support and databinding to work.

Armed with this knowledge let’s now implement our own custom control. Clone the seed project in order to have a ready-to-use AngularJS application that uses JSON Forms and install all relevant dependencies by executing 

```
git clone https://github.com/eclipsesource/jsonforms-seed.git custom-control-tutorial
cd custom-control-tutorial
bower install
```

The seed project comes pre-configured with two `schema.js` and a `ui-schema.js` Javascript files that contain the JSON schema and the UI schema respectively. 

The schema describes a User entity and features three basic data types and also contains a validation constraint `minLength`, which requires the `name` property to be at least three characters long.
The UI schema only consists of a `HorizontalLayout` with three Controls and is therefore left out here. In case you are interested nevertheless, have a look at the `js/ui-schema.js` file.

Let’s now create a custom control for the `name` property of a user. First we’ll need to execute `run` in order to register our control at the `RenderService` when the application is bootstrapping:

```JavaScript
app.run(['RenderService', 'RenderDescriptionFactory', function(RenderService, RenderDescriptionFactory) {
  // TODO
}]);
```

We inject the `RenderService` and the `RenderDescriptionFactory` which we'll both need as mentioned previously.  Next we define the outline of the control and register it at the RenderService:

```JavaScript
app.run(['RenderService', 'RenderDescriptionFactory', function(RenderService, RenderDescriptionFactory) {

    function MyControl() {
      return {
        priority: 100,
        render: function(element, subSchema, schemaPath, dataProvider) { ... },
        isAppplicable(element, subSchema, schemaPath) { ... }
      }
    }

    RenderService.register(new MyControl());
}]);
```

Since multiple controls will be applicable (the `StringControl` will also come in question), we need to set a higher priority than default control. User-defined controls should have set a priority >= 100, since 0 - 99 are reserved for the framework itself.

Let’s implement the last missing bits:

```Javascript

isApplicable: function (element, subSchema, schemaPath) {
  // check whether the schema path contains name
  return element.type == "Control" && schemaPath != undefined && schemaPath.indexOf("name") > -1;
}

render: function(element, schema, schemaPath, dataProvider) {
  var control = RenderDescriptionFactory.createControlDescription(dataProvider.data, schema, schemaPath);
  control['template'] = 
    '<control><input type="text" style="background-color: #3278b3; color: #8dd0ff"' +    
           'class="form-control" data-jsonforms-model data-jsonforms-validation /></control>';
  return control;
}
```

The `isApplicable` method checks whether the UI schema element is of type `Control` and whether the `schemaPath` contains `"name"`  as a fragment. If it does we know that the control is responsible for display a user's name.

The `render` method is pretty standard and is actually based on the default `StringControl`. The only aspect that differs from the default implementation are additional style attributes that set a background and foreground color.

That's basically it. Open the `index.html` of the jsonforms-seed project and you should see your custom control in action. 
