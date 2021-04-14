# How to add a new page

## Follow these steps to add a new page

1. Put your **new file** somewhere in the `/views` folder.  
Just the Content. The application will add the header and footer template.

2. Add a **new method in a controller** class file e.g. `controllers/pages.php`, which is mostly intended for static pages.
In this file you'll find a template method at the bottom for you to copy, paste and edit, or you can copy it from here:  
`public function action() { Layout::render('folder_within_views/your_page.php'); }`  
    - change `action` to be a unique method name within the class file
    - change the path `folder_within_views/your_page.php` so it points to your file **within** the views folder.  
      Instead of `views/folder/page.php` simply write `folder/page.php`.

3. Add a new route in `/routing.php`. Within the file you'll also find this example code, with explanation.  
`Routes::addRoute('IDENTIFIER','URL','controller','action');`
    - `IDENTIFIER` is the key which is used for links and has to be unique
    - `URL` is the address you enter in your browser, to view the page
    - `controller` is the name of the class in lowercase, you added your action to, in step 2.
    - `action` is the method name you chose in step 2.

If everything is set up correctly, you should be able to view your new page, when entering the URL from step 3 in your browser.

## Link to your new page

To link to your page you can use `ROUTES::getUri('IDENTIFIER');` which returns the url, so you can change it in the `/routing.php` later on, without having to update your links manually.