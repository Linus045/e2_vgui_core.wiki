## Supported Panels
<ul>
<li><a href="#Default_Functions">Default Functions</a></li>
<li><a href="#DFrame">DFrame</a></li>
<li><a href="#DPanel">DPanel</a></li>
<li><a href="#DButton">DButton</a></li>
<li><a href="#DCheckBox">DCheckBox</a></li>
<li><a href="#DColorMixer">DColorMixer</a></li>
<li><a href="#DComboBox">DComboBox</a></li>
<li><a href="#DLabel">DLabel</a></li>
<li><a href="#DListView">DListView</a></li>
<li><a href="#DPropertySheet">DPropertySheet</a></li>
<li><a href="#DSlider">DSlider</a></li>
<li><a href="#DTextEntry">DTextEntry</a></li>
</ul>

***


Every panel has an internal list of players. This player list keeps track of who can see the panel and are targeted when you call create() or modify(). By default this list only contains the E2 owner.<br />
You can edit this list by using the `addPlayer(E)` or `removePlayer(E)` function.<br />
Alternatively you can use `vguiDefaultPlayers(R)` to set a default for every panel you create.<br />
You can still edit the list of the panel afterwards without affecting other panel's lists or the set default.

These are the basic steps to create and modify a simple panel:
```
@persist Dframe:dframe #useful when you want to modify the panel afterwards

#1.To make it easier, set the default players list with vguiDefaultPlayers(R)
vguiDefaultPlayers(players()) #everyone will see the panel

#2. Create a panel element of your choice and give it an index
Dframe = dframe(1)

#3. Edit the attributes
Dframe:setTitle("My Frame")
Dframe:setColor(vec(0,255,255))
Dframe:center()
Dframe:makePopup()

#4. Call create() to create the panel
Dframe:create()

#5. If you want to change attributes now use modify to apply changes
Dframe:setColor(vec(255,120,120))
Dframe:modify()
```



<a name="Default_Functions"><h3>Default Functions</h3></a>

These functions can be used on any panel element.

| Function | Parameters | Description |
|----------|------------|-------------|
|:setPos(V2)|-|Sets the position of the panel|
|:setPos(N,N)|-|-|
|:setSize(V2)|-|Sets the size of the panel|
|:setSize(N,N)|Width,Heigth|-|
|:setWidth(N)|-|Sets the width of the panel|
|:setHeight(N)|-|Sets the height of the panel|
|:setColor(V)|Color|Sets the color of the panel (style differs between panels)|
|:setColor(V4)|Color|-|
|:setColor(N,N,N)|Red,Green,Blue|-|
|:setColor(N,N,N,N)|Red,Green,Blue,Alpha|-|
|:setVisible(N)|Visible|Hides/Shows the panel|
|:dock(N)|Dock Enum|Sets the dock type of the panel (see `_DOCK_*` constants in E2)|
|:create()|-|Creates the panel|
|:modify()|-|Modifies the panel, can only be called if create() has already been called|
|:modify(N)|-|Creates the panel and call modify() on child panels|
|:addPlayer(E)|-|Adds the player to the panel's player list|
|:removePlayer()|-|Removes the player from the panel's player list|
|:closePlayer(E)|-|Deletes the panel for the given player but keeps him in the panel's player list|
|:closeAll()|-|Deletes the panel for every player but keeps them in the panel's player list|
|:remove(E)|-|Removes the player from the panel's player list and closes the panel|
|:removeAll()|-|Removes the panel for every player and clears the panel's player list|









<a name="DFrame"><h3>DFrame (xdf)</h3></a>

| Function | Parameters |Description |
|----------|------------|------------|
|dframe(N)|Index|Creates a new dframe panel|
|xdf:setTitle(S)|Title|Sets the frame's title|
|xdf:setSizable(N)|Sizeable|Allows the player to resize the frame window|
|xdf:showCloseButton(N)|-|Shows/Hides the close button of the frame|
|xdf:setDeleteOnClose(N)|-|Hide the panel instead of deleting it when the close button is pressed|
|xdf:center()|-|Positions the frame in the center of the screen |
|xdf:enableMouseInput(N)|-|Enables/Disables the mouse input for the frame|
|xdf:enableKeyboardInput(N)|-|Enables/Disables the keyboard input for the frame|








<a name="DPanel"><h3>DPanel (xdp)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dpanel(N)|Index|Creates a new dframe panel|
|dpanel(N,N)|Index,Parent Index|Creates a new dpanel panel and sets it's parent|
|dpanel(N,XDF)|Index,Parent|Creates a new dpanel panel and sets it's parent|
|xdp:enableMouseInput(N)|-|Enables/Disables the mouse input for the panel|
|xdp:enableKeyboardInput(N)|-|Enables/Disables the keyboard input for the panel|





<a name="DButton"><h3>DButton (xdb)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dbutton(N)|Index|Creates a new dbutton panel|
|dbutton(N,N)|Index,Parent Index|Creates a new dbutton panel and sets it's parent|
|dbutton(N,XDF or XDP)|Index,Parent|Creates a new dbutton panel and sets it's parent|
|xdb:setTextColor(V,V,V,V)|normal,pressed, hover, disabled|Sets the colors of the button accordingly|
|xdb:setTextColor(V4,V4,V4,V4)|normal,pressed, hover, disabled|Sets the colors of the button accordingly|
|xdb:setText(S)|-|Sets the label of the button|
|xdb:setRadius(N)|-|Sets the corner rounding of the button|




<a name="DCheckBox"><h3>DCheckBox (xdc)</h3></a>


<a name="DColorMixer"><h3>DColorMixer (xdm)</h3></a>


<a name="DLabel"><h3>DLabel (xdl)</h3></a>


<a name="DListView"><h3>DListView (xdv)</h3></a>


<a name="DPropertySheet"><h3>DPropertySheet (xdo)</h3></a>


<a name="DSlider"><h3>DSlider (xds)</h3></a>


<a name="DTextEntry"><h3>DTextEntry (xdt)</h3></a>
