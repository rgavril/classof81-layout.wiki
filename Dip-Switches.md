# DIP Switches
In order for the layout to be able configure DIP Switches, it will modify your Final Burn Neo config file. 

## FBNeo Config File Option
There is a specific Layout Option where you need to specify the full path to your fbneo config file. In order to access it, hit 'TAB' in attract mode to open the Config menu and go to:

```
Displays -> Your Display Name -> Layout Options -> FB Neo Config File
```

## DIP Switch Definitions
Each game needs a *DIP Switch Definition* file that specify it's dip switches and valid values. There are a limited number of games that I play and have defined templates for them. If your favorite game is not in my list, it's not very hard to create a new definition.

Definition files are located within the class of 81 layout folder, in this location:
```
/modules/fbneo-dipswitches/<romname>.nut
```

## Create DIP Switch Definitions
### Format
You can look over the existing files to get an idea of the format. It's a json like file but it has the word *return* at the beginning of it, check out how it looks for [mspacman](https://github.com/rgavril/classof81-layout/blob/main/modules/fbneo-dipswitches/mspacman.nut).

### Templates
If you want to build a file for your game, you don't need to start from zero. I've created some templates based on mame.xml that you can use for a starting point. You can find them in the git repository in the [helpers/dipswitches/templates](https://github.com/rgavril/classof81-layout/tree/main/helpers/dipswitches/templates) folder.

Download the template on you computer and place it in the */modules/fbneo-dipswitches/* and modify it to match fbneo dipswitches.

### Names and Values
You can find out the name and value of FBNeo dip switches by running you game in Retroarch and going to :
```
Quick Menu -> Core Options -> DIP Switches
```

Check the names and options from there and modify the template to match them exactly.
