# Commands
Here's a list with all the commands the bot responds.
| Command          | Sintax                                                                                                                   | Description                                                                                                        |
|------------------|--------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| [rualive](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#rualive)          | ?r.rualive                                                                                                               | Just a simple command to test if the bot is alive. If he bot is alive, it responds "Yes, I'm alive!"               |
| [create](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#create)           | ?r.[create\|c\|C] <name> [square_size=64] [url] [offset_x=0] [offset_y=0]                                                | Creates a scenario with the specified name                                                                         |
| [save](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#save)             | ?r.[save\|s\|S]                                                                                                          | Saves the scenario in json form to be loaded later. The json is posted in a dontpad url                            |
| [load](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#load)             | ?r.[load\|l\|L] [dontpad_url]                                                                                            | Loads the scenario from a dontpad url. If no url specified, the engine loads from the default url for this channel |
| [load_json](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#load_json)        | ?r.[load_json\|lj\|loadjson\|Lj] <json_str>                                                                              | Loads the scenario from a json                                                                                     |
| [add_character](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#add_character)    | ?r.[add_character\|ac\|addcharacter\|addchar\|add_char\|Ac] <name> <position_x> <position_y> [url] [size_x=1] [size_y=2] | Adds a character to the scenario                                                                                   |
| [remove_character](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#remove_character) | ?r.[remove_character\|rc\|removecharacter\|removechar\|remove_char\|Rc] <name>                                           | Removes a character from the scenario                                                                              |
| [move_character](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#move_character)   | ?r.[move_character\|m\|mc\|move_char\|movecharacter\|move] <name> <movement>                                             | Moves a character                                                                                                  |
| [roll](https://github.com/bruno963852/dtre/wiki/Commands-%5BENG%5D#roll)             | ?r.[roll\|r\|R] <roll> [target=0]                                                                                        | Makes a dice roll indicated by the sent string in dice roll notation                                               |
| help             | ?r.help [command]                                                                                                        | Shows a general help or a specific help for one of the commands                                                    |

## Misc Commands
These are random commands about random things that the bot respond to

### rualive
**aliases:** none

**parameters:** none

**description:** Just a simple command to test if the bot is alive.

**response:** message: ```"Yes, i'm alive!"```

## Scenario Commands

### create
**aliases:** c, C

**parameters:** 

* **name**: str 
the name of the scenario  
* (optional) **image_url**: str
the url off the background image for the scenario to be created
* (optional) **square_size_pixels:** int -> Defaut: 60
the size in pixels for the squares of the map
* (optional) **offset_pixels_left:** int -> Default: 0
offset in pixels from the left side of the image to start making the squares
* (optional) **offset_pixels_top:** int -> Default: 0
offset in pixels from the top side of the image to start making the squares
	
**description:**
Creates a scenario with the specified name

Examples:  
```
?r.c mydungeon  
?r.c "just a bridge" https://i.imgur.com/G5kc4QX.jpg 45 17 17
```

![example01](https://raw.githubusercontent.com/bruno963852/dtre/master/img/screenshot_dtre_1.png)

**response:** The map of the scenario. If only the name is passed, the default map is created
    
![example02](https://raw.githubusercontent.com/bruno963852/dtre/master/img/screenshot_dtre_4.png)
    
### save
**aliases:** s, S

**parameters:** none

**description:**

Saves the scenario in json form to be loaded later

Examples:  
```
?r.s
?r.save
```
**response:** The json of the scenario

Ex: 
```json
{"name": "teste", "map": {"image_url": null, "offset": [0, 0], "square_size": 64}, "characters": [{"name": "zezo", "token": {"position": [8, 2], "image_url": "https://i.pinimg.com/originals/f1/77/53/f177537621e9225d22b87f3269afb901.jpg", "frame_url": "image/files/default_token_frame.png"}}, {"name": "g3", "token": {"position": [15, 4], "image_url": "https://starfinderwiki.com/mediawikisf/images/thumb/8/8d/Space_goblin.jpg/250px-Space_goblin.jpg", "frame_url": "image/files/default_token_frame.png"}}]}
```
### load_json

**aliases:** lj, Lj

**parameters:** none

**description:**

Loads the scenario from a json

Examples:  
```
?r.l {"name": "teste", "map": {"image_url": null, "offset": [0, 0], "square_size": 64}, "characters": [{"name": "zezo", "token": {"position": [8, 2], "image_url": "https://i.pinimg.com/originals/f1/77/53/f177537621e9225d22b87f3269afb901.jpg", "frame_url": "image/files/default_token_frame.png"}}, {"name": "g3", "token": {"position": [15, 4], "image_url": "https://starfinderwiki.com/mediawikisf/images/thumb/8/8d/Space_goblin.jpg/250px-Space_goblin.jpg", "frame_url": "image/files/default_token_frame.png"}}]}
```

**response:** The loaded scenario

![example03](https://raw.githubusercontent.com/bruno963852/dtre/master/img/screenshot_dtre_5.png)

### load

**aliases:** l, L

**parameters:** 
* (Optional)**dontpad_url**: Dontpad url containing the json to be loaded

**description:**

Loads the scenario from a json

Examples:  
```
?r.l http://dontpad.com/dtre_scenarios/720610147814211605/720610147814211608/
?r.l
```

**response:** The loaded scenario

## Character Commands

### add_character
**aliases:** ac, addcharacter, addchar, add_char, Ac

**parameters:**
* **name**: Name of the character
* **position_x**: position for the character token in the map on the x axis (from left)
* **position_y**: position for the character token in the map on the y axis (from top)
* **url**: url of the image to be used as token (The image will be resized and cropped to a circle and put in 
a frame)
* (Optional) **size_x**: the size in map squares of the token in the x axis (not supported yet, omit this parameter)
* (Optional) **size_y**: the size in map squares of the token in the y axis (not supported yet, omit this parameter)
	
**description:**

Adds a character to the scenario

Examples:  
```
?r.ac goblin 3 4 https://starfinderwiki.com/mediawikisf/images/thumb/8/8d/Space_goblin.jpg/250px-Space_goblin.jpg
```

**response:** The scenario with the added token

![example05](https://raw.githubusercontent.com/bruno963852/dtre/master/img/screenshot_dtre_2.png)
### remove_character
**aliases:** rc, removecharacter, removechar, remove_char, Rc

**parameters:**
* **name**: Name of the character

**description:**

Removes a character from the scenario

Examples:
```
?r.rc goblin
```

**response:** The scenario without the removed token
    
### move_character
**aliases:** m, mc, move_char, movecharacter, move, M

**parameters:**
* **name**: Name of the character
* **movement**: the movement of the character as described in the command description
	
**description:**
Moves a character
The movement is defined by directions separated by spaces,
the directions can be the orthogonal (u = up, l = left, d = down, ur = righ) or
any combination of two orthogonal direction to form a diagonal (ex: ul for up-left)

Examples:
```
?r.m valkor l lu l lu l l
```

**response:** The scenario with the token moved

[![example06](https://raw.githubusercontent.com/bruno963852/dtre/master/img/screenshot_dtre_3.png)

## Dice Rolling Commands
###roll
**aliases:** r, R
**parameters:**
* **roll**: The dice roll in dice notation
* (Optional) **target**: The target value

**description:**
Makes a dice roll indicated by the sent string in dice roll notation xdy±z, where "x" is the quantity of dice, "y" is how many faces the dice have and you can add or subtract a modifier "z"

Examples:
```
?r.r 1d20+10 15
?r.r 2d8+5
```
**response:** The result of the roll, with all the details.