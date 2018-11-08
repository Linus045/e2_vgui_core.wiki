<br />## Supported Panels
<ul>
<li><a href="#Default_Functions">Default Functions</a></li>
<li><a href="#DFrame">DFrame</a></li>
<li><a href="#DPanel">DPanel</a></li>
<li><a href="#DButton">DButton</a></li>
<li><a href="#DCheckBox">DCheckBox</a></li>
<li><a href="#DCheckBoxLabel">DCheckBoxLabel</a></li>
<li><a href="#DColorMixer">DColorMixer</a></li>
<li><a href="#DComboBox">DComboBox</a></li>
<li><a href="#DLabel">DLabel</a></li>
<li><a href="#DListView">DListView</a></li>
<li><a href="#DModelPanel">DModelPanel</a></li>
<li><a href="#DPropertySheet">DPropertySheet</a></li>
<li><a href="#DSlider">DSlider</a></li>
<li><a href="#DTextEntry">DTextEntry</a></li>
</ul>

***


Every panel has an internal list of players. This player list keeps track of who can see the panel and are targeted when you call create() or modify(). By default this list only contains the E2 owner.<br />
You can edit this list by using the `PNL:addPlayer(E)`/`PNL:removePlayer(E)`/`PNL:setPlayers()` function.<br />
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

#5. If you want to change attributes you have to call modify() to apply changes
Dframe:setColor(vec(255,120,120))
Dframe:modify()
```


<a name="Default_Functions"><h3>Default Functions</h3></a>

These functions can be used on any panel element.

| Function | Parameters | Description | Return |
|----------|------------|-------------|--------|
|:setPos(V2)|-|Sets the position of the panel|-|
|:setPos(N,N)|-|-|-|
|:getPos(E)|Player|Returns the position of the panel|V2|
|:setSize(V2)|-|Sets the size of the panel|-|
|:setSize(N,N)|Width,Heigth|-|-|
|:getSize(E)|Player|Returns the size of the panel|V2|
|:setWidth(N)|-|Sets the width of the panel|-|
|:getWidth(E)|Player|Returns the width of the panel|N|
|:setHeight(N)|-|Sets the height of the panel|-|
|:getHeight(E)|Player|-|N|
|:setColor(V)|Color|Sets the color of the panel (style differs between panels)|-|
|:setColor(V4)|Color|-|-|
|:setColor(N,N,N)|Red,Green,Blue|-|-|
|:setColor(N,N,N,N)|Red,Green,Blue,Alpha|-|-|
|:getColor(E)|Player|Returns the color of the panel|N|
|:setVisible(N)|Visible|Hides/Shows the panel|-|
|:setVisible(N,E)|Visible,Player|Hides/Shows the panel and automatically calls :modify internally (no need to call :modify() afterwards). Meant to be used when you wanna use chat commands to hide/show the panel on a single player|-|
|:isVisible(E)|Player|Returns whether the panel is visible or not|N|
|:dock(N)|Dock Enum|Sets the dock type of the panel (see `_DOCK_*` constants in E2)|-|
|:dockMargin(N,N,N,N)|Left,Top,Right,Bottom|Sets the dock margin of the panel. The dock margin is the extra space that will be left around the edge when this element is docked inside its parent element|-|
|:dockPadding(N,N,N,N)|Left,Top,Right,Bottom|Sets the dock padding of the panel. The dock padding is the extra space that will be left around the edge when child elements are docked inside this element|-|
|:create()|-|Creates the panel|-|
|:create(R)|-|Creates the panel for the players inside the array|-|
|:modify()|-|Modifies the panel, can only be called if create() has already been called|-|
|:modify(R)|-|Modifies the panel for the players inside the array, can only be called if create() has already been called|-|
|:closePlayer(E)|-|Deletes the panel for the given player but keeps him in the panel's player list|-|
|:closeAll()|-|Deletes the panel for every player but keeps them in the panel's player list|-|
|:addPlayer(E)|-|Adds the player to the panel's player list|-|
|:removePlayer(E)|-|Removes the player from the panel's player list|E|
|:remove(E)|-|Removes the player from the panel's player list and closes the panel|-|
|:removeAll()|-|Removes the panel for every player and clears the panel's player list|-|
|:setPlayers(R)|Players|sets the panel's player list|-|
|:getPlayers()|-|Returns the the panel's player list|R|







<a name="DFrame"><h3>DFrame (xdf)</h3></a>

| Function | Parameters |Description |
|----------|------------|------------|
|dframe(N)|Index|Creates a new dframe panel|
|xdf:setTitle(S)|-|Sets the frame's title|
|xdf:setSizable(N)|-|Allows the player to resize the frame window|
|xdf:setBackgroundBlur(N)|-|Blurs the background|
|xdf:showCloseButton(N)|-|Shows/Hides the close button of the frame|
|xdf:setDeleteOnClose(N)|-|Hide the panel instead of deleting it when the close button is pressed|
|xdf:center()|-|Positions the frame in the center of the screen |
|xdf:setIcon(S)|-|The image file to use, relative to '/materials/'Icon names can be found here: http://wiki.garrysmod.com/page/Silkicons <br /> Note: use \"icon16/<Icon-name>.png\" as material name for icons.<br />e.g. \"icon16/accept.png\"|
|xdf:enableMouseInput(N)|-|Enables/Disables the mouse input for the frame|
|xdf:enableKeyboardInput(N)|-|Enables/Disables the keyboard input for the frame|








<a name="DPanel"><h3>DPanel (xdp)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dpanel(N)|Index|Creates a new dframe panel|
|dpanel(N,N)|Index,Parent Index|Creates a new dpanel panel and sets it's parent|
|dpanel(N,XDF)|Index,Parent|Creates a new dpanel panel and sets it's parent|
|xdp:center()|-|Positions the panel in the center of the screen |





<a name="DButton"><h3>DButton (xdb)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dbutton(N)|Index|Creates a new dbutton panel|
|dbutton(N,N)|Index,Parent Index|Creates a new dbutton panel and sets it's parent|
|dbutton(N,XDF or XDP)|Index,Parent|Creates a new dbutton panel and sets it's parent|
|xdb:setTextColor(V,V,V,V)|normal,pressed, hover, disabled|Sets the colors of the button accordingly|
|xdb:setTextColor(V4,V4,V4,V4)|normal,pressed, hover, disabled|Sets the colors of the button accordingly|
|xdb:setText(S)|-|Sets the label of the button|
|xdb:setCornerRadius(N)|-|Sets the corner rounding of the button|
|xdb:setIcon(S)|-|The image file to use, relative to \"/materials/\" <br /> Icon names can be found here: http://wiki.garrysmod.com/page/Silkicons <br /> Note: use \"icon16/<Icon-name>.png\" as material name for icons.<br />e.g. \"icon16/accept.png\"|
|xdb:setEnabled(N)|-|Enables/Disables the button|




<a name="DCheckBox"><h3>DCheckBox (xdc)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dcheckbox(N)|Index|Creates a new dcheckbox panel|
|dcheckbox(N,N)|Index,Parent Index|Creates a new dcheckbox panel and sets it's parent|
|dcheckbox(N,XDF or XDP)|Index,Parent|Creates a new dcheckbox panel and sets it's parent|
|xdc:setChecked(N)|-|Sets the checked state of the checkbox.|

<a name="DCheckBoxLabel"><h3>DCheckBoxLabel (xbl)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dcheckboxlabel(N)|Index|Creates a new dcheckboxlabel panel|
|dcheckboxlabel(N,N)|Index,Parent Index|Creates a new dcheckboxlabel panel and sets it's parent|
|dcheckboxlabel(N,XDF or XDP)|Index,Parent|Creates a new dcheckboxlabel panel and sets it's parent|
|xbl:setChecked(N)|-|Sets the checked state of the checkbox.|
|xbl:setText(S)|-|Sets the label of the checkbox.|
|xbl:setIndent(N)|-|Sets the indent of the label.|


<a name="DColorMixer"><h3>DColorMixer (xde)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dcolormixer(N)|Index|Creates a new dcolormixer panel|
|dcolormixer(N,N)|Index,Parent Index|Creates a new dcolormixer panel and sets it's parent|
|dcolormixer(N,XDF or XDP)|Index,Parent|Creates a new dcolormixer panel and sets it's parent|
|xde:setText(S)|-|Sets the label of the colormixer.|
|xde:showPalette(N)|-|Displays the palette.|
|xde:showAlphaBar(N)|-|Displays the alpha bar.|
|xde:showWangs(N)|-|Displays the wangs.|




<a name="DComboBox"><h3>DComboBox (xcb)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dcombobox(N)|Index|Creates a new dcombobox panel|
|dcombobox(N,N)|Index,Parent Index|Creates a new dcombobox panel and sets it's parent|
|dcombobox(N,XDF or XDP)|Index,Parent|Creates a new dcombobox panel and sets it's parent|
|xcb:addChoice(S,S)|-|Adds a choice to the menu.|
|xcb:addChoice(S,N)|-|Adds a choice to the menu.|
|xcb:addChoice(S,XV2)|-|Adds a choice to the menu.|
|xcb:addChoice(S,V)|-|Adds a choice to the menu.|
|xcb:addChoice(S,XV4)|-|Adds a choice to the menu.|
|xcb:addChoice(S,R)|-|Adds a choice to the menu.|
|xcb:addChoice(S,T)|-|Adds a choice to the menu.|
|xcb:clear()|-|Clears the menu.|
|xcb:setText(S)|-|Sets the label of the colormixer.|
|xcb:setSortItems(N)|-|Whether or not to sort the menu alphabetically.|
|xcb:addChoices(R)|-|Adds the individual entries to the combobox. 'Name' and 'Data' will be the value and index of the entry.|
|xcb:addChoices(T)|-|Adds the individual entries to the combobox. 'Name' and 'Data' will be the key and value of the entry.|



<a name="DLabel"><h3>DLabel (xdl)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dlabel(N)|Index|Creates a new dlabel panel|
|dlabel(N,N)|Index,Parent Index|Creates a new dlabel panel and sets it's parent|
|dlabel(N,XDF or XDP)|Index,Parent|Creates a new dlabel panel and sets it's parent|
|xdl:setTextColor(V)|-|Sets the text color.|
|xdl:setTextColor(V,N)|-|Sets the text color and alpha value.|
|xdl:setTextColor(XV4)|-|Sets the text color and alpha value.|
|xdl:setTextColor(N,N,N)|-|Sets the text color.|
|xdl:setTextColor(N,N,N,N)|-|Sets the text color and alpha value.|
|xdl:setText(S)|-|Sets the text of the label.|
|xdl:setFont(S)|-|Sets the font of the label.|
|xdl:setFont(S,N)|-|Sets the font and textsize of the label.|
|xdl:setDrawOutlinedRect(V)|-|Draws an outlined rectangle around the label.|
|xdl:setDrawOutlinedRect(XV4)|-|Draws an outlined rectangle around the label.|
|xdl:setAutoStretchVertical(N)|-|Automatically strech in the vertical direction to fit the text.|
|xdl:setWrap(N)|-|Automatically wrap the text to fit the width of the label.|


<a name="DListView"><h3>DListView (xdv)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dlistview(N)|Index|Creates a new dlistview panel|
|dlistview(N,N)|Index,Parent Index|Creates a new dlistview panel and sets it's parent|
|dlistview(N,XDF or XDP)|Index,Parent|Creates a new dlistview panel and sets it's parent|
|xdv:addColumn(S)|-|Adds a column to the list.|
|xdv:addColumn(S,N)|-|Adds a column to the list at the given position.|
|xdv:addLine(...)|-|Adds a new line to the list.|
|xdv:setTextColor(V)|-|Sets the text color.|
|xdv:clear()|-|Clears the list.|
|xdv:removeLine(N)|Index|Removes a line from the list. (Note: Indices don't push down)|
|xdv:sortByColumn(N,N)|ColumnIndex,Descending|Sorts the list by the selected column. Second parameter specifies whether in descending order or not|




<a name="DModelPanel"><h3>DModelPanel (xdk)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dmodelpanel(N)|Index|Creates a new dmodelpanel panel|
|dmodelpanel(N,N)|Index,Parent Index|Creates a new dmodelpanel panel and sets it's parent|
|dmodelpanel(N,XDF or XDP)|Index,Parent|Creates a new dmodelpanel panel and sets it's parent|
|xdk:setFOV(N)|-|Sets the panel camera's FOV (field of view).|
|xdk:setCamPos(V)|-|Sets the position of the camera.|
|xdk:setLookAt(V)|-|Makes the panel's camera face the given position.|
|xdk:setLookAng(A)|-|Sets the angles of the camera.|
|xdk:autoAdjust()|-|Tries to adjusts the camera's settings to show the whole model.|
|xdk:setRotateModel(N)|-|Whether or not the model should rotate.|
|xdk:setAmbientLight(V)|-|Sets the ambient light color.|
|xdk:setAmbientLight(N,N,N)|-|Sets the ambient light color.|
|xdk:setAnimated(N,N,N)|-|Whether or not the model should animate.|
|xdk:setDirectionalLight(N,V)|-|Creates a directional light and sets the color and direction. Use _BOX_* constants to set the direction.|
|xdk:setDrawOutlinedRect(V)|-|Draws an outlined rectangle around the model panel.|
|xdk:setDrawOutlinedRect(XV4)|-|Draws an outlined rectangle around the model panel.|




<a name="DPropertySheet"><h3>DPropertySheet (xdo)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dpropertysheet(N)|Index|Creates a new dpropertysheet panel|
|dpropertysheet(N,N)|Index,Parent Index|Creates a new dpropertysheet panel and sets it's parent|
|dpropertysheet(N,XDF or XDP)|Index,Parent|Creates a new dpropertysheet panel and sets it's parent|
|xdo:addSheet(S,XDP,S)|Label,Panel,Icon/Material|Adds a new tab.Icon names can be found here:<br /> http://wiki.garrysmod.com/page/Silkicons <br />Note: use \"icon16/<Icon-name>.png\" as material name for icons.<br /> e.g. \"icon16/accept.png\"|
|xdo:closeTab(S)|Name|Closes the tab with the given name. Doesn't work if there is only one tab left.|

<a name="DSlider"><h3>DSlider (xds)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dslider(N)|Index|Creates a new dslider panel|
|dslider(N,N)|Index,Parent Index|Creates a new dslider panel and sets it's parent|
|dslider(N,XDF or XDP)|Index,Parent|Creates a new dslider panel and sets it's parent|
|xds:setText(S)|-|Sets the label of the slider.|
|xds:setMin(N)|-|Sets the minimal value.|
|xds:setMax(N)|-|Sets the maximal value.|
|xds:setDecimals(N)|-|Sets the desired amount of numbers after the decimal point.|
|xds:setValue(N)|-|Sets the value of the slider.|
|xds:setDark(N)|-|Sets the color of the slider to black.|

<a name="DTextEntry"><h3>DTextEntry (xdt)</h3></a>

| Function | Parameters | Description |
|----------|------------|-------------|
|dtextentry(N)|Index|Creates a new dtextentry panel|
|dtextentry(N,N)|Index,Parent Index|Creates a new dtextentry panel and sets it's parent|
|dtextentry(N,XDF or XDP)|Index,Parent|Creates a new dtextentry panel and sets it's parent|
|xdt:setText(S)|-|Sets the label of the text entry.|
