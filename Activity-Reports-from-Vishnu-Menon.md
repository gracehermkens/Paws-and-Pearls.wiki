Issues: There are no issues to report.

### Customization - Code Female Skin Color Selection

- 2 Hours
- Made it so selected the file on the character select renders the character of the same type in game, with placeholder assets.
- Refactored player files to the player directory with the schema `player/[gender]/skin[number]/[Direction][frame].png`
- Edited `Player.java` `CustomScreen.java` and created `Global.java`

### Study Timer - Draw Numbers for Timer Interface

- 1 min
- Reviewed Task. Numbers are drawn.
- June 3rd, 2024 @ 10:53 PM: moved to `In Done`

### Study Timer - Draw Skin Color Squares

- 1 min
- Reviewed task. Squares are in asset folder.
- June 3rd, 2024 @ 10:53 PM: moved to `In Done`

### Study Timer - Draw Timer Box

- 1 min
- Reviewed task. Timer box in asset folder.
- June 3rd, 2024 @ 10:53 PM: moved to `In Done`

### Study Timer - Draw Timer Interface

- 1 min
- Reviewed task. Timer interface in asset folder.
- June 3rd, 2024 @ 10:53 PM: moved to `In Done`

### NPC Functionality - Draw Sprites for Cat NPC

- 1 min
- Reviewed Task. Works as intended.
- June 3rd, 2024 @ 10:53 PM: moved to `In Done`

**Signatures:**

* Vishnu Menon `vvm33`
* Grace Hermkens `gh438`
* Brooke Brooks `bib26`
* Savannah El-Haron `sae65`


# May 20, 2024 - May 26, 2024

### Study Timer - Timer in Interface

- \~7 Minutes
- \-Edited `TimerInterface.java`, created `timer[0-9].png` (as placeholders)
- Added the timer display to the timer menu in addition to the came
- May 23rd, 2024 @ 12:02 PM: moved to `In Review`

### Study Timer - Start/Stop Button

- \~10 minutes
- `CafeScreen.java`
- Added a start/stop button to the timer, that toggles if the timer ticks or not. Used the system developed in the previous task to speed up work
- May 23rd, 2024 @ 11:53 AM: moved to `In Review`

### Study Timer - Reset Button

- \~110 minutes
- `TimerInterface.java` and `CafeScreen.java`
- Added a reset button to the timer that sets its time to zero, including a way to detect what buttons are pressed and made the timer appear on the table instead of in the corner
- May 23rd, 2024 @ 11:52 AM: moved to `In Review` (Started work an hourish before class)

**Signatures:**

* Vishnu Menon `vvm33`
* Grace Hermkens `gh438`
* Savannah El-Haron `sae65`
* Brooke Brooks `bib26`

# May 13, 2024 - May 19, 2024

### Study Timer - Code Appearance of Timer Interface

- \~60 minutes
- `TimerInterface.java`
- Added functionality to the timer and updated the dummy function to work as a reset for the timer. Added text that specifies that the timer is a pomodoro timer, and made the reset button play a jingle to let the user know the timer did something. Main time sink was trying to figure out how to get a line of code to repeat every second as opposed to every frame.
- May 17th, 2024 @ 4:19 PM: moved to `In Review`

### Study Timer - Code Appearance of Timer Box

- \~60 minutes
- Added `timeico.png` and `TimerInterface.java`
- Made a clickable timer box that runs a dummy function that prints "debug func" when clicked with a timer icon. Refactored Some code
- May 17th, 2024 @ 3:12 PM: moved to `In Review`

**Signatures:**

* Grace Hermkens `gh438`
* Brooke Brooks `bib26`
* Savannah El-Haron `sae65`
* Vishnu Menon `vvm33`

# May 6, 2024 - May 12, 2024

### NPC Functionality - Code Animations for Bunny NPC (from: `In-Progress`)

- \~124 minutes
- Made the default NPC a bunny that animates according to their walk sprites in the direction they are facing
- Bunny does not animate if not moving
- Mainly edited `NPC.java` but refactored the `bunny*.PNG` files in `resources/`. Renamed `bunnyBackNeutral.PNG` to `bunnyBack1.PNG` and copied it to `bunnyBack3.PNG`. Renamed `bunnyBackL.PNG` to `bunnyBack2.png`. Renamed `bunnyBackR.PNG` to `bunnyBack4.png`. Renamed `bunnyCustomer.PNG` to `bunnyFront1.PNG` and copied it to `bunnyFront3.PNG`. Renamed `bunnyFrontL.PNG` to `bunnyFront2.png`. Renamed `bunnyFrontR.PNG` to `bunnyFront4.png`. Renamed `bunnyRight1.PNG.PNG` to `bunnyRight1.PNG`
- May 8st, 2024 @ 8:50 PM: moved to `In Review`

**Signatures:**

* Vishnu Menon `vvm33`
* Grace Hermkens `gh438`
* Brooke Brooks `bib26`
* Savannah Elharon `sae65`

# April 29, 2024 - May 5, 2024

## Activity Report

### Interaction with Machine/Kitchen - Appearance of Drink (from: `In-Progress`)

- \~80 minutes
- Made it so creating a drink places one on the counter
- When giving a drink to the NPC, the machine is reset and this tracks with the drink on the counter!
- Mainly edited `CafeScreen.java` and `MachineInterface.Java`
- May 1st, 2024 @ 6:38 PM: moved to `In Review`

### NPC Functionality - Spawn Another NPC (from: `In-Progress`)

- \~40 minutes
- Made an NPC enter when one leaves
- Has their spawn time be randomly varied
- Made it so NPC distance to the counter influences linearly the random time
- Edited `CafeScreen.java`
- May 1st, 2024 @ 5:02 PM: moved to `In Review`

**Signatures:**

* Vishnu Menon `vvm33`
* Grace Hermkens `gh438`
* Brooke Brooks `bib26`
* Savannah El-Haron `sae65`

# April 22, 2024 - April 28, 2024

## Activity Report

### Customization Bell Sound (from: `In-Progress`)

- 1.1 Hours
- Made it play a bell noise when the NPC walks in
- Made the NPC walk in after walking out after a random delay from 8-12 seconds
- Edited `NPC.java` and `CafeScreen.java`. Also added `bell.ogg` and the attribution file `bell.ogg.attribution`

### Player Movement Code for Collision (from: `In-Progress`)

- 1 Hour
- Added collision bounding the Player inside the room as well as around the table, including a little divet for the player to make drinks in.
- Mainly edited `Player.java`
- April 25th, 2024 @ 1:29 PM: moved to `In Review`

**Signatures:**

* Vishnu Menon `vvm33`
* Savannah El-Haron `sae65`
* Grace Hermkens `gh438`
* Brooke Brooks `bib26`

# April 15, 2024 - April 21, 2024

Issues: There are no issues to report, although I was a bit short on time these two weekends on account of back-to back hackathons. (DragonHacks & [CodeFest](https://github.com/humboldt123/touch-grass/))

## Activity Report

### NPC Functionality NPC Emotion (from: `In-Progress`)

- 1 Hour
- Made the cat customer heart react to whenever you give it a drink
- Mainly edited `CafeScreen.java`
- April 21th, 2024 @ 9:49 PM: moved to `In Review`

**Signatures:**

* Vishnu Menon `vvm33`
* Brooke Brooks `bib26`
* Savannah El-Haron `sae65`
* Grace Hermkens `gh438`

# April 8, 2024 - April 14, 2024

Issues: There are no issues to report

## Activity Report

### NPC Functionality NPC Accepts Drink (from: `In-Progress`)

- 1 Hour
- Made it so that when you click on an NPC it accepts the drink (by deleting it from the machine) and leaves the cafe.
- Mainly edited `CafeScreen.java`
- April 14th, 2024 @ 11:48 AM: moved to `In Review`

**Signatures:**

* Vishnu Menon `vvm33`
* Savannah El-Haron `sae65`
* Brooke Brooks `bib26`
* Grace Hermkens `gh438`

# April 1, 2024 - April 7, 2024

Issues: I was really busy as I was working on a paper but we just published so I should be free (paper linked here https://arxiv.org/abs/2404.04752)

## Activity Report

- N/A (Built the burndown chart)

**Signatures:**

* Savannah El-Haron `sae65`
* Brooke Brooks `bib26`
* Vishnu Menon `vvm33`
* Grace Hermkens `gh438`

# March 4, 2024 - March 10, 2024

Issues: There are no issues to report

## Activity Report

- N/A (Edited the video for our final presentation)

**Signatures:**

- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`

# February 26, 2024 - March 3 , 2024

Issues: There are no issues to report

## Activity Report

### Interaction with Machine/Kitchen "Code Creation of Drink" (from: `In Progress`)

- 5 hours
- Finished code completion of drink task according to acceptance criteria. I added a machine to the cafe (currently placeholder art) that when clicked opens a menu that allows the user to create a drink by moving items from an inventory to the menu.
- Added files `InterfaceItem.java`, `Machine.java`, `MachineInterface.java`
- Added resources `placeholder_a.png`, `placeholder_b.png`, `placeholder_c.png`, `machine_interface.png`
- March 3, 2024 @ 12:51 AM: moved to `In Review`

### Interaction with Machine/Kitchen "Draw Cup For Drink" (from: `In Review`)

- 30 seconds
- Moved Grace's task to `Done` as it meets the acceptance criteria.
- March 2, 2024 @ 2:20 PM: moved to `Done`

### Player Movement "Code Player Movement" (from: `In Review`)

- 2 Minutes
- Moved Brooke's task to `Done` as it meets the acceptance criteria.
- March 2, 2024 @ 2:20 PM: moved to `Done`

### Game Screen "Add Furniture Layer" (from: `In Review`)

- 2 Minutes
- Moved Savannah's task to `Done` as it meets the acceptance criteria.
- February 29, 2024 @ 12:11 PM: moved to `Done`

### Game Screen "Code Spawn NPC" (from: `In Review`)

- 2 Minutes
- Moved Savannah's task to `Done` as it meets the acceptance criteria.
- February 27, 2024 @ 12:18 PM: moved to `Done`

**Signatures:**

- Vishnu Menon `vvm33`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`
- Grace Hermkens `gh438`

# February 19, 2024 - February 25, 2024

Issues: There are no issues to report

## Activity Report

**Signatures:**

- Vishnu Menon `vvm33`
- Grace Hermkens `gh438`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`

# February 12, 2024 - February 18, 2024

Issues: There are no issues to report

## Activity Report

### Title Screen "Draw Title for Title Screen" (from: `In Review`)

- 2 Minutes
- Moved Grace's task to `Done` as it meets the acceptance criteria (title screen visible)
- February 15, 2024 @ 11:17 AM: moved to `Done`

**Signatures:**

- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Grace Hermkens 'gh438'
- Savannah El-Haron `sae65`

# January 5, 2024 - February 11, 2024

Issues: There are no issues to report

## Activity Report

### Title Screen "Draw Title for Title Screen" (from: `In Review`)

- 2 Minutes
- Moved Grace's task back to `To-Do` as it does not meet the acceptance criteria.
- February 8, 2024 @ 12:42 PM: moved to `To-Do`

**Signatures:**

- Vishnu Menon `vvm33`
- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`

# January 29, 2024 - February 4, 2024

Issues: There are no issues to report.

## Activity Report

### Base Code "Setting up base code for the game" (from: `To-Do`)

- 40 Minutes
- I initialized a boilerplate project with LibGDX so we can begin work in Java (created files `.gitignore`, `build.grade`, `core/build.gradle`, `core/src/Main.gwt.xml`, `core/src/info/vivime/bobacafe/Game.java`, `desktop/build.gradle`, `desktop/src/info/vivime/bobacafe/DesktopLauncher.java`, `gradle.properties`, `gradle/wrapper/gradle-wrapper.jar`, `gradle/wrapper/gradle-wrapper.properties`, `gradlew`, `gradlew.bat`, `html/build.gradle`, `html/src/info/vivime/bobacafe/GdxDefinition.gwt.xml`, `html/src/info/vivime/bobacafe/GdxDefinitionSuperdev.gwt.xml`, `html/src/info/vivime/bobacafe/client/HtmlLauncher.java`, `html/webapp/WEB-INF/web.xml`, `html/webapp/index.html`, `html/webapp/styles.css`). I added a small greeting image (`assets/technical_difficulties.png`) to let the user know they have successfully launched the program.
- February 3, 2024 @ 9:14 PM: moved to `Review`

**Signatures:**

- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`
- Grace Hermkens `gh438`