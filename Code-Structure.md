# General Information

## MVC Concept

The application is based on the MVC concept, which stands for Model, View and Controller.

- **Models** are the Objects, like a Member or a Card.  
- **Controllers** contain the logic.  
- And in the **Views** you will find what will be displayed on the page.  

These files can be found within the "app" folder.

## Object oriented

The application uses mostly objects. Especially for the key features.  
The Object class files are the Models and can be found in "app/models/"

## Where is the HTML?

The output is found in the Views. These files are separated by language, in subfolders within "app/views/".  
Each language gets its own view files, to make it more flexible.  
But that also means, that if you change a view, you will have to apply those changes to same views in other languages, if you use more than one language.
