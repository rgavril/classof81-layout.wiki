# DIP Switches
In order to read and write dip switches, the layout script will modify your _FinalBurn Neo_ config file. It will need to know where the config file is located and have write access to it.

## FBNeo Config File Option
To specify the location of the _FinalBurn Neo_ config file, you need to modify a _Layout Option_ in _AttractMode_. After enabling the theme, hit _TAB_ to open the _Config_ options and go to:

```
Displays -> Your Display Name -> Layout Options -> FB Neo Config File
```

## DIP Switch Templates
Games require a template file that lists the dip switch names and possible values. Templates are created for limited number of games, the ones I was interested in. For other games, it's easy to create a new template.

DIP Switch Template files are located within the theme layout folder, in this location:
```
/modules/fbneo-dipswitches/<romname>.nut
```

## Creating DIP Switch Templates
You can look over the existing files to get an idea of the format. It's a JSON like file but it has the word *return* at the beginning of it. Here is an example for [mspacman](https://github.com/rgavril/classof81-layout/blob/main/modules/fbneo-dipswitches/mspacman.nut).

There are some [auto generated templates](https://github.com/rgavril/classof81-layout/tree/main/helpers/dipswitches/templates), based on _mame.xml_, that you can use as a starting point. Download the one you're interested in, place it in the DIP Switch Template folder and modify it.

The auto generated templates contain names and values that are extracted from _MAME_ and they don't always match the names and values used by _FinalBurn Neo_. You can find out the exact names and values used by _FinalBurn Neo_ by running you game in _RetroArch_ and going to:
```
Quick Menu -> Core Options -> DIP Switches
```
