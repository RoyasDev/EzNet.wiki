In this tutorial we will learn how to make a Steam Networker to allow EzNet and Steam to work together!

The repo for this networker can be found [here](https://github.com/weRthem/EzNet_Steam_Networker)

**This godot project needs to be opened with the GodotSteam MultiplayerPeer version of Godot you can download that [here](https://godotsteam.com/getting_started/what_are_you_making/#multiplayer-using-godots-multiplayerpeer-nodes)**

Now on to the tutorial! The first thing you will need to do is to go to the [GodotSteam website](https://godotsteam.com/)

![image](https://github.com/user-attachments/assets/f71064de-4f54-47e9-9cb7-856c66ca86ec)

Click download and choose the MultiplayerPeer option

![Screenshot 2025-06-18 110753](https://github.com/user-attachments/assets/b18ef9f4-fde3-4cd2-9630-9a6345d55522)

Then choose the latest version of GodotSteam to download 

![Screenshot 2025-06-18 111003](https://github.com/user-attachments/assets/e14f68f4-06bd-4857-af6e-f70b2fc93a8a)

Now open the version of Godot you just downloaded and create a new project

![image](https://github.com/user-attachments/assets/551d8387-c845-49f9-81ef-d520a5bfe58c)

In the new project click on the AssetLib tab at the top

![image](https://github.com/user-attachments/assets/0ddf2a2a-8e48-4afc-8c8c-6f2fd327f8a0)

Now search for EzNet

![image](https://github.com/user-attachments/assets/012f8edf-db5a-4a1a-a86d-b7f391615ade)

Once EzNet is installed IF it didn't place it in the addons folder move it to the addons folder 

![image](https://github.com/user-attachments/assets/f01a0c04-1db2-4eb2-bd3a-684d7ef33357)

Go to res://addons/EzNet/example/scenes/levels/ and open example_level.tscn

![image](https://github.com/user-attachments/assets/a12cad38-ee57-47d4-9df5-eb3eee7636de)

Delete the ConnectionMenu Node 

![image](https://github.com/user-attachments/assets/3284ae17-d902-4784-9e26-742111c41004)

Create a new node under the Node3D and call it Steam. This node will be used to initialize steam when the game starts up

![image](https://github.com/user-attachments/assets/40c21584-f31b-4da9-a74c-0361a88b7169)

Attach a new script to the Steam Node 

![image](https://github.com/user-attachments/assets/40d0eb2f-1ef0-4656-9549-166a55893b3e)

In this scripts _ready function set the SteamAppID and the SteamGameID. I am setting them to 480, but if you have your own steam app id you should set it to that.

``` GDScript
func _ready() -> void:
	OS.set_environment("SteamAppID", str(480))
	OS.set_environment("SteamGameID", str(480))
```

Now at the end of your ready function init steam by calling Steam.steamInitEx()

```GDScript
func _ready() -> void:
	OS.set_environment("SteamAppID", str(480))
	OS.set_environment("SteamGameID", str(480))
	Steam.steamInitEx()
```

To finish this script in the _process function call Steam.run_callbacks() so that the steam call back system updates.

```GDScript
func _process(delta: float) -> void:
	Steam.run_callbacks()
```

The steam.gd script is now completed and now if steam is running our game should initialize with steam!

```GDScript
extends Node

func _ready() -> void:
	OS.set_environment("SteamAppID", str(480))
	OS.set_environment("SteamGameID", str(480))
	Steam.steamInitEx()


# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
	Steam.run_callbacks()

```

Go back to your scene and under the Menus node Make a control node and call it SteamConnectionMenu

![image](https://github.com/user-attachments/assets/3d160329-cb99-4096-9d24-aa958446e4a5)

Add two buttons underneath our newly created control node and call one Host and the other Refresh

![image](https://github.com/user-attachments/assets/1e9a923e-742e-4314-89cb-48967952f968)

Set the position of the Host button to x:0.0 y:616.0 and its size to x:1152.0 y:32.0 and the Refresh buttons position to x:256.0 y:384.0 and its size to x:640.0 y:32.0

![image](https://github.com/user-attachments/assets/ec2e2bbe-f126-4356-87d2-e763c1c37cad)

Now add a Scroll Container Node under the SteamConnectionMenu and call it LobbyContainer
 
![image](https://github.com/user-attachments/assets/20327394-1127-49b5-99ce-78258f93d028)

Then child a VBoxContainer to the LobbyContainer and call it LobbiesList

![image](https://github.com/user-attachments/assets/9ae01700-81fc-4cda-a70d-0aade82b650f)

Set the position of the **LobbyContainer** to x:256.0 y:192.0 and its size to x:640.0 y:192.0

![image](https://github.com/user-attachments/assets/0f8fc40c-bffc-4373-9158-1031a95b3679)

open the res://addons/EzNet/scripts/network/ folder and create a new script called steam_networker.gd

![image](https://github.com/user-attachments/assets/cc4baadf-7f72-420d-a961-48135307e8c9)

open the steam_networker.gd script and make it extend the Networker class

```GDScript
extends Networker
```

Now we will export a variable of type int for the max_players that we will allow into our games and define 3 other variables for the lobby information. The lobby information variables will be for the lobby name of type String, the lobby type which will be used to determine if the lobby is public or private and that will be of type SteamMultiplayerPeer.LobbyType and the last one will be the lobby id which will be of type int

```GDScript
@export var max_players : int = 4

var lobby_name : String
var lobby_type : SteamMultiplayerPeer.LobbyType = SteamMultiplayerPeer.LobbyType.LOBBY_TYPE_PUBLIC
var lobby_id : int
```

We will then also define a variable called peer that will be of type SteamMultiplayerPeer and we will also make a signal called on_lobby_created

```GDScript
var peer : SteamMultiplayerPeer

signal on_lobby_created
```

Since we are extending the Networker class we need to have a host() -> MultiplayerPeer and a connect_client() -> MultiplayerPeer functions defined. Lets start wtih the host() function. In the host() function we will start by creating a new SteamMultiplayerPeer and assigning it to our peer variable. Then we will connect to the peer's lobby_created signal with the function _on_lobby_created. Don't worry we will create that function later.

```GDScript
func host() -> MultiplayerPeer:
	peer = SteamMultiplayerPeer.new()
	peer.lobby_created.connect(_on_lobby_created)
```

Now that we have our peer we will create a variable called err of type Error and set that equal to peer.create_lobby and that function will take in our lobby_type and max_players variables

```GDScript
var err : Error = peer.create_lobby(lobby_type, max_players)
```

Now we will need to check if we created our lobby successfully. We do that by checking if our err variable doesn't equal OK. If it doesn't we will print an error and return null

```GDScript
	if err != OK:
		printerr("Could not initialize network host")
		return null
```

Finally for our host function we will return our peer

```GDScript
return peer
```

Now lets create that _on_lobby_created function we connected to the peers lobby_created signal. This gets called by our peer when we create a lobby. It has two arguments connect which is an int and an id which is also an int

```GDScript
func _on_lobby_created(connect : int, id : int):
```

Then we will check to see if the lobby was created successfully by checking if connect is equal to team.Result.RESULT_OK. If it was created successfully we will then set our lobby_id to be the id. Then we will use that lobby_id to set the name of the lobby and set the lobby to be joinable. Finally we will emit the on_lobby_created signal we made.

```GDScript
func _on_lobby_created(connect : int, id : int):
	if connect == Steam.Result.RESULT_OK:
		lobby_id = id
		Steam.setLobbyData(lobby_id, "name", lobby_name)
		Steam.setLobbyJoinable(lobby_id, true)
		on_lobby_created.emit()
```

Now lets make the connect_client function it will be mostly like the host one, but with a couple of tweaks. The first tweak is that on the peer we will call connect_lobby passing in the lobby_id and the second one is we won't connect to any signals.

```GDScript
func connect_client() -> MultiplayerPeer:
	peer = SteamMultiplayerPeer.new()
	var err : Error = peer.connect_lobby(lobby_id)
	
	if err != OK:
		printerr("Could not connect to lobby")
		return null
	
	return peer
```

When this script is all done it should look like this

```GDScript
extends Networker

@export var max_players : int = 4

var lobby_name : String
var lobby_type : SteamMultiplayerPeer.LobbyType = SteamMultiplayerPeer.LobbyType.LOBBY_TYPE_PUBLIC
var lobby_id : int

var peer : SteamMultiplayerPeer

signal on_lobby_created

func host() -> MultiplayerPeer:
	peer = SteamMultiplayerPeer.new()
	peer.lobby_created.connect(_on_lobby_created)
	var err : Error = peer.create_lobby(lobby_type, max_players)
	
	if err != OK:
		printerr("Could not initialize network host")
		return null
	
	return peer
	

func connect_client() -> MultiplayerPeer:
	peer = SteamMultiplayerPeer.new()
	var err : Error = peer.connect_lobby(lobby_id)
	
	if err != OK:
		printerr("Could not connect to lobby")
		return null
	
	return peer

func _on_lobby_created(connect : int, id : int):
	if connect == Steam.Result.RESULT_OK:
		lobby_id = id
		Steam.setLobbyData(lobby_id, "name", lobby_name)
		Steam.setLobbyJoinable(lobby_id, true)
		on_lobby_created.emit()
```

![image](https://github.com/user-attachments/assets/34b95fc1-f4a9-451d-b238-0afcb51dc8a9)

Now click on the ExampleNetworkManager Node and then click the create resource in memory and edit it button in the inspector

![image](https://github.com/user-attachments/assets/a332be07-7ac2-4e3a-9371-318633e7543c)

Make a default Resource and drag the steam_networker.gd script into the script part of the resource

![image](https://github.com/user-attachments/assets/83d5ab19-d535-48ab-96b1-8c53da82050a)

Now hit the save button on the Resource 

![image](https://github.com/user-attachments/assets/44772163-1d85-4daa-862f-dc1681f7ba6c)

And save the Resource as steam_networker.tres in the res://addons/EzNet/resources folder

![image](https://github.com/user-attachments/assets/68a94607-5541-419b-b2e2-31d90c1a2039)

Click on the ExampleNetworkManager again and drag in the steam_networker.tres into the Networker slot 

![image](https://github.com/user-attachments/assets/44d3951c-623f-4dc8-a16f-4ae28ef4e452)

Now all we have to do is wire up the connection menu and we are all set! To do that click on the SteamConnectionMenu and add a new script that we will call steam_connection_menu.gd

![image](https://github.com/user-attachments/assets/097506c1-8737-40b2-92dd-5e9173617976)

Open the script and at the top we will get the network_manage onready

```GDScript
extends Control

@onready var network_manager : NetworkManager = get_node("/root/Node3D/ExampleNetworkManager")
```

Now lets make some functions that we will connect to some signals later! Lets start at joining a lobby, so lets make a function called _join_lobby that takes int a lobby id of type int. It then uses that lobby id to set the id of the lobby we will try to connect to on the networker and then we will call the network_manager to connect the client

```GDScript
func _join_lobby(lobby : int):
	network_manager.networker.lobby_id = lobby
	network_manager._connect_client()
```

How will we call this magical _join_lobby function you might ask? Well we will create another function called _on_lobby_match_list that takes in an array of lobbies.

```GDScript
func _on_lobby_match_list(lobbies : Array):
```

We will then loop through those lobbies and get their names and the number of members that they have and store those in variables

```GDScript
for lobby in lobbies:
	var lobby_name = Steam.getLobbyData(lobby, "name")
	var memb_count = Steam.getNumLobbyMembers(lobby)
```

Once we have gotten the lobby's information we will create a button and set the text of that button to the information we collected from that lobby

```GDScript
var btn : Button = Button.new()
btn.set_text("%s | Player Count: %s" % [lobby_name, memb_count])
```

Then we will create a callable out of our _join_lobby function and bind the lobby's number to it and then connect that callable to our new buttons pressed signal

```GDSript
btn.pressed.connect(Callable(_join_lobby).bind(lobby))
```

and we will add that button to be a child of our LobbyContainer/LobbiesList

```GDSript
$LobbyContainer/LobbiesList.add_child(btn)
```

That handles our joining lobbies logic. Now we have to handle our hosting logic. To do that we will create a function called _host and set the lobby_name on our networker to be the screen name of the current steam client and then we will call the network_manager._create_server function to start hosting! Its as easy as that!

```GDScript
func _host():
	network_manager.networker.lobby_name = Steam.getPersonaName()
	network_manager._create_server()
```

Now we will want our connection menu to disappear and our color select menu to appear when we connect to a server either through hosting or joining. So to do that we will create a function called _on_connected_to_server and get our ColorSelectMenu node and show it then we will hide our SteamConnectionMenu node

```GDScript
func _on_connected_to_server():
	get_node("/root/Node3D/Menus/ColorSelectMenu").show()
	hide()
```

Finally all we gotta do is connect our functions to the corresponding signals in _ready

```GDScript
func _ready() -> void:
	network_manager.on_server_started.connect(_on_connected_to_server)
	$Host.pressed.connect(_host)
	$Refresh.pressed.connect(_open_lobby_list)
```

The final script should look like this

```GDScript
extends Control

@onready var network_manager : NetworkManager = get_node("/root/Node3D/ExampleNetworkManager")

func _ready() -> void:
	network_manager.on_server_started.connect(_on_connected_to_server)
	$Host.pressed.connect(_host)
	$Refresh.pressed.connect(_open_lobby_list)

func _host():
	network_manager.networker.lobby_name = Steam.getPersonaName()
	network_manager._create_server()

func _on_connected_to_server():
	get_node("/root/Node3D/Menus/ColorSelectMenu").show()
	hide()

func _open_lobby_list():
	Steam.addRequestLobbyListDistanceFilter(Steam.LOBBY_DISTANCE_FILTER_WORLDWIDE)
	Steam.lobby_match_list.connect(_on_lobby_match_list)
	Steam.requestLobbyList()
	

func _on_lobby_match_list(lobbies : Array):
	
	for lobby in lobbies:
		var lobby_name = Steam.getLobbyData(lobby, "name")
		var memb_count = Steam.getNumLobbyMembers(lobby)
		
		var btn : Button = Button.new()
		btn.set_text("%s | Player Count: %s" % [lobby_name, memb_count])
		
		btn.pressed.connect(Callable(_join_lobby).bind(lobby))
		
		$LobbyContainer/LobbiesList.add_child(btn)

func _join_lobby(lobby : int):
	network_manager.networker.lobby_id = lobby
	network_manager._connect_client()
```

![Steam_Menu](https://github.com/user-attachments/assets/623b001f-ee44-4643-bb60-9e317710b2ef)


**Note: You will have to use 2 different computers and 2 different steam accounts to test this. You can't test on the same computer unless you have virtual machines setup.**