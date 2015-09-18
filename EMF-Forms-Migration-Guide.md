#EMF Forms Migration Guide

Make sure to read both [EMF Forms](http://eclipsesource.com/blogs/tutorials/getting-started-with-EMF-Forms/) and [JSONForms](https://github.com/eclipsesource/jsonforms/wiki/Getting-Started) “Getting started” tutorials to understand the following topic and setup for both frameworks.

Both frameworks are mighty constructs which fulfill the same need in two different worlds: Generating an User Interface based on a UI Schema and Data Schema

In this tutorial we will create a bridge from EMF Forms to JSONForms. This enables us to:
* use EMF Forms as a View-Model editor for JSONForms
* convert existing Ecore and EMF Forms view models to the web

But, first, we'll need to take care setting up the development environment.

## Preparations

### Installing Eclipse

First, we'll need to download Eclipse and install the Bridge Tooling. For this purpose we'll use the latest [Eclipse Mars Modeling Edition](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/SR1-RC2/eclipse-modeling-mars-1-RC2-win32.zip). Extract the archive and start Eclipse. When started, go to

> Help > Install New Software

![Menu for installing new software](images/install-new-software.png)

Add this [Update Site URL](http://download.eclipse.org/ecp/releases/releases_target_18/180_M1) and make sure to select 'Group items by category'. You should see the EMF2Web category. 
Activate the checkbox and press _Next_. Accept the EPL and click _Finish_. If prompted with a Security Warning, press _OK_. When the installation is finished, Eclipse will ask to restart. Please confirm to do so.

### Cloning the JSONForms seed project

TODO

## How-to

We're set. We'll now need a EMF Forms View Model which can be exported. We'll use the EMF Forms 'Make it happen' example model here. To create the example project, go to

> New > Examples > EMF Forms > Make it happen: view model

and follow the wizard. When finished, you'll have three additional projects in your workspace. In the `org.eclipse.emf.ecp.makeithappen.viewmodel` project, open the context menu of your `viewmodels/User.view` model (right-click) and select 

> EMF Forms > Export to JSONForms.

![JSONForms export entry](images/emf2web-context-menu.png)

To understand what happens behind the scenes remember that each view has a “Root EClass”. The exporter generates a JSON Schema for that EClass as well as  a JSONForms UI Schema for the selected view.

The JSON Schema Generator traverses all EStructuralFeatures of the corresponding EClass and generates a property for each one of them. Since JSONSchema uses a simpler set of attributes (number, integer, string and boolean) the Ecore datatypes are mapped to these types. Other referenced EClasses are embedded into the JSON Schema directly. Since this leads to a problem with circular references, all references which are pointing back to the original EClass are removed. 

The JSONForms UI Schema Generator traverses all elements of the given view generating each control with a reference to the corresponding datatype in the JSON Schema.

But enough of the theory, let’s continue the example. After you selected the Export to JSONForms action from above, an exporter wizard shows up.

![EMF Forms to JSONForms Wizard](images/emf2web-wizard.png)

1. The type of the generated model. The type is of the form EClass.name + Model/View

2. The location where this generated schema will be saved to. By selecting Browse you can choose a workspace or filesystem location

3. By checking this option, the generated JSON data will be wrapped in JavaScript files according to the JSONForms seed project

4. The generated JSON Schema. If you want to change or edit the generated file just edit the conent of this textbox.

For this example please check the optional “Wrap in JavaScript example” to wrap the generated schemas for the JSONForms seed project. For “UserModel” select the location of the “schema.js” file and for “UserView” select the location of the “ui-schema.js” of the JSONForms seed project.

Now let’s startup the JSONForms application and let’s look at the result.

![Rendered form](images/emf2web-rendered-form.png)

You are encouraged to play around with the View model and re-export it as often as you want. If you have any questions or problems you can either [open an issue](https://github.com/eclipsesource/jsonforms/issues/new) or drop us a mail at `info@jsonforms.org`.