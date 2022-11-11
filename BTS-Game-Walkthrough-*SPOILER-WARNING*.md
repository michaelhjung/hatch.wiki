<div style="text-align: center;" >
<h1>***SPOILER WARNING***</h1>
<p>The following is a behind-the-scenes walkthrough of each room, including solutions to the rooms. If you would like to enjoy the challenge of trying to solve the clues on your own, please do not read this walk-through. That being said, enjoy!</p>

<br>
<br>

<h2>Link to Video Walkthrough:</h2>

[![Video Walkthrough](https://i.imgur.com/nrwZwQP.jpg)](https://youtu.be/y7O0kmVCACU)

<br>
<br>
<br>
<br>
<br>

<div><i>--continue scrolling for the written walkthrough--</i></div>

<br>
<br>
<br>
<br>
<br>

<div><i>--continue scrolling for the written walkthrough--</i></div>

<br>
<br>
<br>
<br>
<br>

<div><i>--continue scrolling for the written walkthrough--</i></div>

<br>
<br>
<br>
<br>
<br>

<div><i>--continue scrolling for the written walkthrough--</i></div>

<br>
<br>
<br>
<br>
<br>

<div><i>--continue scrolling for the written walkthrough--</i></div>

<br>
<br>
<br>
<br>
<br>

<h2>🚪Room 1 - The Cave:</h2>
<h3>📺Blurry Screen</h3>
<ul>
<li>Click on the Rub Eyes button and it will change clarify the room image.</li>
<li>Behind the scenes, it is removing an ID attribute that blurs the image.</li>
</ul>

<h3>🍾Bottle</h3>
<ul>
<li>Find the bottle towards the bottom-left of the room. Upon hovering over it, the opacity will change.</li>
<li>If you click on the bottle, it will automatically create a new "note" (with some styling) for you with a link to the next room.</li>
<li>If you already have this note, it will not make a new note.</li>
</ul>

<h2>🚪Room 2 - The Sewer:</h2>
<h3>🗒️Note</h3>
<ul>
<li>Click on the note. It's located towards the middle-right side of the room. It'll give you some information that you'll need in the next room.</li>
</ul>
<h3>🐍Snake</h3>
<ul>
<li>Click on the snake on the middle-bottom of the room, right next to the edge.</li>
<li>Behind the scenes, this will manipulate the DOM to create a new icon in the footer on the bottom right. You'll need to scroll down to see the footer.</li>
<li>Click on that icon and it will take you to the next room.</li>
</ul>

<h2>🚪Room 3 - The Locked Door:</h2>
<h3>🗒️Note 1</h3>
<ul>
<li>The first note is in the previous room I mentioned above.</li>
</ul>
<h3>🗒️Note 2</h3>
<ul>
<li>This note is located towards the bottom-right of the room.</li>
<li>Use the information from notes 1 & 2 to create an item with the appropriate serial ID and img url. The name doesn't matter.</li>
<li>Behind the scenes, there is a React Use Effect checking to see if the user has an item with the correct serial ID and img url.</li>
<li>Once the item is created, there will be a confirmation pop up. When the user clicks out of that modal, the user will automatically be redirected to the next room.</li>
</ul>

<h2>🚪Room 4 - The Empty Room:</h2>
<h3>🐇Rabbit</h3>
<ul>
<li>This step is optional, but it give you a clue.</li>
<li>Upon clicking the rabbit towards the bottom-left of the room, a resource link will be created in the footer.</li>
<li>This link will open up a new tab with a keyboard shortcut tip to opening up the Chrome Dev Tools console.</li>
</ul>
<h3>🎮Nintendo Game Console</h3>
<ul>
<li>Open up your chrome dev tools console.</li>
<li>Click on the Nintendo console placed towards the middle of the room.</li>
<li>Use the hint logged in the console to create the correct item.</li>
<li>Once you create the correct item, a success pop up will appear and the user will be automatically redirected to the next room when closing out of the modal.</li>
</ul>

<h2>🚪Room 5 - The Bat Cave:</h2>
<h3>🦇Bats</h3>
<ul>
<li>Click the bats three times.</li>
<li>On the 3rd click, one of the bats will "drop a note".</li>
</ul>
<h3>🗒️Note</h3>
<ul>
<li>Upon that 3rd bat click event, and closing the modal, a "note" should have been automatically created for you titled, "find me".</li>
<li>Open that note to read it. It says, "#antman".</li>
<li>Open up the Chrome Dev Tools again, and this time use the "Elements" tab.</li>
<li>One of the bat image elements has an ID attribute of "antman" as well as the link to the next room.</li>
<li>Copy/paste the appropriate part into your browser's url.</li>
</ul>

<h2>🚪Room 6 - The Telegraph:</h2>
<h3>📞Message</h3>
<ul>
<li>If you wait a few seconds, there will be a message flickered in the room image, "SOS".</li>
<li>This is a hint for the riddle.</li>
</ul>
<h3>🔧Resource</h3>
<ul>
<li>There is another resource link in the footer.</li>
<li>This takes you to a website where you can translate a message into morse code.</li>
<li>Use this to find out how to translate "SOS".</li>
</ul>
<h3>☎️Morse</h3>
<ul>
<li>Open up the Chrome Dev Tools console.</li>
<li>Start typing the translated morse and see the feedback in the console.</li>
<li>Behind the scenes, the room is checking the string of keypresses to check for the correct inputs.</li>
<li>If there is any mistake, the user will need to start the string of keypresses over again.</li>
<li>Once the correct string of keypresses are made, a success message will pop up.</li>
<li>Upon closing the modal, the user will be automatically redirected to the next room.</li>
</ul>

<h2>🚪Room 7 - The Dead End:</h2>
<h3>🍪Cookies</h3>
<ul>
<li>This is by the far the most difficult room in the entire game.</li>
<li>There is a semi-clue provided at the start of the game: an item is already pre-made for the user, with an image of some cookies.</li>
<li>I decided to add another clue in the footer - an icon of a cookie, that simply takes you to a page where it shows a picture of more cookies.</li>
<li>Open up your handy Chrome Dev Tools.</li>
<li>Go to the Application tab, then the Storage Section inside that tab, and then look inside Cookies.</li>
<li>There should be some cookies from https://escape-hatch.herokuapp.com</li>
<li>Look for cookies with the Name of "note_title" and "note_body".</li>
<li>Use the values of those cookies to create a note.</li>
<li>Once the appropriate note is created, the user will be automatically redirected to the next room.</li>
</ul>

<h2>🚪Room 8 - Game Over?:</h2>
<h3>🪪ID</h3>
<ul>
<li>This is not actually the final room.</li>
<li>If you wait a little bit, you will notice the room image has some flickering effects, sort of like an old TV.</li>
<li>Inspect this room image, and find that it has an ID attribute with a clue to the actual final room.</li>
<li>Copy/paste the appropriate part of the clue and replace the portion in the browser url after "/play/" with that clue.</li>
</ul>

<h2>🚪Room 9 - The Real Final Room:</h2>
<h3>💊Red Pill / Blue Pill</h3>
<ul>
<li>This is the final room.</li>
<li>A success message will pop up, and an item will automatically be created upon closing the modal - an image of a red pill and blue pill. This is an easter egg from the film, <i>The Matrix</i>.</li>
</ul>

</div>