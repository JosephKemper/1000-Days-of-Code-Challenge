# Saturday, 17 October, 2026
## Drone Movement Bug
What was happening with the first attempt of getting the lane grid set up was a two fold problem. 
1. The box collider system was overly complex and introduced problems with physics causing the colliders to be offset. 
2. The drone was being moved to exactly where the collider was at. 
Point 2 is why the lane grid seemed to disappear. The drone was being moved to the middle of the lane grid instead of keeping the lane grid in front of the drone. 
This means that whatever solution I create will need to have two things:
1. An in game (invisible) object for the player to tap/click on
2. A second point for where the player drone (i.e. the camera) to move to. 
Thus the problem I have right now, is the script moves the drone to the object I am clicking on, and that is creating the problem. I will also need to get whatever I am trying to click on set up properly. 
From further research, I think that using a UI button element will work the best for what the player clicks on. I just need to research strategies to figure out where the player moves to, which will need to be far enough behind the lane grid to keep it visible. 
## Possible solution to bug:
Add an empty game object to the structure that makes up the lane, and mark it as the place the drone moves to. Position it far enough back from the lane, to leave the lane visible to the player. 

# Monday, 19 October 2026
## UI Setup notes
While looking at the initial set up for the UI following AI instructions, I don't think it is heading in the right dirction. I got two buttons in and found a problem. The following along with a few screenshots is what I fed the AI
Either I'm doing something wrong, not quite got everything done, or we're heading in the wrong direction. Not all lanes will be visible on the play area at the same time. The buttons are supposed to be the lanes, and that means that if sized properly, it should be possible to not even see some of the buttons (lanes) if you were in the right lane. For example, if you were in lane 7, (once I have everything set up properly) you should not be able to see any of the top lanes (lanes 1, 2, and 3) or any of the right lanes (lanes 3, 6, and 9). 
From the initial buttons I created they are going to be all on screen, and all stuck at the top. 
The ideal for this game is that you click on the actual physical lane you want to move to and then click on it again and that will let you fire.
For this purpose I turned the original lane grid created (which I previously temporarily disabled) back on to detail the goal. Those blue lines visible in the play area, show what the player would see. Ideally, where you see the two red lines at, will be the whole play area, and the lanes will extend well beyond the visible play area. This means a few things:
1. We have the Canvas the wrong size. 
2. We need to put something to ensure that the buttons can actually go beyond the edge of the screen. 
To reiterate, there are not supposed to be separate visible buttons that you click on. The lanes themselves that the player will fly through are supposed to be the buttons. These will have the player ship moving through them along with various drops and obstacles.  
Thinking about this further, I've been previously making the lanes square and thinking about how to take up a huge amount of screen real-estate with UI layers, but if I make the lanes rectangular, then that can get the same thing accomplished by making it so that when held in Profile mode, and in a corner, you do not see the lanes on the opposite sides. 
I think I got the AI on the same page with me. 
Now, I just need to figure out how to let Unity let me get the UI bigger than the screen size and how to get it set up properly. 
From fidgeting with the button size I think I need to adjust some other settings. 
Right now, I'm set to scale with screen size, and no matter how I adjust the screen match mode, I can't get the buttons to go beyond the screen size. I'm guessing that is because of the Scale with Screen Size option. 
There are two other options in that same UI Scale Mode dropdown and I'm guessing it's one of those. 
Looking at the options on the other two, it seems to have far too many factors to figure out through trial and error. I certainly could but a little research can speed things up a lot. So, time to do some research. 

## Button Alignment Research
Decided on Constant Pixel size for LaneGrid. When placing buttons found that the only place they ever go is below the others. Need to research how to adjust button placement. Also, it does not seem to let me move them. 

# Tuesday, 20 October, 2026
## Customizing Buttons
I started to get the Buttons customized in appearance. First thing I deleted all but the first button, and then got I got the button to be transparent. I then got rid of the text from it. 
To make the button invisible, I had to open the color selections option and then under RGB color options turn the A to 0. Now, I need to figure out how to add an edge to the buttons. 
Deleted all but the base button. 
Learned about the Fill center option in the image options of the button. Left it as the default size for the edge as that was about the size I wanted for the edge. Got the colors set to what I wanted them to be. 
Recreated all 9 buttons from the template button. 

# Wednesday, 21 October, 2026
## Refactoring CameraLaneMover
Started working on refactoring the CameraLaneMover class. 
Stopping to think about it, I think part of the problem I'm having is the name of the class itself. 
PlayerController makes a lot more sense. It's job is to carry out the actions the player trys to handle. 
Those actions will be movement and firing. 
The movement and firing will both respond based on the same button. 
...
I need to get more clarity about this. 
...
So, what are the details to the problem?
9 lanes marked by lane sized buttons
Clicking a button should first move you to that lane. 
If you are in that lane, then pressing that same button again will fire the gun. 
In game components
9 buttons
9 LaneMarkers
The 9 buttons are part of the UI canvas
The 9 LaneMakers are empty game objects positioned to be roughly in the middle of the lanes(marked by the visible edges of the lane sized button)
...
When you press the button I want the camera to move over the button without going over the edge of the play area. 
## Camera Bug
The Camera has somehow become locked in position in place centered on the first button. 

# Thursday, 22 October, 2026
Let's start with the high level details of my class PlayerController
It takes in a click from any of the 9 buttons
checks if the player is in the lane that button represents
if not, it moves them to that lane. 
If so, it fires the gun. 
I think I want the current lane handled by a variable. 
I will want to ensure that firing of the gun is able to tracked by the class I will build later to handle collectables and such. 

Problem
9 buttons, 9 spots to move. 
I need to map each button to it's respective spot. 
I need to find a way to get the camera to stop at the edge of the play area when on an edge. 
I need to find a way to check for legal moves. Technically, the size of the buttons means that they will only ever be able to select a legal move. So, for now, I will just skip this, and just get the rest of the game working. 
I think for now, I will also skip on worrying about having the camera stop at the edge of the map. 

Summary
PlayerController
Upon button click
checks to see currentLane == Button pressed
if yes, then it fires the gun. 
If no, it moves the camera to the position for the button pressed. 
When it fires the gun, a future class needs to be able to track the firing of the gun for ammo tracking purposes. 
Requirements. This class will need to have the ability to map 9 buttons to 9 different locations represented by in game objects. I want this to be done in Unity manually. 

# Friday, 23 October, 2026

I need to get clear about what I need with the buttons. I need to get way clear. That is my problem with getting them created. I am not clear enough with what I want. So, I will start with the end experience and move backwards. I think I might describe from the character's experience first. 

Game Details
Being built in Unity 6
Mobile first via web development goal WebGL
3D infinite runner
Game consists of 9 lanes of travel arranged in a 3x3 grid. 

Inferno Jockey= An independent contractor paid to go to the molten world of Krneal to tag, harvest, and deliver Kytherium to one of the major refineries who turn it into useable materials. Kytherium is a natural super conductor. 

In game perspective of what happens in a run. 
Inferno Jockey flies into orbit around Krneal. 
Moves over to drone control station of his/her ship. 
Presses the launch button for the drone. 
looks at display screen. 
The ship's computer divides the refinery equipment on Krneal into a 3x3 grid of 9 lanes via an onscreen HUD using the recommended patterns given by the refineries. 
The video size from the drone is intentionally small for multiple reasons. 
1. It keeps the heat lower in both the drone and the ship. 
2. The drone is one time use only so keeping costs lower is good. 
3. Interference from Krneal's atmosphere prevents any higher resolution video streams. 

You get enough of a video to see one full lane and a portion of any surrounding lanes. 
To move to a lane, you simply need to tap on any visible portion of that lane on the display. 
If you are already in the lane, you can fire the gun on the drone by tapping on the lane you are currently in. 

Unrelated Lore
Even with the special cooling tech that the ship has by the end of a run, it is not uncommon for the temperature in the ship to get to 150 Degrees F. Experienced Inferno Jockeys will purchase special cooling suits and then will stay in orbit until the temperature gets in excess of 300 degrees. Legend has it that the best Inferno Jockey flew his one drone long enough that it got superheated and then turned to slag midair all while battling 500 degree temperatures in his ship. 
If you get in a bar where Inferno Jockeys are bragging, you will quickly realize that every last one of them try for that same ideal. They brag about how hot the drone got before it crashed, and how hot their ship got during the run. 


UI needs (for initial build)
Main Menu (initial build)
One Launch button on a computer looking terminal screen. 
An Exit button. 
Future updates will expand this to include things like missions and upgrades. 

The Launch button launches the game. 
Exit button, exits the game. 

In Game UI needs
A visible grid that looks like a projection that a computer might display over a low resolution screen marking the lanes. 
9 invisible buttons that are clickable/tappable
When pressed the buttons will first center the camera on the center of the button, and then, if they are already in the lane for the button in question, a second press will fire the gun. 

For clarity, if the player is centered over lane 1, they will see all of lane 1, and parts of lanes 2, 4, and 5, and will be able to click on any of the visible lanes to move to them. The rest of the lanes would not be visible. If they then clicked on lane 5 (the center lane) that would put them in the only point where they could see parts of all lanes. In lane 5, they would see all of lane 5 and parts of all of the other lanes. 

# Saturday, 24 October, 2026
I think I'm going to go way simpler for my game design. Instead of 9 invisible buttons, I will try to add 9 visible buttons below the view area. From there, I can upgrade the game later on. 

# Wednesday, 28 October, 2026
A Serious win for my new framework today. I was on top of my game enough today, that I had a few hours to work on my programming and finally made some progress on my game. I now have working buttons for the first time since I started working on the game. They are not working exactly the way I want them to, but they are working. 
The solution I needed was to put the Render Mode for the Canvas to World Space, and then put it as a child under the camera. From there, I formally decided that the camera and lane grid will not move, but the obstacles will move towards the camera while it moves around the x and y axis. I also had to adjust the scale and size in the Rect Transform area to get everything finally looking right. I was so happy when I got it working in the slightest. 

# Thursday, 29 October, 2026
Goal for the day is to confirm I got the buttons working properly and to get the camera position properly. As this is meant to be a simple and ugly game, if I cannot get the camera position just right, then that is fin. As long as I can get it 70% right, then I'm fine. 
So, right now, it almost seems random for how the buttons move. The AI seems to think it's connected with the offset, but I think it's a bit more than that. Time to find out. 
Button Change patterns
Starting Lane = 7
Clicking on the 1 button moves to lane 7
Clicking on the 2 button moves to lane 8
Clicking on the 3 button moves to lane 9
Clicking on the 4 button moves to lane 4
Clicking on the 5 button moves to lane 5. 
Clicking on the 6 button moves to lane 6.
Clicking on the 7 button moves to lane 1. 
Clicking on the 8 button moves to lane 2
Clicking on the 9 button moves to lane 3



So, the whole thing is inverted. Clicking on the top row buttons take you to the mirror position button the bottom. 
Why?

# Friday, 30 October, 2026
For any button on the top or bottom rows, if I clicked on that button, it would take me to the button on the opposite position. For a patch, I just put a negative symbol in front of the value for y and it fixed it. 
I had to go back to yesterday's notes, flesh them out, and then from there, I got the problem  clear in my head. From there, as I looked at the code, and what it was doing, I tried putting a negative symbol in front of the y output and that fixed the whole problem. 
From there, I refactored the code to track the current lane, got a script written to check if the lane selected was the current lane, and then fire the gun if it was the current lane. From there, I got the two different classes combined into one PlayerInput class, and got the test code built for it. For now, I restricted the gun firing to just be console output. But, that means other than possibly fixing the test code, because apparently my test code should run under EditMode not PlayMode, so before I merge this code into the main branch I will fix that one last bug I just discovered. Overall, a really productive day. I now have 9 buttons that work perfectly, and am set up to start working on my next feature, once I get this last thing fixed. 

# Saturday, 31 October, 2026
The next code I want to work on is the collectables script. I want to keep this simple. For the variables I have to play with, I have a stationary player that the world will move towards creating the illusion of the player moving. So, for collisions and collecting items, I do not actually need to check for collisions I just need to check for whether the object moves to the z axis where the player is at. From there, if it is collectible, the game will trigger the collectible script, and if it is an obstacle then boom. 
So, thinking about this, I will need to build a way to mark the lane as clear or otherwise, and then I will need to check what type of object is in the lane, and then handle rules from there. So, while I want to keep the architecture simple, I think I see the need to have 1 class for spawning collectibles, 1 class for spawning obstacles, and one class for handling world interaction, specifically the boom or collecting the object. So, I think I'll still stick with collectibles, I will just spawn them in without the logic of how to collect them. From there, I'll likely do the obstacles, and finally will worry about the script to handle both collisions and collecting. The collisions will be easy, it's called boom. The collectible will be the difficult part. I'll get those details worked out later

# Thursday, 5 November, 2026
Collectables
Types
Fuel
Ammo (laser cores) 
Kytherium (what you're paid to collect)

Fuel Details
Fuel is consumed during the run and needs to be replenished. Ideally the faster you go, the more you consume. 
Even at the fastest, I want to have the fuel last for a reasonable amount of time. I think needing to refuel 2 or 3 times per the average run sounds like a good amount of time for fuel to last. 

So, how do I want fuel drops to work?

While I won't worry about it for the first version, in the long run, I want the cost of fuel to be deducted from your profits. 

Long term, I want the player to be able to set their fuel drop rate. 

I think for the first version I will just have it start spawning automatically at something like 30% to 50% of fuel capacity. 

Fuel Needs
Tracking system to track fuel usage and remaining fuel. 
Ability to trigger fuel drop from ship for collection.

Optional for first version (listed in order of what to do if you can get more done)
Ability for the drone to use more fuel the faster it goes.
Ability for the player to select the drop rate of fuel. 

Requires expense tracking to be initiated first
Deduct fuel costs from profits. 

Ammo (laser cores) Details
Primary use is to melt the hardened lava from Kythium in order to prep it for harvesting. 
Secondary use, is to clear obstacles placed by pirates who are trying to steal your tagging data. 
Like fuel, I think I want enough life in the laser core for it to only need replenished 2 or 3 times in a run. 

Also, like with the fuel, eventually I want to both deduct the cost of laser cores from your profits. Speed will not directly affect laser core usage, though higher speeds will result in the need to use more ammo. I also eventually (though not in the first version) want the ability for the player to set their own drop rates. 

Fuel Needs
Tracking system to track how many shots fired and how much use the laser core has left. 
Ability to trigger drops of replacement laser cores from the ship for collection. 

Optional for first version
Ability for the player to set the drop rates of replacement laser cores. 

Requires expense tracking to be initiated first
Deduct laser core cost from profits

Kytherium Details
Kytherium first needs to have the lava melted off it before it can be harvested. 
Trying to harvest lava covered Kytherium will result in the destruction of your drone. 

The more you tag and collect, the more you get paid. 
Initial version of game will only have one grade of Kytherium.
Later versions will have multiple grades with varying different pay scales. 
Later versions of the game will have a contract system to collect Kytherium including pay deductions for late delivery of the agreed upon Kytherium. 
Later versions will also add in theft of a small amount of Kytherium by pirates depending on what ends your run. 

Kytherium Needs
Initial Version
Simple formula to multiply the number of collected ore samples by a given rate. 

Future versions (listed in order of what to do if you can get more done)
Multiple grades of Kytherium
Kytherium theft by pirates
Contract system including deductions for late delivery

# Friday, 6 November, 2026
Did some research into what is needed to get my class ready to build. I worked with an AI and got the following form created. One thing I know already, I want the run to last an average of 3 minutes. 

**Collectables Class Definition Form**  
*(Fill in the blanks. Copy the completed version into your AI prompt.)*

### 1. Fuel
- Capacity: ________ units (or seconds)
- Consumption formula: ________ (e.g. `baseRate * (0.4 + 0.6 * speedNormalized)` units/sec)
- Target refuels per average run: ________ (usually 2–3)
- Auto-drop threshold: ________ % remaining
- Drop behavior: ☐ Instant refill of ________ units  
  ☐ Spawn pickup that refills ________ units (distance ahead: ________)
- When fuel hits 0: ________ (slow down / stop / end run / other)

### 2. Laser Cores (Ammo)
- Capacity: ________ shots (or seconds of beam)
- Cost per use: ________ (melt = ________, clear obstacle = ________)
- Target replacements per average run: ________
- Auto-drop threshold: ________ remaining
- Drop behavior: ☐ Instant restore of ________ shots  
  ☐ Spawn pickup that restores ________ shots
- When ammo hits 0: ________ (cannot melt/clear / soft lock / other)

### 3. Kytherium
- Value formula (first version): `collectedCount * ________`
- Attempting to harvest unmelted ore: ________ (destroy drone / end run / damage / other)
- Average samples per run (optional): ________

### 4. Average Run
- Length: ________ seconds (or distance / score)

### 5. Architecture Preferences
- Class style: ☐ Single ResourceManager MonoBehaviour  
  ☐ Separate components  
  ☐ Pure C# (no MonoBehaviour)
- Data: ☐ Serialized fields on the component  
  ☐ ScriptableObjects
- Pickup pooling: ☐ Yes ☐ No
- Required public methods / events:  
  ________________________________________________  
  ________________________________________________

### 6. Explicit First-Version Scope (what to exclude)
- ☐ No player-adjustable drop rates  
- ☐ No cost deduction from profits  
- ☐ No multiple Kytherium grades  
- ☐ No pirate theft or contracts  
- Other exclusions: ________________________________

### 7. Additional Notes
________________________________________________  
________________________________________________

# Tuesday, 10 November, 2026
## Fuel notes
Note, collecting Kytherium, causes a noticeable and permanent speed increase. Each time the player connects with Kytherium the speed of the drone will permanently increase. This will continue until the drone has hit its maximum physical limits (the limits will be set based on what is still playable).
On Fuel
Fuel capacity at base speed 1 tank every 2 minutes. 
Fuel capacity at max speed, 1 tank every 30 seconds. 
A fuel tank has 120 units of fuel. 
The drone has two fuel tanks, one that is active, one that is backup. 
At base speed, it consumes 1 unit every second. 
At max speed it consumes 4 units every second. 
When emptied, the active tank is discharged from the drone, and the backup tank is set to active. 
The fuel gage will show the level of only one of the fuel tanks.
When there is a backup fuel tank present, the fuel gage will have an extra ring around it indicating there is a backup fuel tank. 
When the drone gets down to one fuel tank spare fuel tanks will start dropping until one is picked up. 
Fuel tanks will always be dropped in the safe lane (which is set by the first 30 digits of pi including the leading 3)
Fuel tanks will always start with 120 units of fuel. 

## Run Details
### Background Lore
Over the short time that Kytherium since Kytherium has been discovered, the refineries have discovered that Kytherium is most prevalent at the equator of Krneal. With that in mind, the refineries have moved all of their Kytherium harvesting machinery to the equator to ensure best harvesting rates. 
Kytherium harvesting machinery looks like a large collection of pipes and such extending out of the molten lava that covers 90% of the surface of Krneal. From a top down view, the harvesting machinery is roughly square in shape. Kytherium has a predictable pattern for where it will be at in the 9 lanes. 

# Wednesday, 11 November, 2026
I'm officially changing the next phase of my development to be the obstacles first. As I have thought about what I need to know to get the collectables properly planned, not having the obstacles planned just does not make sense. I will also need to know more about how the course will look during a run. 
So, with that in mind, now to actually stop and plan out more of the details of how the game will progress. 

# Run Details Continued
## Background Lore Continued
The surface of Kerneal is a blast furnace. It has high speed and extremely hot winds blowing across it constantly. Any Kytherium the harvesting equipment pulls out for collection that is not in an enclosed area is blown from its perch back into the lava. Likewise any replacement fuel or laser cores that are placed for collection that are not placed in an enclosed area are also blown away. A drone that is not travelling at high enough speeds cannot maintain its course. For lower quality drones (which will be the only drone available at start) the max speed will be double of the base speed. 

## Run Mechanics
### Speed
Initial speed will be 12 units per second. The max speed will be 24 units per second. This means that the patter for fuel consumption to speed will be as follows. 
| Fuel Burn Rate | Drone Speed |
| :--- | :--- |
| 1 | 12 |
| 2 | 16 |
| 3 | 20 |
| 4 | 24 |

# Thursday, 12 November, 2026
## Obstacles
### Related Lore
Krneal is about 30% larger than the size of Earth's liquid outer core. The lava on its surface has all of the normal traits associated with magma, including being under the kind of extreme pressure that is typically associated with magma. 
This detail will likely never make it formally into the game, but the reason for this, is because Krneal is the actual core to every planet in the Teldrin galaxy.  
As the companies who employ Inferno Jockeys have no concern for the lives of those who they employ, but they do care about getting the Kytherium harvested, they have placed what the harvesters at the ideal distance apart to allow for "anyone worth paying" to be able to navigate through the harvesters. 


### Obstacle Details
Things to consider
The player will only ever be able to see one full lane at a time. 
There is a possibility that they could end up having to make double moves going through the 3 x 3 play grid, especially when you consider they will not always be navigating to the safe lane, they will be moving to the lane where the Kytherium is at (which is based off of the current digit of Pi plus 7 positions up in the grid wrapping over to 1 if they exceed lane 9), that could easily get into a lot of double moves, especially when you factor in the possibility of elaborate traps being added by pirates later on that could get really intense to navigate. The initial version will simply have the harvesters (which will block certain lanes), Kytherium, and the supplies. 
This means, that I should assume that for the inital version they will always need to make two moves and fire to get into the correct position. Thus, running at top speed, I would want them to have enough time to make any two moves and fire the gun, before they are fully committed to the lane (ie flying through the harvester).  
The expected strategy most (ie those who do not have the pattern memorized) will end up using, for moving will be to move from wherever they are, to lane 5 which will be reachable from any lane from there they will scan the lanes figure out their next move, and then to the lane they want to move to. The reason for this expected strategy is that lane 5 is the only lane that gives the player a partial view of the whole play area.

Related digits of Pi
3.14159265358979323846264338327
Lane map
1 2 3
4 5 6
7 8 9

I think for the UI, I want to add Visual UI cues to make it quicker to tell various things about the lane. Is it blocked, does it have a hazard in it, are resources in there, or is there Kytherium in that lane? I like that. It will make it far easier for the players and for me, to tell the players where they need to go, than to just rely on the players being able to tell the difference between a mine set by a pirate and a Kytherium deposit while flying at 24 units per second in a claustrophia inducing space. 
Initial research suggests that spacing will likely need to be about 35 to 42 units apart for the obstacles

# Monday, 16 November, 2026
The obstacles class (or method) will track which lane is the safe lane and will tell that to the spawner. The fuel class (or method) will track how much fuel the player has left and will tell the spawner whether it needs to add fuel to the obstacle or not, and the same thing will happen with the replacement laser cores. 
I need more details. 
If I'm going to avoid having a shallow class, then I need to have the spawner do far more than just placing objects into the game. When I stop to think about this, everything will be spawned into an obstacle. So, I'm just going to put everything for the obstacles into the spawner. Time to list out what the spawner will do. 

Spawner Class Jobs
1. Track which lane will be the safe lane
2. Spawn obstacles (The Kytherium Harvestors) into the game
3. Spawn Kytherium into a lane equal to the safe lane plus 7 (Rolled over to 1 if it exceeds 9)
3. Check if fuel needs to be spawned in the safe lane. 
4. Check if a replacement ammo core needs to be spawned into the safe lane. 
5. Future only (Not for initial release): Spawn pirate placed obstacles that will try to steal your tagged Kytherium. When you die to these, you will lose 10% of your tagged Kytherium. 

Now, I have two jobs I want to figure out. Will it be better to give the fuel and ammo their own classes, or would they work better as methods in the spawner class?
Things to consider for fuel and ammo. 
The computer on your ship is responsible for spawning fuel and ammo. This will never change. It is part of the lore of the game. With that in mind, I do not see a logical reason why fuel and ammo will ever get more complex than is it at a level that would warrant the player needing more fuel and ammo. 
Eventually, I do want to add the ability for the player to set their own drop points, but initially, what I am going to do is to have fuel and ammo drop when the primary tank/fuel core is depleted. The drone will have a primary fuel tank and primary laser core are empty/depleted. When those are depleted, ship's computer or when it hits the point the player set (at some future point) the ship's computer will start dropping replacement fuel tank's and laser cores to replace the depleted ones. It will never get more complex than that, to do so would be to violate what I consider a core principle of the game. 

Other things to consider for fuel and ammo. 
While right now, I am only considering getting them into the game, later, I will need to track the fuel used into the game, and track ammo usage, which is decidedly not something that the spawner needs to worry about. And especially with the fuel, the more Kytherium the drone collects, the faster it will go and the more fuel it will need to collect. So, with that in mind, if I put a single consumables class in the game, then that can be responsible for tracking the levels of both of the consumables, have a reasonably deep class, and keep it out of the spawner. And if I change it to a collectibles class, then I can add in details to what type of Kytherium should be spawned later when I add that detail into the game. 

# Tuesday, 17 November, 2026
First up, finish fleshing out the spawner class. 
For now, the spacing I will go for with the obstacles will be 14 units apart. The distance apart should be able to be changed in Unity for easier testing and adjustments. I want to have a total of 3 obstacles out at any given time, the one the player is flying through, and two beyond that one. Once the player flies through one obstacle that obstacle will be removed from active play and will go back into the obstacles available for being used for future obstacles. 

| Current Lane | Next Lane | Just Spawned Lane|
| :--- | :--- | :--- |
3 | 1 | 4
1 | 4 | 1
4 | 1 | 5
1 | 5 | 9
5 | 9 | 2
9 | 2 | 6
2 | 6 | 5
6 | 5 | 3
5 | 3 | 5
3 | 5 | 8
5 | 8 | 9
8 | 9 | 7
9 | 7 | 9
7 | 9 | 3
9 | 3 | 2
3 | 2 | 3
2 | 3 | 8
3 | 8 | 4
8 | 4 | 6
4 | 6 | 2
6 | 2 | 6
2 | 6 | 4
6 | 4 | 3
4 | 3 | 3
3 | 3 | 8
3 | 8 | 3
8 | 3 | 2
3 | 2 | 7
2 | 7 | 3
7 | 3 | 1

Numbers of each Harvestor Needed
Safe Lane	Copies of harvester
Lane | Copies
| :--- | :--- |
1 | 2
2 | 1
3 | 2
4 | 1
5 | 2
6 | 2
7 | 1
8 | 1
9 | 2


Looking at the list of possible sets the lane configurations I will need two of would be the ones where the safe lane is in lane 1, 3, 5, 6, and 9. 
From the looks of it, between the 24th and 26th lanes I will need to go from having two lane three safe lane obstacles to using one more 3 the moment the first gets despawned. That means the sequence that would I would need to follow for the obstacle sets is the following, 
1. Despwan the obstacle the player just passed. 
2. Spawn in the next obstacle. 

If I follow that process, then I should only need 14 total obstacle prototypes to use for in game and then could just recycle them continously as the game runs, keeping a rather low footprint for the game. 

Spawner Class Jobs
One sentence description of job for Spawner: The job of the Spawner class is to keep between two and three harvester sets spawned in game at all times. 
1. On game start, spawn first two harvester into game, one at 14 units out on the Z axis from the player, and the next at 28 units out on the z axis from the player.
2. Just before the next harvester gets to the player (0.1 units out on the Z axis from the player), spawn in a new harvester 28 units on the Z axis out from the player. 
3. Despawn any harvester that passes the player's Z Axis and return it to the object pool. 


HarvesterAssembly Class Jobs
One sentence description for job of HarvesterAssembly Class: The job of the HarvesterAssembly Class is to assemble the next Harvester for placement into the game. 
1. Track what harvester should be spawned next based on the next digit of Pi. 
2. Tag next harvester to be spawned with appropriate Kytherium type (initial release will only have one type)
3. When replacement fuel tanks are needed, tag next harvester to be spawned for inclusion of a replacement fuel tank (will always be placed in the safe lane). 
4. When replacement laser cores are needed, tag next harvester to be spawned for inclusion of a replacement laser core (will always be placed in the safe lane). 

Consumables Class
One sentence description for job Consumables class of any in game consumables and create a bool value for when those resources are needed in game. 
1. Track fuel levels to know when next fuel tank should be spawned. Initially will always be when the primary tank is emptied eventually the player will be able to set this. 
2. Track laser core depletion levels to know when next replacement laser core should be spawned. Initially will always be when the primary tank is emptied eventually the player will be able to set this. 

ZoneManagement Class
One sentence description for job of the ZoneManagement Class, track all unique info relating to different zones in the game. 
1. Determine type of Kytherium to be included in Harvester (initial release will only have one type)
2. Future (not in current release): Add additional obstacles placed there by pirates trying to steal Kytherium data. 

# Wednesday, 18 November, 2026
## Things I need to define
1. Scene / Movement Model (critical)
Is the player moving forward on the Z-axis, or is the player stationary and the world/harvesters moving toward the player?
What is the constant forward speed (or is it variable)?
How many lanes exist, and what is the lane width / spacing?
Where is the “safe lane”? (e.g., always the center lane, or calculated somehow)
2. Harvester Prefab Structure
Is a “Harvester” a single prefab, or is it assembled from multiple pieces at runtime?
What child objects / markers does it already have? (lane positions, pickup spawn points, collision volumes, etc.)
Does it need a script of its own (e.g., Harvester or HarvesterSet) that the Spawner talks to, or can the Spawner just treat it as a GameObject?
3. Object Pooling Approach
Do you already have (or want) a simple object pool, or should the classes use Unity’s built-in UnityEngine.Pool.ObjectPool<T>?
Who owns the pools — the Spawner, a separate PoolManager, or the HarvesterAssembly?
4. Pi Digit Source
Is the sequence of Pi digits pre-generated and stored (array/list), or do you want it calculated on the fly?
How far ahead do you need the sequence? (Just the next digit, or a small buffer?)
Any mapping rules yet (e.g., digit 0–3 = type A, 4–6 = type B, etc.), or is it purely a sequencing mechanism for now?
5. Consumables Tracking Details
How are current fuel and laser-core levels represented right now? (floats on a player/ship script, a dedicated resource manager, ScriptableObject, etc.)
What are the initial max values and depletion rates (even approximate)?
Should the Consumables class expose events (e.g., OnFuelNeeded, OnCoreNeeded) or just bools that other classes poll?
6. Communication Style Between Classes
Preferred pattern: direct references, events/UnityEvents, a simple singleton/service locator, or ScriptableObject channels?
Are these classes expected to be MonoBehaviours on GameObjects in the scene, or pure C# classes instantiated by a manager?
7. Minimal Viable Scope Confirmation
For the first Itch.io release, is it acceptable to hard-code “one Kytherium type” and “always put fuel/core in the safe lane,” with clear TODO comments for the future pirate obstacles and player-configurable thresholds?
Any other systems these classes must already talk to (player health/damage, score, UI, etc.), or can they be isolated for now?

# Thursday, 19 November, 2026
## Current Notes Progress
Who owns the pools — the Spawner, a separate PoolManager, or the HarvesterAssembly?
4. Pi Digit Source
Is the sequence of Pi digits pre-generated and stored (array/list), or do you want it calculated on the fly?
How far ahead do you need the sequence? (Just the next digit, or a small buffer?)
Any mapping rules yet (e.g., digit 0–3 = type A, 4–6 = type B, etc.), or is it purely a sequencing mechanism for now?
5. Consumables Tracking Details
How are current fuel and laser-core levels represented right now? (floats on a player/ship script, a dedicated resource manager, ScriptableObject, etc.)
What are the initial max values and depletion rates (even approximate)?
Should the Consumables class expose events (e.g., OnFuelNeeded, OnCoreNeeded) or just bools that other classes poll?
6. Communication Style Between Classes
Preferred pattern: direct references, events/UnityEvents, a simple singleton/service locator, or ScriptableObject channels?
Are these classes expected to be MonoBehaviours on GameObjects in the scene, or pure C# classes instantiated by a manager?
7. Minimal Viable Scope Confirmation
For the first Itch.io release, is it acceptable to hard-code “one Kytherium type” and “always put fuel/core in the safe lane,” with clear TODO comments for the future pirate obstacles and player-configurable thresholds?
Any other systems these classes must already talk to (player health/damage, score, UI, etc.), or can they be isolated for now?



The player is stationary, the scene (harvesters and the minimal environment) will move towards the player (the goal being to give the player feeling of flying at high rates of speed through the game).

The movement speed of the environment is not set. The speed starts at 12 units per second, and increases with the first three times they tag Kytherium (the thing they are being paid to collect) for collection. The progression is as follows
| Fuel Burn Rate | Drone Speed |
| :--- | :--- |
| 1 | 12 |
| 2 | 16 |
| 3 | 20 |
| 4 | 24 |


There will be 9 different prefabricated Kytherium harvesters that the player must navigate through. Each prefabricated harvester will have a set safe lane, which is a lane that will always be safe to fly through without needed to fire the gun to clear anything out. The position of this safe lane be based on this sequence. 

314159265358979323846264338327
I plan to have that sequence in a set data structure in the game. 
The play area is divided into a 3 by 3 grid as follows. 

Lane map
1 2 3
4 5 6
7 8 9

The size of each lane is 50 wide and 100 tall. If this is changed it will require the movement script to be adjusted as well. 
Collision for the player will be determined by an object that the player cannot safely pass, reaching the z index where the player sits when the player is in that lane. 
I plan to construct the harvesters of multiple smaller parts to allow different lanes to be marked as needed for status tracking of the lane. 

For the spawning of harvesters, I want to have enough to always have a minimum of one additional harvester behind the one the player is directly approaching. This is the reason for the choice of having between 2 and three harvesters out at all times. Breaking down the pi sequence to their spawning order the lane progression would be as follows:
| Current Lane | Next Lane | Just Spawned Lane|
| :--- | :--- | :--- |
3 | 1 | 4
1 | 4 | 1
4 | 1 | 5
1 | 5 | 9
5 | 9 | 2
9 | 2 | 6
2 | 6 | 5
6 | 5 | 3
5 | 3 | 5
3 | 5 | 8
5 | 8 | 9
8 | 9 | 7
9 | 7 | 9
7 | 9 | 3
9 | 3 | 2
3 | 2 | 3
2 | 3 | 8
3 | 8 | 4
8 | 4 | 6
4 | 6 | 2
6 | 2 | 6
2 | 6 | 4
6 | 4 | 3
4 | 3 | 3
3 | 3 | 8
3 | 8 | 3
8 | 3 | 2
3 | 2 | 7
2 | 7 | 3
7 | 3 | 1

This means that for purposes of constructing the physical harvester assemblies, I would need to construct a total of 14 harvester prefabs as detailed below. 
Numbers of each Harvester Needed
Safe Lane	Copies of harvester
Lane | Copies
| :--- | :--- |
1 | 2
2 | 1
3 | 2
4 | 1
5 | 2
6 | 2
7 | 1
8 | 1
9 | 2

The only thing that has currently been built in game is the PlayerInput script, the 9 lanes, and their respective buttons. 
For object pool, I want to use whatever is simplest while still being effective and not bogging my game down. 

The harvesters will be game objects and will likely have their first version constructed from default Unity assets.
