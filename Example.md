<h1>Simple Examples</h1>
<ul>
<li><a href="#chat_controlled_panel">Control panel via chat</a></li>
<li><a href="#button_interaction">Button Interactions</a></li>
<li><a href="#vehicle_controlled_panel">Link to vehicle</a></li>
</ul>

<h3>Exampes from demo video</h3>
<ul>
<li><a href="#voting_panel">Simple voting panel</a></li>
<li><a href="#hud_time_panel">Simple HUD panel</a></li>
<li><a href="#missle_launcher">Missle Launcher</a></li>
</ul>

<a name="chat_controlled_panel"><h3>Control panel via chat</h3></a>
A simple panel you can open and close with a chat command.

```golo
@persist Frame:dframe

if(first()) {
    #add all players to the default list
    vguiDefaultPlayers(players())
    Frame = dframe(1)
    Frame:setSize(150,150)
    Frame:center() #puts the frame in the center of the screen
    Frame:setVisible(0) #makes the panel invisible
    Frame:setDeleteOnClose(0) # only hides the panel when the close button is pressed, not delete it
    Frame:makePopup() #makes the panel move in the foreground
    Frame:create() #creates the panel on the clients
}

event chat(Player:entity, Message:string, Team:number) {
    if(Message=="menu") {
        local Visible = Frame:isVisible(Player) #get the current visible status of the panel of a specific player
        Frame:setVisible(!Visible) #inverse the status (makes it visible if it's invisible and visible if it's invisible)
        Frame:modify(array(Player)) #apply changes only to the player who executed the command
    }
}
```

<details>
    <summary>(Obsolete) Old way</summary>

```golo
@persist Frame:dframe

if(first()) {
    runOnChat(1)
    #add all players to the default list
    vguiDefaultPlayers(players())
    Frame = dframe(1)
    Frame:setSize(150,150)
    Frame:center() #puts the frame in the center of the screen
    Frame:setVisible(0) #makes the panel invisible
    Frame:setDeleteOnClose(0) # only hides the panel when the close button is pressed, not delete it
    Frame:makePopup() #makes the panel move in the foreground
    Frame:create() #creates the panel on the clients
}
if(chatClk()) {
    if(lastSaid()=="menu") {
        local Visible = Frame:isVisible(lastSpoke()) #get the current visible status of the panel of a specific player
        Frame:setVisible(!Visible) #inverse the status (makes it visible if it's invisible and visible if it's invisible)
        Frame:modify(array(lastSpoke())) #apply changes only to the player who executed the command
    }
}
```
</details>

<br />

<a name="button_interaction"><h3>Button Interactions</h3></a>
A simple menu that shows how to interact with buttons.

```golo
@persist Main:dframe [Button Button2]:dbutton


if(first()) {
    vguiDefaultPlayers(players()) #add all players to the default list

    Main = dframe(1)
    Main:setTitle("Menu")
    Main:setPos(60,300)
    Main:setColor(255,120,120)
    Main:setDeleteOnClose(0) #only hides the panel when closing it instead of deleting it
    Main:setVisible(0)
    Main:makePopup()
    Main:enableKeyboardInput(0) #disables the keyboard input, you can still move but your mouse is locked on the panel
                                #needs to be called after :makePopup()
    Main:create()
    
    
    Button = dbutton(2,1)
    Button:setPos(15,25)
    Button:setText("Change Color")
    Button:setIcon("icon16/arrow_refresh.png")
    Button:setSize(110,40)
    Button:create()

    Button2 = dbutton(3,1)
    Button2:setPos(15,70)
    Button2:setText("Spawn Prop")
    Button2:setIcon("icon16/package_add.png")
    Button2:setSize(110,40)
    Button2:create()

}

event chat(Player:entity, Message:string, Team:number) {
    if(Message == "menu") {
        Main:setVisible(!Main:isVisible(Player))
        Main:modify(array(Player))
    }
}

#this get's triggered when any player interacts with an vgui element (presses a button/clicking on a list/etc.)
event vguiClk(Player:entity, ID:number, Values:table) {
    switch(ID) { #switch-case statement to differenciate from different elements
        case 2,
            Main:setColor(randvec(0,255))
            Main:modify(array(Player))
        break
        case 3,
            local AimPos = Player:aimPos()
            propSpawn("models/props_junk/cardboard_box001a.mdl",AimPos + vec(0,0,50),0)
        break
    }
}
```
<details>
    <summary>(Obsolete) Old way</summary>

```golo
@persist Main:dframe [Button Button2]:dbutton


if(first()) {
    runOnChat(1) 
    runOnVgui(1) #use runOnVgui to execute the E2 when an interaction with the a vgui element happens
    vguiDefaultPlayers(players()) #add all players to the default list

    Main = dframe(1)
    Main:setTitle("Menu")
    Main:setPos(60,300)
    Main:setColor(255,120,120)
    Main:setDeleteOnClose(0) #only hides the panel when closing it instead of deleting it
    Main:setVisible(0)
    Main:makePopup()
    Main:enableKeyboardInput(0) #disables the keyboard input, you can still move but your mouse is locked on the panel
                                #needs to be called after :makePopup()
    Main:create()
    
    
    Button = dbutton(2,1)
    Button:setPos(15,25)
    Button:setText("Change Color")
    Button:setIcon("icon16/arrow_refresh.png")
    Button:setSize(110,40)
    Button:create()

    Button2 = dbutton(3,1)
    Button2:setPos(15,70)
    Button2:setText("Spawn Prop")
    Button2:setIcon("icon16/package_add.png")
    Button2:setSize(110,40)
    Button2:create()

}
if(chatClk()) {
    if(lastSaid() == "menu") {
        Main:setVisible(!Main:isVisible(lastSpoke()))
        Main:modify(array(lastSpoke()))
    }
}

#this get's triggered when any player interacts with an vgui element (presses a button/clicking on a list/etc.)
if(vguiClk()) { 
    local ID = vguiClkPanelID() #this gets the ID of the interacted element
    switch(ID) { #switch-case statement to differenciate from different elements
        case 2,
            Main:setColor(randvec(0,255))
            Main:modify(array(vguiClkPlayer()))
        break
        case 3,
            local AimPos = vguiClkPlayer():aimPos()
            propSpawn("models/props_junk/cardboard_box001a.mdl",AimPos + vec(0,0,50),0)
        break
    }
}
```
</details>


<a name="vehicle_controlled_panel"><h3>Link to vehicle</h3></a>
A simple example using the linkToVehicle() function

```golo
@name VGUI Vehicle Link
@persist Frame:dframe EdName:dtextentry BtnPrint:dbutton
@strict

if(first()) {
    # HowTo: Spawn this e2 onto a vehicle entity and sit down

    Frame = dframe(1)
    Frame:setVisible(0) # hides initial panel
    
    # link the frame to the vehicle, so it will automatically show/hide when someone sits down
    Frame:linkToVehicle(entity():isWeldedTo()) 
    Frame:center()
    Frame:makePopup()
    # disable keyboard focus so you can still leave the seat
    Frame:enableKeyboardInput(0)
    Frame:showCloseButton(0)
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
    if(ID == BtnPrint:id()) {
        print(EdName:getText(Player))
    }
}
```

<a name="voting_panel"><h3>Simple voting panel</h3></a>
A simple example for a vote panel.

```golo
@name VGUI VOTING PANEL
@persist F:dframe Message:dlabel [ButtonLeft ButtonRight]:dbutton
@persist VotingResults:table [B TimeLeft TimeLeftBackground]:dpanel

@persist TimerLeft TimerTime VotedPlayers:array PlayersWhoVoted:array 
@persist [LeftbuttonText RightbuttonText]:string [LeftButtonColor RightButtonColor]:vector Interval

if(first()) {
    VotingText = "Do you enjoy this e2 core?\n\n Open Chat to vote!"
    TimerTime = 10 #sec
    TimerLeft = TimerTime 
    Interval = 1000 #UI refresh interval
    
#    VotedPlayers = array(owner()) #players who will see the panel
    VotedPlayers = players()
    vguiDefaultPlayers(VotedPlayers) # set the default table to all participating players
    VotingResults = table(
        "LeftButton" = table(),
        "RightButton" = table()
    )

    LeftbuttonText = "Sure!"
    RightbuttonText = "It's Awesome!"
    LeftButtonColor = vec(120,255,120)
    RightButtonColor = vec(120,120,255)
    PlayersWhoVoted = array()

    #create the main frame
    F = dframe(1)
    F:setTitle("VOTE!")
    F:setPos(50,300)
    F:showCloseButton(0)
    F:setColor(vec(50),255)
    F:setSize(300,240)
    F:makePopup()
    F:enableMouseInput(0)
    F:enableKeyboardInput(0)
    F:create()

    #create the black background for the 'time left' progress bar
    TimeLeftBackground = dpanel(-10,F)
    TimeLeftBackground:setSize(290,15)
    TimeLeftBackground:setPos(5,F:getSize(owner()):y()-20)
    TimeLeftBackground:setColor(vec(70))
    TimeLeftBackground:create()

    #create the progress bar
    TimeLeft = dpanel(-9,F)
    TimeLeft:setSize(290,15)
    TimeLeft:setPos(5,F:getSize(owner()):y()-20)
    TimeLeft:setColor(vec(220,80,80))
    TimeLeft:create()

    #create the background for the text
    B = dpanel(2,F)
    B:dock(_DOCK_TOP)
    B:setColor(vec(40))
    B:create()
    
    #create the text
    Message = dlabel(3,B)
    Message:setText(VotingText)
    Message:setFont("CloseCaption_Normal")
    Message:dock(_DOCK_FILL)
    Message:create()
    
    #Button left
    ButtonLeft = dbutton(4,F)
    ButtonLeft:setSize(100,80)
    ButtonLeft:setCornerRadius(5)
    ButtonLeft:setPos(20,120)
    ButtonLeft:setText(LeftbuttonText)
    ButtonLeft:setColor(LeftButtonColor)
    ButtonLeft:create()

    #Button right
    ButtonRight = dbutton(5,F)
    ButtonRight:setPos(180,120)
    ButtonRight:setText(RightbuttonText)
    ButtonRight:setSize(100,80)
    ButtonRight:setColor(RightButtonColor)
    ButtonRight:create()

    timer("1sec",1000)
}elseif(clk("1sec")) {
    timer("1sec",Interval)

    TimerLeft -= Interval/1000

    TimeLeft:setWidth(TimerLeft/TimerTime * 290)
    TimeLeft:modify()

    if(TimerLeft <= 0) {
        stoptimer("1sec")
        NotParticipated = VotedPlayers:count() - (VotingResults["LeftButton",table]:count() + VotingResults["RightButton",table]:count())
        printColor(vec(0,255,0),"RESULT:\n" + LeftbuttonText +": " +  VotingResults["LeftButton",table]:count(),vec(255,0,0), "\n" + RightbuttonText +": " + VotingResults["RightButton",table]:count(),vec(0,255,255), "\nDidn't vote: " + NotParticipated)

        selfDestructAll()
    }
    
    foreach(_: number,Ply:entity=VotedPlayers) {
        local CanVote = 1
        foreach(_: number, V:entity=PlayersWhoVoted) {
            if(V==Ply) {
                CanVote = 0
            }
        }

        if(CanVote) {
            F:enableMouseInput(Ply:isTyping())
            F:modify(array(Ply))
        }
    }
}

#if a player presses one button
event vguiClk(Player:entity, ID:number, Values:table) {
    #check which button got pressed and him to the respective table
    if(ID == ButtonLeft:id()) {
        VotingResults["RightButton",table]:pushEntity(Player)
        print(Player:name() + " voted: " + LeftbuttonText)
        PlayersWhoVoted:pushEntity(Player)
    }elseif(ID == ButtonRight:id()) {
        VotingResults["LeftButton",table]:pushEntity(Player)
        print(Player:name() + " voted: " + RightbuttonText)
        PlayersWhoVoted:pushEntity(Player)
    }
    #remove the buttons from the panel for that player
    ButtonLeft:closePlayer(Player)
    ButtonRight:closePlayer(Player)
    #move the panel
    F:setHeight(135)
    TimeLeft:setPos(5,115)
    TimeLeftBackground:setPos(5,115)
    F:enableMouseInput(0) #enables the player to use his mouse again
    F:setPos(50,300)
    F:modify(array(Player))
}
```

<a name="hud_time_panel"><h3>Simple HUD panel</h3></a>
A simple display that shows the current time.

```golo
@name VGUI_TIME
@persist F:dpanel Label:dlabel

if(first()) {
    vguiDefaultPlayers(players())
    F = dpanel(1)
    F:setColor(vec(50),0)
    F:setSize(300,0)
    F:dock(_DOCK_RIGHT)
    F:create()
    
    Label = dlabel(3,F)
    Label:setPos(20,20)
    Label:setFont("DermaLarge")
    Label:setText("")
    Label:setWidth(230)
    Label:setTextColor(0,0,0)
    Label:create()

    ModelView = dmodelpanel(4, F)
    ModelView:setPos(20,50)
    ModelView:setSize(270, 150)
    ModelView:setCamPos(vec(-120,0,50))
    ModelView:setAmbientLight(vec(255))
    ModelView:setRotateModel(1)
    foreach(_:number, Player:entity=players()) {
        ModelView:setModel(owner():model())
        ModelView:create(array(Player))
    }

    timer("1000", 1000)
}

if(clk("1000")) {
    Label:setText(format("Time: %02d:%02d:%02d",time("hour"),time("min"),time("sec")))
    Label:modify()
    timer("1000", 1000)
}
```

<a name="missle_launcher"><h3>Missle Launcher</h3></a>
A simple that shows another use case for vehicle linking that spawns missles on button press.

```golo
@name VGUI Vehicle Missle Launcher
@persist Frame:dframe BtnDelete:dbutton BtnFire:dbutton
@strict

if(first()) {
    # HowTo: Spawn this e2 onto a vehicle entity and sit down
    vguiDefaultPlayers(players())
    Frame = dframe(1)
    Frame:setColor(vec(), 0)
    Frame:setPos(1200,500)
    Frame:setTitle("")
    Frame:setVisible(0) # hides initial panel
    
    # link the frame to the vehicle, so it will automatically show/hide when someone sits down
    Frame:linkToVehicle(entity():isWeldedTo()) 
    Frame:makePopup()
    # disable keyboard focus so you can still leave the seat
    Frame:enableKeyboardInput(0)
    Frame:setDeleteOnClose(0)
    Frame:showCloseButton(0)
    Frame:create()
    

    BtnDelete = dbutton(3, Frame)
    BtnDelete:setPos(20,110)
    BtnDelete:setWidth(100)
    BtnDelete:setText("Delete Props")
    BtnDelete:create()
    
    BtnFire = dbutton(4, Frame)
    BtnFire:setPos(20,80)
    BtnFire:setText("Fire")
    BtnFire:create()
}

event vguiClk(Player:entity, ID:number, Values:table) {
    if(ID == BtnDelete:id()) {
        propDeleteAll()
    }elseif(ID == BtnFire:id()) {
        if(propCanCreate()) {
            Prop = propSpawn("models/props_phx/amraam.mdl", entity():isWeldedTo():toWorld(vec(0,200,60)), entity():isWeldedTo():angles() + ang(0,90,0), 0)
            Prop:propGravity(0)
            Prop:applyForce(entity():isWeldedTo():forward() * 10000000)
        }
    }    
}
```