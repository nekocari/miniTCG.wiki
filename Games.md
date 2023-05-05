# Version 1.0. and up
## Change waiting times 
* Login with your admin account
* Go to `administration > games > view list`
* Choose the game you want to edit
* Set the waiting time in minutes, or make it a daily game.

## How to add my own Game?

### Lucky Games
* Login with your admin account
* Go to `administration > games > add`
* Fill out the form
  * For `Type` choose 'lucky'
  * Define choices, either as texts, or by providing image paths
  * Define possible results
    * There has to be at least the same number of results as there are choices
    * But it is possible to have more results than choices
    * Result options are: `win-card:[NUMBER]` `win-money:[NUMBER]` `lost` (replace [NUMBER] with any positive integer)
  * Insert 'game_default_lucky' as `Routing Identifier`


# Version 0.1.

## Change waiting times
Open the game_settings.php in the app root folder.
What you need to change is the last value in the line, refering to the game you want to change: 
`'wait_minutes'=>30`  
The value in this example is 30, which means **30 minutes**.
Possible values are:
* positiv Integers - refering to minutes
* 0 - for no waiting time at all 
* false - game is playable only once per day (Note, that you do not have to put this in quotes, as it is a binary value.)



## How to add my own Game?

### Lucky Games

miniTCG provides a model class to let you create your own lucky games easily.

1. Add a new method within the gameController class for your new game
   Open controllers/game.php and scroll all the way down. Where there is a comment block, with short explanation of how to do it.

   `public function yourGameName() {`  
   `$game_key = 'YOUR_GAME_KEY'; // key will be needed in /game_settings.php`  
   `$description = 'YOUR TEXT HERE'; // text for game detail page`  
   `$choice_type = 'text'; // [text|image] currently only text is possible!`  
   `$choice_elements = array('CHOICE1','CHOICE2'); // user choices, add as many as you need`  
   `$possible_results = array('win-card:1','lost'); // possible results; NOTE: amount of choices and results needs to be the same!`  
   `// Don't change the line below!`  
   `$this->lucky_game($game_key, $description, $choice_type, $choice_elements, $possible_results);`  
   `}`  

   How use `$possible_results`?  
   The possible values are: `'win-card:0'`, `'win-money:0'`, `'lost'`  
   You can change the integer values of the first two result options to whatever you like, eg. 'win-money:250'.  
   The game model class will take care of the rest. :)

2. Add a route to `/routing.php`  
   see [How to add a new page](https://github.com/nekocari/miniTCG/wiki/add-a-page-and-link-it#how-to-add-a-new-page) Step 3!  

3. Add your game to `/games_settings.php`
   Open the game Settings file in the root folder of the app. You will find something like this:
   
   `define('GAMES_SETTINGS', array(`  
       `'lucky_number' => array('name'=>'Glückszahl', 'routing'=>'game_lucky_number', 'wait_minutes'=>30),`  
       `'head_or_tail' => array('name'=>'Kopf oder Zahl', 'routing'=>'game_head_or_tail', 'wait_minutes'=>false),`  
       `'trade_in' => array('name'=>'Tausch Mich', 'routing'=>'game_trade_in', 'wait_minutes'=>0)`  
   `));`  

   When adding a new line make sure to put ',' after the last existing entry!
   So it will look like this:  
   `'trade_in' => array('name'=>'Tausch Mich', 'routing'=>'game_trade_in', 'wait_minutes'=>0),`  
   `'YOUR_GAME_KEY' => array('name'=>'GAME NAME', 'routing'=>'GAME_ROUTING_IDENTIFIER', 'wait_minutes'=>WAIT_TIME)`  
   
   * `YOUR_GAME_KEY`: as you set it in step 1 when creating the method  
   * `GAME_NAME`: How it will be displayed on the Website
   * `GAME_ROUTING_IDENTIFIER`: as you set it in step 2 when adding the route
   * `WAIT_TIME`: see [Change waiting times](#change-waiting-times) above, for what the possible values are.
 