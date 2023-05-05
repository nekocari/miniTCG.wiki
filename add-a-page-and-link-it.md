# How to add a new page

## Follow these steps to add a new page

1. Put your **new file** somewhere in the `/app/views` folder. Note, that each language has it's own sub folder!  
Include just the content of your page. The application will add the header and footer template.

2. Add a **new method in a controller** class file, e.g. `/app/controllers/pages.php`, which is mostly intended for static pages.
In this file you'll find a template method at the bottom for you to copy, paste and edit, or you can copy it from here:  
`public function action() { Layout::render('folder_within_views/your_page.php'); }`  
    - change `action` to be a unique method name within the class file
    - change the path `folder_within_views/your_page.php` so it points to your file **within** the views folder.  
      Instead of `app/views/en/folder/page.php` simply write `folder/page.php`.

3. Add a new route 

   * __v0.1__  
Open `/routing.php`. Within the file you'll also find this example code, with explanation.  
`Routes::addRoute('IDENTIFIER','URL','controller','action');`
      - `IDENTIFIER` is the key which is used for links and has to be unique
      - `URL` is the address you enter in your browser, to view the page
      - `controller` is the name of the class in lowercase, you added your action to, in step 2.
      - `action` is the method name you chose in step 2.

    * __v1.0 and higher__  
Login to the app as an admin and go to administration > application > routing. 
Add a new route and set the following values:
      - `Identifier` is the key which is used for links and has to be unique
      - `URL in browser` is the address you enter in your browser, to view the page
      - `Controller Class Name` is the name of the class, you added your method to, in step 2. _This field is case-sensitive!_
      - `Method within Controller` is the method name you chose in step 2. 
      - `Request Method` choose between get, post or get|post. Get enables the page to be accessed directly by entering the URL in the browser address field. Post enables it, so you can send form data to it. By choosing get|post it enables both.

If everything is set up correctly, you should be able to access your new page using set URL.

## Link to your new page

To link to your page you can use `ROUTES::getUri('IDENTIFIER');` which returns the URL, so you can change it in the routing settings later on, without having to update your links manually.