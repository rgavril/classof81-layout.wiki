
To read and write DIP switches, the layout script modifies your FinalBurn Neo configuration file. It requires write access to this file.

### 1. Set the FBNeo Config Path

Specify the path to your FinalBurn Neo config file in AttractMode:

1.  Enable the theme.
    
2.  Press  **TAB**  to open the Config menu.
    
3.  Navigate to:  **Displays -> [Your Display Name] -> Layout Options -> FB Neo Config File**
    

### 2. Locate DIP Switch Templates

Games require a template file listing all available DIP switch options and values. Templates are located in your theme folder at:  `/modules/fbneo-dipswitches/<romname>.nut`

### 3. Create Custom Templates

If a template does not exist for your game, create a new one:

-   Existing templates offer a quick reference for the expected format (similar to JSON, but starting with the word  `return`).
    
-   Use auto-generated templates as a baseline by downloading a game file, placing it in the templates folder, and editing it.
    
-   Adjust option names and values to match FinalBurn Neo. Retrieve the exact names by launching the game in RetroArch and navigating to:  **Quick Menu -> Core Options -> DIP Switches**