This page lists the rules for screens.

**Setting up**
- Every screen has to be in its separate folder.
- The folder has to be named the same as the scene file. (the global scene will look for it that way)
- The default theme for the game is: ```global_graphics/game_theme.tres```.

**Swithching screens**
- Use the ```set_screen("[ScreenName]")``` function of ```GlobalStuff```. (acces to that node mentioned below)
- The previously active screen will get deleted through ```call_deffered()```.
- If you need to quit the game pass ```""``` as the name of the screen.

**Global variables**
- All global variables shared by multiple screens are managed using the ```GlobalStuff``` node.
- This node is always accesible using ```get_parent()``` in the root node of the screen.
- Never touch the ```_[variable_name]``` variable, instead use the ```[variable_name]``` one.
- The ```GlobalStuff``` node always emits the ```[variable_name]_changed``` signal when something sets a global variable.
- If you need to add a global variable, ask VB, as he's the keeper of ```GlobalStuff.tscn``` and everything, that belongs to it.

**Handling quit requests**
- If you want your screen to handle the user closing the window, add a ```handle_quit_request()``` func in the root node of your screen.
- If you don't do so, the game will save the global variables and close on its own.