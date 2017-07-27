## Creation

A CTIS or CTIS Script card is built up out of two components.
* An image, which is the same as a normal CTI1 instruction card.
* A `.ctis` file, which contains a json array further explained [[here|JSON build-up]].

When scanning for cards Black scans solely for images, namely the card images and stores their paths.
Then Black checks if their are any files with the same name and the `.ctis` extension in the same location as the images.
**This is why the `.ctis` file should be in the same place as the card.**

A fully fledged CTIS card can be created in Black's [[cardmaker|Black Cardmaker]].
It can of course also be done manually but this is not recommended.
To create a card manually, one should create a CTI1 card first, and create a JSON file in the same place with the correct [[JSON build-up|JSON build-up]].

## Capabilities

A CTIS card can change a variety of things in a Tease in the Black viewer.
Following is a list of such capabilities:

Variable | Description
--- | ---
Strokecount | A CTIS card can modify the strokecount using addition, subtraction, division and multiplication. Of course setting a stroke count is also possible.
Slidetime | A CTIS card can modify the slidetime using the same methods as with strokecount.
Slide | A CTIS card can move the slide forward, backward, or to a set slide. (Slide in this context meaning cards as well as images.)
Chance to Cum | A CTIS card can modify the permission to orgasm for the user. This can be set to full orgasms, ruined orgasms and edges. It can also be specified to 'force' the user to orgasm by penalizing them if they fail.
Mood | A CTIS card can adjust the mood of the Mistress by setting it to 'good', 'neutral', or 'bad'. Read more about mood [[here|Mood]].
Sublevel | A CTIS card can adjust the sublevel of the user by addition, substraction or by setting it to a certain number. Read more about sublevel [[here|Sublevel]].
Item | A CTIS card can 'equip' an item or a chastity device on the user. Of course this only means it displays it on screen.
Instruction | A CTIS card can display a certain instruction on screen
Contact | A CTIS card can display a message on screen, central and very visable to the user.
Position | A CTIS card can change the stroking position displayed on screen.
Quitting | A CTIS card can quit the tease or block the user from quitting manually. It can also allow the user to quit manually without being penalized for it.
Detect | A CTIS card can delay actions until a certain event is called.

Information on programming these actions into a CTIS card can be found [[here|Card Parameters]].