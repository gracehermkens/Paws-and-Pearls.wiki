# May 27th - June 2nd, 2024

Issues: there are no issues to report.

##### Title Screen - Insert Background for Title Screen - From To Do

5 minutes

I added some code for adding the background for the title screen. I used Savannah's drawing (`titleScreenFinal.png`) as the texture and drew it before the title. I added this code to the `TitleScreen.java` file. It was really simple to add this layer.

May 27th, 2024, 4:37 moved to `In Review`

##### Customization - Draw Different Skin Color Female - From To Do

155 minutes

I drew/recolored the base female character with the different skin color options (`femaleSkinTone1.png`, `femaleSkinTone2.png`, `femaleSkinTone3.png`, `femaleSkinTone4.png`, `femaleSkinTone5.png`, and `femaleSkinTone6.png`). I had to do around 30 minutes' worth of research in order to get good shades of blush for each corresponding skin tone. All of the drawings are uploaded in the `Assets/player/female/skin#/as Front1.png (changed pathing)` folder. 

May 28th, 2024, 10:11 moved to `In Review`

##### Customization - Code Custom Screen - From To Do

20 minutes

I created the `CustomScreen.java` class to serve as the customization screen of our game. I edited some code in the `TitleScreen.java` so that when the user clicks it will prompt the custom screen instead of the base game. For now, I made it so that when you click on the custom screen, it takes you to the main game. 

May 29th, 2024, 3:15 moved to `In Review`

##### Customization - Code Skin Color Option Appearance - From To Do

135 minutes

I coded the appearances of the base characters, skin color options, and the selection button in the `CustomScreen.java` file. It took a lot longer than expected because I struggled to find the coordinates of each of the skin colors. I had to use print statements to find each of the coordinates in order to create boundaries for the selections. For now, the skin color selections only print confirmation statements, but later on, the actual base characters will change accordingly. 

May 29th, 2024, 7:43 moved to `In Review`

##### Customization - Draw Different Skin Color Male - From To Do

45 minutes

I drew/recolored the male base character to match the different skin tones. All of them are committed as `Front1.png`. They are committed to the `Assets/player/male/skin#/as Front1.png`. The skin folder includes all the temporary animation sprites for the player, so this kind of organizing was the most fitting. 

May 30th, 2024, 12:57 moved to `In Review`

##### Player Movement - Draw Animation Sprites - From In Review

10 minutes

I reviewed Savannah's drawings for the player movement animation sprites. They are draw really well, and just super cute in general!! I love the art style, and it fits the game perfectly. Overall, it meets the acceptance criteria

June 4th, 2024, 6:10 moved to `Done`

**Signatures:**
- Grace Hermkens `gh438`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`

# May 20th - May 26th, 2024

### Activity Report

Issues: there are no issues to report.

##### Study Timer - Drawing Timer Box - From To Do

145 minutes

I drew a timer/clock that will display the countdown or timer set by the player. The base clock (`baseClock.png`) will be set on top of the counter (84 by 70 pixels). I also drew pixel art versions of the numbers 0-9 (30 by 35 pixels) that will be used in the clock to display time (`clock0.png`, `clock1.png`, `clock2.png`, `clock3.png`, `clock4.png`, `clock5.png`, `clock6.png`, `clock7.png`, `clock8.png`, and `clock9.png`). All of the images are uploaded to the `Assets` folder.

May 22th, 2024, 12:44 moved to `In Review`

##### Study Timer - Code Appearance of Timer Box - From In Review

15 minutes

I reviewed Vishnu's code for implementing the timer and having it appear on the game screen. The drawing of the timer appears on the counter, and it looks really good. There is a slight bug where it is drawn after the machine interface, so when you open the machine the timer still shows a layer on top of it. To fix this quickly, I just changed the order in which the interfaces were drawn and it fixed it (edited `CafeScreen.java`). Overall, this was coded well and efficiently. It meets the acceptance criteria.

May 23rd, 2024, 4:19 moved to `Done`

##### Customization - Draw Screen for Custom Page - From To Do

165 minutes

I drew the based customization screen (`customScreen.png`) which will be where the player picks their character and can change their skin color. The border is decorated while still leaving the middle of the screen empty. In the space, the male and female characters will be displayed along with the color options. I made it fit with the theme of the game, and it is also 800 by 600 pixels in size. The drawing is uploaded to the `Assets` folder.

May 23rd, 2024, 8:44 moved to `In Review`

##### Customization - Draw Skin Color Squares - From To Do

130 minutes

I drew the different skin color options as boxes (`skinColor1.png`, `skinColor2.png`, `skinColor3.png`, `skinCorlor4.png`, `skinColor5.png`, and `skinColor6.png`) so that the player can customize their character. Also relating to the customization, I drew the selection button (`custonSelect.png`) for the screen. For when the play selects on one of the characters, I drew a white outline of each of the options that will display and show which one is selected (`customOutlineF.png` and `customOutlineM.png`) All of the drawings are uploaded to the `Assets` folder.

May 25th, 2024, 1:33 moved to `In Review`

##### Study Timer - Draw Numbers for Timer Interface

55 minutes

I drew the numbers for the timer interface that are 100 by 160 pixels (`timer0.png,` `timer1.png`, `timer2.png`, `timer3.png`, `timer4.png`, `timer5.png`, `timer6.png`, `timer7.png`, `timer8.png`, and `timer9.png`). I also redrew the dots that go between the numbers and reuploaded the machine interface drawing (`machineInterface.png`). I had to edit some code in the `TimerInterface.java` to fix the layout and coordinates of the numbers. All of the drawings are uploaded to the `Assets`.

May 26th, 2024, 8:46 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`
- Vishnu Menon `vvm33`

# May 13th - May 19th, 2024

### Activity Report

Issues: there are no issues to report.

##### NPC Functionality - Code Animations for Bunny NPC - From In Review

10 minutes

I reviewed Vishnu's code for the Bunny NPC walk animations. It works very well and is written accurately and efficiently. As the bunny walks, it cycles through the images by changing the image name that is being drawn. It meets the acceptance criteria and overall came out really good!

May 16th, 2024, 12:31 moved to `Done`

##### Title Screen - Replace Old Title with New Title Image - From To Do

45 minutes

I replaced the old `titlescreen2.png` with the new one that I drew called `titleScreen.png`. The design is very similar, but it is just drawn with the pixel art style to fit the game more. I updated the image path in `TitleScreen.java` with the new image name.

May 17th, 2024, 4:49 moved to `In Review`

##### Study Timer - Draw Timer Interface - From To Do

85 minutes

I drew the timer interface pop-up, `timerInterface.png` (in `Assets`), that will be used to display the timer in the game. I gave it a purple theme and also drew buttons on the image representing the pause/play and the rest button. Later on, if we have time, I can add a button for changing the time, but for now, this is the base interface. The timer should display in the middle of the screen above the button.

May 19th, 2024, 12:41 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`

# May 6th - May 12th, 2024

### Activity Report

Issues: there are no issues to report.

##### Interaction with Machine/Kitchen - Exit Button - From In Review

5 minutes

I reviewed Savannah's code for the exit button in the machine. It works well where when the button is clicked, the machine interface will close/disappear. It meets the acceptance criteria and the code itself is written cleanly and efficiently.

May 6th, 2024, 3:27 moved to `Done`

##### Customization - Draw Dining Furniture Decorations - From To Do

145 minutes

I drew decorations/table toppings for the dining furniture. I drew two tablecloths (`orangeTableCloth.png`, `orangeTableClothBack.png`, `greenTableCloth.png`, and `greenTableClothBack.png`). I also drew flower vases for as decorations (`flowerVase1.png` and `flowerVase2.png`). I made the colors match the theme and drink options.

May 7th, 2024, 5:39 moved to `In Review`

##### Interaction with Machine/Kitchen - Replace Temp with Drinks - From To Do

75 minutes

I coded the final drink appearance for the counter. When the user finishes making a drink, it will appear on the counter ready to be given to a customer. I edited the 'MachineInterface.java', 'Counter.java', and 'CafeScreen.java' files in order to get this to work. I essentially created a new texture that would be updated in the Machine Interface and then drawn in the Counter class. The texture is updated based on the inputs that the user enters (lots of conditional statements) I also scaled up the drink slightly so that it is more visible on the game screen.

May 9th, 2024, 6:01 moved to `In Review`

##### Title Screen - Draw Background for Title Screen - From In Review

5 minutes

I reviewed Savannah's drawing for the title screen background. It is super cute and really fits the theme well. The colors and aesthetic are also very cute. It is drawn very well, and it meets the acceptance criteria.

May 9th, 2024, 6:10 moved to `Done`

**Signatures:**

- Grace Hermkens `gh438`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah Elharon `sae65`

# April 29th - May 5th, 2024

### Activity Report

Issues: there are no issues to report.

##### Game Screen - Draw Dining Furniture - From To Do

240 minutes

I drew two dining tables (`rightDiningTable.png` and `leftDiningTable.png`) with corresponding chairs. The chair image names represent which table it is at along with the order of the chairs from left to right (`rightChair1.png`, `rightChair2.png`, `leftChair1.png`, and `leftChair2.png`). It took me a long time to draw the dining furniture because I spent around 60 minutes just researching different furniture angles and styles that would best fit our game's aesthetic. I also scrapped and redrew this multiple times which also contributed to the time spent on this drawing. Each image is 800 by 600 pixels which is the same as our game, so the furniture should layer on the game screen very easily.

May 1st, 2024, 12:01 moved to `In Review`

##### NPC Functionality - Draw Another NPC - From To Do

60 minutes

I drew a new bunny NPC (`bunnyCustomer.PNG`) to act as another customer. I drew it with the same style and dimensions as the cat customer. It is a drawing of a cute gray bunny. The sprites and drawings of the different angles will come later with a different task.

May 2nd, 2024, 11:16 moved to `In Review`

##### Customization - Code Bell Sound - From In Review

5 minutes

I reviewed Vishnu's task of coding the bell sound when the NPC walks in. When I ran the game, as soon as the NPC walked in a cute bell sound played. I also reviewed his code itself and it was written efficiently. It meets the acceptance criteria.

May 2nd, 2024, 11:21 moved to `Done`

##### Interaction with Machine/Kitchen - Reset Button - From In Review

5 minutes

I reviewed Brooke's task of coding the reset button. It works very well and returns the used inputs back to their original spot. It also resets the appearance of the final drink. The code is also very clean and efficient. It meets the acceptance criteria.

May 2nd, 2024, 11:27 moved to `Done`

##### NPC Functionality - Draw Order for Speech Bubble - From To Do

40 minutes

I drew the orders for the speech bubbles. There is a combination of the tea and topping for each drink in the name format of teaToppingInitialOrder.png (`thaiBOrder.png`, `thaiMOrder.png`, `taroBOrder.png`, `taroMOrder.png`, `melonBOrder.png`, `melonMOrder.png`). The dimensions are 40 by 40 pixels and these images should be randomized and shown layered on the speech bubble to display the NPC's order.

May 2nd, 2024, 12:21 moved to `In Review`

##### Game Screen - Add Dining Furniture - From In Review

5 minutes

I reviewed Brooke's code for adding in the dining furniture. It looks really good and the positioning is perfect. It also meets the acceptance criteria, and her code is very good.

May 3rd, 2024, 4:27 moved to `Done`

##### NPC Functionality - NPC Order Appearance - From In Review

10 minutes

I reviewed Brooke's task and code for randomizing the order images. After playing around with it, I saw that it works perfectly by displaying random drink orders. The image layers on the speech bubble and it appears when the npc walks to the counter. I think the sizing of the speech bubble can be edited, but that can come in a later task. Overall, it is very good and it meets the acceptance criteria.

May 3rd, 2024, 4:46 moved to `Done`

##### NPC Functionality - Draw Sprites for Bunny NPC - From To Do

270 minutes

I drew the sprites for animating the bunny NPC's walk. I spent around 60 minutes just researching different walking animations and testing out different angles. In all honesty, I am not too satisfied with how the side profiles turned out, but this can be fixed at a later date once the animation is at least coded. So, I drew the front walking sprites (`bunnyFrontL.png` and `bunnyFrontR.png`) for each leg that takes a step. I also drew the back walking sprints (`bunnyBackNeutral.png`, `bunnyBackR.png`, and `bunnyBackL.png`), and I drew both the left and right side profiles/positions for the bunny's walk (`bunnyLeft1.png`, `bunnyLeft2.png`, `bunnyLeft3.png`, `bunnyLeft4.png`, `bunnyRight1.png`, `bunnyRight2.png`, `bunnyRight3.png`, and `bunnyRight4.png`). I want to eventually correct the drawings to truly fit the walking, so I will ask some friends for advice. I also want to see the code and animation so I can truly make it smoother. All of the drawings are in our `assets` folder.

May 5th, 2024, 9:49 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Savannah El-Haron`sae65`
- Brooke Brooks `bib26`
- Vishnu Menon `vvm33`

# April 22nd - April 28th, 2024

### Activity Report

Issues: there are no issues to report.

##### Customers Express Emotion - Speech Bubble Reactions - From In Review

15 minutes

I review Vishnu's task of having the NPCs or customers express emotion after receiving the drink. For now, the NPC just displays a heart in the speech bubble after being clicked on, so the code itself needs some work. It is a good start to the task, and our team plans on separating the task into smaller features. I will be moving this task back to To Do as it does not meet all of the acceptance criteria.

April 25th, 2024, 11:42 moved to `To Do`

##### Interaction with Machine/Kitchen - Debug Input - From To Do

55 minutes

I debugged and fixed our Boba Machine. I edited code in the `MachineInterface.java` class which is in our interfaces folder. Before, the user could input two tea bags or two toppings causing multiple drawing layers of the teas and toppings. To fix this issue, now the user is only allowed to enter one tea bag and one topping. If the user tried to, the ingredient input would just return to the original place. I edited the handlelift() method for this and just added additional conditional statements to the existing cases to make this work.

April 26th, 2024, 6:58 moved to `In Review`

##### Interaction with Machine/Kitchen - Debug Final Drink - From To Do

70 minutes

I debugged and fixed our Machine. I edited code in the `MachinceInterface.Java` class which is in our interfaces folder. I made it so that once the user creates a valid drink (one topping and one tea ingredient) the inputs will lock. This will make it so the user won't be able to change the final drink until we later on implement the reset button.

April 26th, 2024, 7:41 moved to `In Review`

**Signatures:**

- Savannah El-Haron `sae65`
- Vishnu Menon `vvm33`
- Grace Hermkens `gh438`
- Brooke Brooks `bib26`

# April 15th - April 21st, 2024

### Activity Report

Issues: there are no issues to report.

##### Interaction with Machine/Kitchen - Code Final Drink Appearance - From To Do

45 minutes

I added more code to the Machine Interface class that will check to see if one topping and one tea input are added and then will complete the drink with a straw and lid. I just used more if statements and created new textures to get this done. If you move any of the inputs after the straw and lid appear, they will still stay there. But, this can be changed and improved on in the future.

April 18th, 2024 11:58 moved to `In Review`

##### Interaction with Machine/Kitchen - Code Topping Layers - From To Do

120 minutes

I added more code to the Machine Interface class that will check the inputs and display the corresponding topping layers. When the user drags any of the drink toppings, the cup will change based on the kind of topping. There needs to be some more debugging done because two tea bags and toppings are still allowed to be entered, but besides that, the cup now fully displays the tea and topping layers.

April 18th, 2024 11:17 moved to `In Review`

##### Interaction with Machine/Kitchen - Code Tea Layers - From To Do

60 minutes

I added more code to the Machine Interface class that will check the inputs and display the corresponding tea layers. So, when the user drags any of the tea bags, the cup will change based on the kind of tea bag entered. I used a variety of cases to check each of the inputs. The ingredients are still displayed in the cup just for us developers to test and debug, but they will be removed later.

April 18th, 2024 9:06 moved to `In Review`

##### Interaction with Machine/Kitchen - Change Input to Big Cup - From To Do

185 minutes

I changed the coordinates for the input positions. Currently, the first position is in the middle of the cup and the second one is right below that. I struggled and overthought this task a lot, but I realized sooner rather than later how easy of a change this was. The appearance of the images in the cup will be replaced with the corresponding tea or topping later in another task. But, for now, the inputs now go into the cup that is in the middle.

April 18th, 2024 6:46 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`
- Vishnu Menon `vvm33`

# April 8th - April 14th, 2024

### Activity Report

Issues: there are no issues to report.

##### Interaction with Machine/Kitchen - Draw Cup for Machine - from To Do

125 minutes

I drew the base cup that will be displayed in the machine (`machineCup.png`). It is just an empty cup that players will get to drag items into. It will be placed in the middle of the machine pop-up above the inventory/ingredient slots. The design can be altered depending on the team's opinion and vision for the machine interface.

April 9th, 2024, 12:43 moved to `In Review`

##### Interaction with Machine/Kitchen - Draw Layered Tea/Toppings for Drink - from To Do

50 minutes

I drew a tea layer (`ThaiTea.png`) and a boba topping layer (`Boba.png`) that will be used and displayed in the machine as the player is making the drinks. The layers will be added as the player enters ingredients into the cup.

April 9th, 2024, 11:56 moved to `In Review`

##### Interaction with Machine/Kitchen - Figure out Coordinates for Cup - from To Do

75 minutes

I added the updated machine cup layer to our Boba machine. So, I created a new cup texture, and drew it on top of the machine. It appears in the middle of the machine. I had to reupload the images for the cup because the files were corrupted. I also upscaled the image by a third to fit the machine better.

April 11th, 2024, 12:16 moved to `In Review`

##### NPC Functionality - NPC Accepts Drink - From In Review

5 minutes

I reviewed Vishnu's task of having the NPC leave the cafe once accepted the drink. For now, the player has to click on the NPC to hand the drink over. The code works well where the NPC will leave once clicked on. More will be added to this code where the drink is passed to the NPC, but for now, the code works as intended.

April 11th, 2024, 12:27 moved to `Done`

##### Interaction with Machine/Kitchen - Draw Final Cup for Machine - From To Do

40 minutes

I drew a lid layer (`machineCupLid.png`) and a straw layer (`machineCupStraw.png`) for the final cup. After the player, puts the correct ingredients in the cup, these layers should appear on the cup to indicate that the drink is done. The colors of the lid and straw will be changed at a later date, but for now, it just fits the basic aesthetic.

April 11th, 2024, 1:56 moved to `In Review`

##### Customization - Add Music - from In Review

5 minutes

I reviewed Brooke's code for adding music to the cafe. The music plays when the player starts the game after getting past the title screen, and it plays indefinitely for now. It adds a really cute and personal touch to the game. It meets the acceptance criteria, and the code is made very well.

April 11th, 2024, 5:06 moved to `Done`

**Signatures:**

- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`
- Vishnu Menon `vvm33`
- Grace Hermkens `gh438`

# April 1st - April 7th, 2024

### Activity Report

Issues: there are no issues to report.

##### Interaction with Machine/Kitchen - Draw UI for Machine - From To Do

140 minutes

I drew a new design for the boba machine (`machineInterfaceRedesign.png`). The color scheme is pink in order to fit with the aesthetic of the game while still maintaining the functionality of the original machine interface. The large empty cup will later be layered on top of this pop-up image, so there is space in the middle of the picture for the cup to added. I also changed the image in the code for the machine interface.

April 4th, 2024, 9:56 moved to `In Review`

**Signatures:**

- Grace Hermekns `gh438`
- Savannah El-Haron `sae65`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`

# March 4th - March 10th, 2024

### Activity Report

Issues: There are no issues to report.

##### NPC Functionality - Code NPC Movement - From In Review

5 minutes

I reviewed Brooke's code for the movement of the NPC. Since we don't have the order interaction complete, the NPC just moves from the door to the counter and then returns if E is pressed. It is very cute and works well. The code also looks neat and well-written.

March 7th, 2024, 11:15 moved to `Done`

**Signatures:**

- Grace Hermkens `gh438`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`

# February 26 - March 3rd, 2024

### Activity Report

Issues: There are no issues to report.

##### NPC Functionality - Draw NPC Speech Bubble - From To Do

45 minutes

I drew the art for the speech bubble (`speechBubble.png`) that would appear when customers order and react to drinks. I also drew three options for reactions: waiting (`speechBubbleDotDotDot.png`), positive (`speechBubbleHeart.png`), and negative (`speechBubbleSad.png`). The images are 40 by 40n pixels and should display above the NPC's head.

February 27, 2024, 12:40 moved to `In Review`

##### Interaction with Machine/Kitchen - Draw Cup for Drink - From To Do

5 minutes

I fixed the issue after having my images reviewed. I readjusted the dimensions for the cup and deleted the drafts from before. The new empty cup (`emptyCupFinal.png`) is 32 by 32 pixels and will be used in the machine for the game.

February 27, 2024, 12:48 moved to `In Review`

##### Game Screen - Code Spawn of Character - from To Do

35 minutes

I coded the spawning of the player character where the image appears behind the counter of the cafe screen. I did this by creating the player class and setting the position of the image by referring to the parent and cafe screen classes. Overall, it came out well, but the sizing of the actual image might need to be revisited.

February 27, 2024, 12:44 moved to `In Review`

##### NPC Functionality - Code NPC Movement - from In Review

5 minutes

I reviewed Brooke's code for the movement of the NPC. It is super cute, but it uses the WASD keys which are going to be reserved for the player's movement. The NPC is supposed to move on its own to the counter.

February 29, 2024, 11:21 moved to `To Do`

##### NPC Functionality - Code NPC Order Interaction - from To Do

65 minutes

I coded the appearance of the speech bubble and dot dot dot image for when the NPC walks up to the counter. I added this code to the NPC class. There is currently no drink image, so I was unable to code the appearance of that. So, this task may be revisited and needs to have more added to it. For now, once the NPC walks to the counter, a speech bubble will appear along with "..." to indicate that it is ordering.

March 3, 2024, 7:40 moved to `In Review`

##### Interaction with Machine/Kitchen - Draw Ingredients - from To Do

45 minutes

I drew the ingredients that go into the machine: tea bag and toppings. For now, I kept it basic and drew a tea bag (`thaiTeaIngredient.PNG`) that represented one of the complete drink drawings. I also drew a boba topping (`bobaIngredient.PNG`). Both of the images are 16 by 16 and should fit within the dimensions of our bubble tea machine.

March 3, 2024, 8:40 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`
- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`

# February 19 - February 25, 2024

### Activity Report

Issues: I ran into some issues with the empty cup drawing due to the pixel size. The transparency and dimensions weren't coming out properly because it was too small. Otherwise, there are no other issues to report.

##### Game Screen - Draw Kitchen Furniture - From To Do

110 minutes

I drew the basic Kitchen Furniture (`kitchenFurniture.png`) including the main counter and back counter. This will be used to have the machine sit on top of it and where customers and the player can walk towards. I used very basic colors so that more customization can come later.

February 22, 2024, 10:02 moved to `In Review`

##### Interaction with Machine/Kitchen - Draw Cup for Drink - From To Do

40 minutes

I drew a draft of the basic cup for the boba drinks (`emptyCup.png`). I also drew an example of the drink itself which is the filling inside the cup (`drinkExampleDraft.png`). I intended to have the image be 10 by 10 pixels, however, it was too small to come out properly.

February 25, 2024, 9:39 moved to `In Review`

##### Game Screen - Draw Base Cafe background - From In Review

3 minutes

I reviewed Savannah's drawing of the cafe background. It was very well drawn, and it is perfect for our game! It is the right dimensions. Overall, it is super cute.

February 25, 2024, 8:54 moved to `Done`

##### Game Screen - Set Game Screen - From In Review

5 minutes

I reviewed Savannah's code for setting the background of the game. It is efficient and works as intended. So, now when the game boots, the new drawing of the cafe background displays.

February 25, 2024, 9:48 moved to `Done`

**Signatures:**

- Grace Hermkens `gh438`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`
- Vishnu Menon `vvm33`

# February 12 - February 18, 2024

### Activity Report

Issues: There are no issues to report.

##### Title Screen - Click to Start - From In Review

5 minutes

I reviewed Brooke's code for the Click to Start function of our Title Screen. It works perfectly and efficiently transitions from the title screen to a temporary screen.

February 15, 2024, 11:15 to `Done`

**Signatures:**

- Vishnu Menon `vvm33`
- Grace Hermkens`gh438`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`

# February 5 - February 11, 2024

### Activity Report

Issues: There are no issues to report

##### Title Screen - Draw Title for Title Screen - From To Do

90 minutes

I reclaimed this task to edit and work on the title screen after hearing feedback/reviews from my group. I redesigned the title by featuring the title, "Paws & Pearls", in bubble letters. I kept the design simple since the majority of the color/pattern will come in the background of the title.

February 10, 2024, 5:22 moved to `In Review`

**Signatures:**

- Grace Hermkens `gh438`
- Vishnu Menon `vvm33`
- Savannah El-Haron `sae65`
- Brooke Brooks `bib26`

# January 29 - February 4, 2024

### Activity Report

Issues: There are no issues to report

##### Title Screen - Draw Title for Title Screen - To Do

80 minutes

I drew the concept for the Title Screen (`gametitledraft1.png`). It is a boba drink with little animals as boba. The pink background in the image is temporary. Also, I will adjust the scaling by the next time we meet. I am open to changes in colors, design, etc for the title.

February 4, 2024, 6:27 moved to `In Review`

**Signatures:**

- Vishnu Menon `vvm33`
- Brooke Brooks `bib26`
- Savannah El-Haron `sae65`
- Grace Hermkens `gh438`