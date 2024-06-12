## Examples for different types

<ul>
<li><a href="#dcombobox">DCombobox</a></li>
<li><a href="#dtextentry">DTextentry</a></li>
<li><a href="#dslider">DSlider</a></li>
<li><a href="#dbutton">DButton</a></li>
<li><a href="#dpropertysheet">DPropertysheet</a></li>
<li><a href="#dlistview">DListview</a></li>
<li><a href="#dpanel">DPanel</a></li>
<li><a href="#dmodelpanel">DModelpanel</a></li>
<li><a href="#dspawnicon">DSpawnicon [WIP]</a></li>
<li><a href="#dlabel">DLabel [WIP]</a></li>
<li><a href="#dimagebutton">DImagebutton [WIP]</a></li>
<li><a href="#dframe">DFrame [WIP]</a></li>
<li><a href="#dcolormixer">DColormixer [WIP]</a></li>
<li><a href="#dcheckboxlabel">DCheckboxlabel [WIP]</a></li>
<li><a href="#dcheckbox">DCheckbox [WIP]</a></li>
</ul>

---

<a name="dcombobox"><h3>DCombobox Example</h3></a>

```golo
@name DCombobox_Example
@persist Frame:dframe CBPositions:dcombobox

if(first()) {
    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    CBPositions = dcombobox(2, Frame)
    CBPositions:setPos(20,60)
    CBPositions:setWidth(100)
    CBPositions:setText("Select Target")
    
    #fill the combobox with labels and data
    CBPositions:addChoice("Point A",vec(100,100,100))
    CBPositions:addChoice("Point B",vec(-300,-300,500))
    CBPositions:addChoice("Point C",vec(0,0,0))
    CBPositions:addChoice("Point D",vec(1,2,3))

    CBPositions:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    if(ID == CBPositions:id()) {
        # the vguiClk event will aways return the data from the player that interacted with the element
        # to get the selected option use
        print("Selected option:", CBPositions:getValue(Player))
        # or
        print("Selected option:", Values["value", string])
        
        # to grab the data you can also use CBPositions:getData(Player) however since
        # it's impossible to have different return types in e2 it will always return the value converted to a string
        # a better approach is to use the 'Values' table provided by the vguiClk event
        # here you need to specify the same type you used to create the choice with addChoice(...) above
        local SelectedLocation = Values["data",vector]
        print("Data: ", SelectedLocation)

        # to see everything inside 'Values' use:
        # printTable(Values)
    }
}
```
<details>
    <summary>(Obsolete) Old way</summary>


```golo
@name DCombobox_Example
@persist Frame:dframe CBPositions:dcombobox

if(first()) {
    runOnVgui(1)

    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    CBPositions = dcombobox(2, Frame)
    CBPositions:setPos(20,60)
    CBPositions:setWidth(100)
    CBPositions:setText("Select Target")
    
    #fill the combobox with labels and data
    CBPositions:addChoice("Point A",vec(100,100,100))
    CBPositions:addChoice("Point B",vec(-300,-300,500))
    CBPositions:addChoice("Point C",vec(0,0,0))
    CBPositions:addChoice("Point D",vec(1,2,3))

    CBPositions:create()
}elseif(vguiClk()) {
    if(vguiClkPanelID() == CBPositions) {
        #provide the player you wanna retrieve the value from
        print("Selected option:", CBPositions:getValue(vguiClkPlayer()))

        #using vguiClkValuesTable because getData automatically converts it to a string
        #vguiClkValuesTable will aways return the data from the player that interacted 
        #with the element (see vguiClkPlayer())
        local SelectedLocation = vguiClkValuesTable()["data",vector]
        print("Data: ", SelectedLocation)
    }
}
```
</details>

<a name="dtextentry"><h3>DTextEntry Example</h3></a>

```golo
@name DTextentry_Example
@persist Frame:dframe EdName:dtextentry BtnPrint:dbutton

if(first()) {
    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    EdName = dtextentry(2, Frame)
    EdName:setPos(20,50)
    EdName:create()
    
    BtnPrint = dbutton(3, Frame)
    BtnPrint:setPos(20,80)
    BtnPrint:setText("Print")
    BtnPrint:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    printTable(Values)
    if(ID == BtnPrint:id()) {
        local Text = EdName:getText(Player)
        print(format("Hello %s, your message is: %s",Player:name(), Text))
    }
}
```

<details>
    <summary>(Obsolete) Old way</summary>


```golo
@name DTextentry_Example
@persist Frame:dframe EdName:dtextentry BtnPrint:dbutton

if(first()) {
    runOnVgui(1)

    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    EdName = dtextentry(2, Frame)
    EdName:setPos(20,50)
    EdName:create()
    
    BtnPrint = dbutton(3, Frame)
    BtnPrint:setPos(20,80)
    BtnPrint:setText("Print")
    BtnPrint:create()
}elseif(vguiClk()){
    if(vguiClkPanelID() == BtnPrint) {
        local Text = EdName:getText(vguiClkPlayer())
        print(format("Hello %s, your message is: %s",vguiClkPlayer():name(), Text))
    }
}
```
</details>


<a name="dslider"><h3>DSlider Example</h3></a>

```
@name DSlider_Example
@persist Frame:dframe SlDistance:dslider BtnSpawn:dbutton

if(first()) {
    Frame = dframe(1)
    Frame:setPos(80,200)
    Frame:setSize(300, 110)
    Frame:makePopup()
    Frame:create()
    
    SlDistance = dslider(2, Frame)
    SlDistance:setPos(20,50)
    SlDistance:setMin(0)
    SlDistance:setMax(200)
    SlDistance:setValue(30)
    SlDistance:setDecimals(0)
    SlDistance:setWidth(280)
    SlDistance:create()
    
    BtnSpawn = dbutton(3, Frame)
    BtnSpawn:setPos(20,80)
    BtnSpawn:setText("Spawn")
    BtnSpawn:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    printTable(Values)
    if(ID == BtnSpawn:id()) {
        print("Spawning")
        local Distance = SlDistance:getValue(Player)
        propSpawn("models/props_borealis/bluebarrel001.mdl", entity():toWorld(vec(0,0,Distance)), ang(), 1)
    }
}
```

<details>
    <summary>(Obsolete) Old way</summary>

```golo
@name DSlider_Example
@persist Frame:dframe SlDistance:dslider BtnSpawn:dbutton

if(first()) {
    runOnVgui(1)

    Frame = dframe(1)
    Frame:setPos(80,200)
    Frame:setSize(300, 110)
    Frame:makePopup()
    Frame:create()
    
    SlDistance = dslider(2, Frame)
    SlDistance:setPos(20,50)
    SlDistance:setMin(0)
    SlDistance:setMax(200)
    SlDistance:setValue(30)
    SlDistance:setDecimals(0)
    SlDistance:setWidth(280)
    SlDistance:create()
    
    BtnSpawn = dbutton(3, Frame)
    BtnSpawn:setPos(20,80)
    BtnSpawn:setText("Spawn")
    BtnSpawn:create()
}elseif(vguiClk()){
    if(vguiClkPanelID() == BtnSpawn) {
        print("Spawning")
        local Distance = SlDistance:getValue(vguiClkPlayer())
        propSpawn("models/props_borealis/bluebarrel001.mdl", entity():toWorld(vec(0,0,Distance)), ang(), 1)
    }
}
```
</details>

<a name="dbutton"><h3>DButton Example</h3></a>

```
@name DButton_Example
@persist Frame:dframe Btn:dbutton

if(first()) {
    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    Btn = dbutton(2, Frame)
    Btn:setPos(50,50)
    Btn:setText("Click me!")
    Btn:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    if(ID == Btn:id()) {
        print("Button clicked!")
    }
}
```
<details>
    <summary>(Obsolete) Old way</summary>

```golo
@name DButton_Example
@persist Frame:dframe Btn:dbutton

if(first()) {
    runOnVgui(1)

    Frame = dframe(1)
    Frame:center()
    Frame:makePopup()
    Frame:create()
    
    Btn = dbutton(2, Frame)
    Btn:setPos(50,50)
    Btn:setText("Click me!")
    Btn:create()
}elseif(vguiClk()){
    if(vguiClkPanelID() == Btn) {
        print("Button clicked!")
    }
}
```
</details>

<a name="dpropertysheet"><h3>DPropertySheet Example</h3></a>
```golo
@name DPropertySheet_Example
@persist Frame:dframe [PnlServerInfo PnlOwnerInfo]:dpanel PS:dpropertysheet L:dlabel 
 
if(first()){
    Frame = dframe(1)
    Frame:setTitle("")
    Frame:setSize(500,530)
    Frame:center()
    Frame:makePopup()
    Frame:create()
 
    #create 2 panels which will represent a tab for the propertySheet
    PnlServerInfo = dpanel(2)
    PnlServerInfo:create()

    PnlOwnerInfo = dpanel(3)
    PnlOwnerInfo:create()
 
    #create the propertysheet and add the 2 tab panels
    PS = dpropertysheet(4, Frame)
    PS:addSheet("Server Information",PnlServerInfo,"icon16/box.png")
    PS:addSheet("Owner Information ",PnlOwnerInfo,"icon16/tick.png")
    PS:dock(_DOCK_FILL)
    PS:create()
 
    #create label and parent to server tab
    L = dlabel(5, PnlServerInfo) 
    L:setText("Server Name: " + hostname())
    L:setTextColor(vec(0,0,0))
    L:setWidth(200)
    L:setPos(20,20)
    L:create()
 
    #create label and parent to owner info tab
    L = dlabel(6, PnlOwnerInfo) 
    L:setText("Health: " + owner():health())
    L:setTextColor(vec(0,0,0))
    L:setWidth(200)
    L:setPos(20,20)
    L:create()
}
```


<a name="dlistview"><h3>DListview Example</h3></a>

```golo
@name DListview_Example
@persist Frame:dframe DListview:dlistview 
@persist [BtnPrint BtnAdd]:dbutton

if(first()) {
    Frame = dframe(1)
    Frame:setPos(80,200)
    Frame:setSize(500, 300)
    Frame:setSizable(1)
    Frame:makePopup()
    #enableKeyboardInput() needs to be called after makePopup()
    Frame:enableKeyboardInput(0) 
    Frame:create()
    
    DListview = dlistview(2, Frame)
    DListview:dock(_DOCK_FILL)
    DListview:addColumn("First Column (Name)")
    DListview:addColumn("Second Column (Position)", 200)
    DListview:addColumn("Third Column (Time)")
    #uncomment to use multiselect
    DListview:setMultiSelect(1)
    DListview:create()
    
    BtnAdd = dbutton(3, Frame)
    BtnAdd:dock(_DOCK_BOTTOM)
    BtnAdd:setText("Add record")
    BtnAdd:create()

    BtnPrint = dbutton(4, Frame)
    BtnPrint:dock(_DOCK_BOTTOM)
    BtnPrint:setText("Print selected entry")
    BtnPrint:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    if(ID == DListview:id()) {
        # gets triggered when a player selects an entry in the listview
        # print("Received selection update from " + Player:name())
        # print("Selected Data: ")
        # print("--------------")
        # printTable(Values)
        # print("--------------")
    }elseif(ID == BtnPrint:id()) {
        print("Spawning")
        # retrieves the last selected value of dlistview from the specified player
        local SelectedLines = DListview:getValues(Player)
        printTable(SelectedLines)
    }elseif(ID == BtnAdd:id()) {
        DListview:addLine(Player:name(),
            round(Player:pos()):toString(), round(curtime()))
        # Sort by time-column after adding line
        DListview:sortByColumn(3, 1)
        DListview:modify()
    }
}
```
<details>
    <summary>(Obsolete) Old way</summary>

```golo
@name DListview_Example
@persist Frame:dframe DListview:dlistview 
@persist [BtnPrint BtnAdd]:dbutton

if(first()) {
    runOnVgui(1)

    Frame = dframe(1)
    Frame:setPos(80,200)
    Frame:setSize(500, 300)
    Frame:setSizable(1)
    Frame:makePopup()
    #enableKeyboardInput() needs to be called after makePopup()
    Frame:enableKeyboardInput(0) 
    Frame:create()
    
    DListview = dlistview(2, Frame)
    DListview:dock(_DOCK_FILL)
    DListview:addColumn("Second Column (Position)", 200)
    DListview:addColumn("Third Column (Time)")
    DListview:addColumn("First Column (Name)",0,1)
    #uncomment to use multiselect
    #DListview:setMultiSelect(1)
    DListview:create()
    
    BtnAdd = dbutton(3, Frame)
    BtnAdd:dock(_DOCK_BOTTOM)
    BtnAdd:setText("Add record")
    BtnAdd:create()

    BtnPrint = dbutton(4, Frame)
    BtnPrint:dock(_DOCK_BOTTOM)
    BtnPrint:setText("Print selected entry")
    BtnPrint:create()
}elseif(vguiClk()){
    if(vguiClkPanelID() == DListview) {
        #gets triggered when a player selects an entry in the listview
        #print("Received selection update from " + vguiClkPlayer():name())
        #print("Selected Data: ")
        #print("--------------")
        #printTable(vguiClkValuesTable())
        #print("--------------")
    }elseif(vguiClkPanelID() == BtnPrint) {
        print("Spawning")
        #retrieves the last selected value of dlistview from the specified player
        local SelectedLines = DListview:getValues(vguiClkPlayer())
        printTable(SelectedLines)
    }elseif(vguiClkPanelID() == BtnAdd) {
        DListview:addLine(vguiClkPlayer():name(), 
            round(vguiClkPlayer():pos()):toString(), round(curtime()))
        #Sort by time-column after adding line
        DListview:sortByColumn(3, 1)
        DListview:modify()
    }
}
```
</details>


<a name="dpanel"><h3>DPanel Example</h3></a>
```golo
@name DPanel_Example
@persist Frame:dframe [PnlFill PnlLeft PnlTop PnlRight PnlBottom]:dpanel
#@persist Frame2:dframe [PnlArray]:array

if(first()) {
    #No need for runOnVgui(1) since there are no elements to interact with

    Frame = dframe(1)
    Frame:center()
    Frame:setSize(500, 500)
    Frame:makePopup()
    Frame:create()
    
    #The order in which you set the docking determines 
    #how it appears in the frame
    PnlFill = dpanel(2, Frame)
    PnlFill:setColor(randvec(0,255))
    PnlFill:dock(_DOCK_FILL)
    PnlFill:create()

    PnlLeft = dpanel(3, Frame)
    PnlLeft:setColor(randvec(0,255))
    PnlLeft:dock(_DOCK_LEFT)
    PnlLeft:create()

    PnlTop = dpanel(4, Frame)
    PnlTop:setColor(randvec(0,255))
    PnlTop:dock(_DOCK_TOP)
    PnlTop:create()

    PnlRight = dpanel(5, Frame)
    PnlRight:setColor(randvec(0,255))
    PnlRight:dock(_DOCK_RIGHT)
    PnlRight:create()

    PnlBottom = dpanel(6, Frame)
    PnlBottom:setColor(randvec(0,255))
    PnlBottom:dock(_DOCK_BOTTOM)
    PnlBottom:create()

    


    #The following example serves no purpose, its just to make clear that docking types are simple numbers
    #uncomment second @persist line at the beginning of the file

    #Frame2 = dframe(10)
    #Frame2:center()
    #Frame2:setSize(500, 500)
    #Frame2:makePopup()
    #Frame2:create()
    
    #Since docking constants are just numbers, we can use a for loop 
    #to simplify this example
    #print(_DOCK_FILL)  #1
    #print(_DOCK_LEFT)  #2
    #print(_DOCK_TOP)   #3
    #print(_DOCK_RIGHT) #4
    #print(_DOCK_BOTTOM)#5
    
    #for(I=1, 5) {
    #    Pnl = dpanel(10 + I, Frame2)
    #    Pnl:setColor(randvec(0,255))
    #    Pnl:dock(I)
    #    Pnl:create()    
    #    PnlArray[I, dpanel] = Pnl
    #}
}
```

<a name="dmodelpanel"><h3>DModelPanel Example</h3></a>
```golo
@name DModelPanel_Example
@persist Frame:dframe ModelPanel:dmodelpanel Models:array

if(first()) {
    Frame = dframe(1)
    Frame:setSize(400,400)
    Frame:center()
    Frame:makePopup()
    Frame:create()
        
    ModelPanel = dmodelpanel(2, Frame)
    ModelPanel:setModel(owner():model())
    ModelPanel:dock(_DOCK_FILL)

    # This will try to autoadjust the camera's position for each model
    ModelPanel:autoAdjust()

    ModelPanel:create()
    
    Models = array(
        "models/props_c17/oildrum001.mdl",
        "models/props_borealis/bluebarrel001.mdl",
        "models/Cranes/crane_frame.mdl",
        "models/props_c17/chair02a.mdl"
    )
}

event vguiClk(Player:entity, ID:number, Values:table) {
    if(ID == ModelPanel:id()) {
        printTable(Values)
        print("DModelPanel clicked!")

        # change to a new random model
        ModelPanel:setModel(Models[randint(1,4),string])

        # Only update the model for the player that clicked
        ModelPanel:modify(array(Player))

        # Retrieve the new model after calling modify() with getModel
        print("Selected Model: " + ModelPanel:getModel(Player))
    }
}
```
