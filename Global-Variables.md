### print

> `function print(String stringToPrint);`

This function shows a toast at the bottom of the screen formatted like so:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sub>Script <b>Filename</b>: <b>stringToPrint</b>: The string to print</sub>

### getPlayerX

> `function getPlayerX();`

This function returns a number value representing the position of the player on the X axis.

### getPlayerY

> `function getPlayerY();`

This function returns a number value representing the position of the player on the Y axis.

### getPlayerZ

> `function getPlayerZ();`

This function returns a number value representing the position of the player on the Z axis.

### getPlayerEnt

> `function getPlayerEnt();`

This function returns an entity which represents the current in-game player.

### getLevel

> `function getLevel();`

This function does something currently unknown.

### setPosition

> `function setPosition(Entity entity, double x, double y, double z);`

This function sets the position of <b>entity</b> to (<b>x</b>, <b>y</b>, <b>z</b>).

### setVelX

> `function setVelX(Entity entity, double velocity)`

This function sets the X velocity of <b>entity</b> to <b>velocity</b>.

### setVelY

> `function setVelY(Entity entity, double velocity)`

This function sets the Y velocity of <b>entity</b> to <b>velocity</b>.

### setVelZ

> `function setVelZ(Entity entity, double velocity)`

This function sets the Z velocity of <b>entity</b> to <b>velocity</b>.

### explode

> `function explode(double x, double y, double z, double radius)`

This function creates an explosion at (<b>x</b>, <b>y</b>, <b>z</b>) with a blast radius of <b>radius</b>

### addItemInventory

> `function addItemInventory(int id, int amount, int damage)`

This function puts <b>amount</b> items with the id <b>id</b> and the damage <b>damage</b> into the current player's inventory.

### rideAnimal

> `function rideAnimal(Entity rider, Entity mount)`

This function makes <b>rider</b> ride the mount <b>mount</b>.