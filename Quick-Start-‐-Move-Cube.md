### BROKEN IN VERSION 1.0.0 USE 1.0.1+ FROM RELEASES

Welcome to EzNet! Lets get you started using it quickly with a super simple project called Move Cube!

First make a new Godot 4.0+ project. Then choose a 3D scene and save it under whatever name you like.

Once you have made the project go to the AssetLib tab at the top.
![AssetLib](https://github.com/user-attachments/assets/0c9fab60-42e1-4d08-96e3-5c5a9a782b09)

Then if it asks press the Go Online button. After the AssetLib is online search for EzNet and click the one by Royas.
![Download](https://github.com/user-attachments/assets/5b21ebad-18f5-4b03-812e-a8268e4b90c1)

and then download it.
![ClickDownload](https://github.com/user-attachments/assets/f9957e06-41ec-4ecc-9c4c-e19b6770081e)


Once it has downloaded go to EzNet/scenes and drag the Base_Network_Manager.tscn into your scene.

![image](https://github.com/user-attachments/assets/ba2d1c40-075e-4486-ae78-28382268c39f)

Now press CTRL+A and make a Control node 

![image](https://github.com/user-attachments/assets/583340f2-4836-42a7-ac93-63f24e071442)

Underneath the control node make a Label node and name it IP Label. Then make a LineEdit and name it IP LineEdit. Repeat this for the port and arrange them however you want. Once you have your IP and Port LineEdits set the IP's text to 127.0.0.1 and the Port's text to 9999.

![IPLineEdit](https://github.com/user-attachments/assets/dab15dda-813a-49df-b44f-1d0204573dcd)

Now make 2 buttons underneath the control and name 1 Connect and the other Host, setting the buttons text to match their names.
![image](https://github.com/user-attachments/assets/5c8429db-5d01-4ef3-a2fb-333debd14449)

Make an new script on the Control node and name it connection_menu.gd

![image](https://github.com/user-attachments/assets/7419aace-ee66-441a-a2e3-0eca274b8ec3)

Now at the top of the connection menu script get the Network_Manager, IP LineEdit, Port LineEdit, Connect Button and the Host button @onready
![image](https://github.com/user-attachments/assets/d5658607-d070-4329-bdf8-3989b796593e)

still in the connection menu script delete the _process function. Then make a function called _connect() and another called _host()

![image](https://github.com/user-attachments/assets/ae49f928-a255-4a46-8223-a9d2f7b1cfbd)

In the _connect() function set the network_manager.networker.ip equal to the ip.text, set the network_manager.networker.port equal to int(port.text) and then call network_manager._connect_client() and finally call the hide() function to hide the connection menu

![image](https://github.com/user-attachments/assets/adf56af9-8f3d-4635-b3d7-c2e8c54555da)

In the _host() function set the network_manager.networker.port equal to int(port.text) and then call the network_manager._create_server() and finally hide the connection menu using the hide() function

![image](https://github.com/user-attachments/assets/34fb7cb5-6a57-4b3d-a55a-d716631be234)

And now for the last part of this script all you have to do is connect the buttons to the functions we made in _ready. 

![image](https://github.com/user-attachments/assets/7ed89c33-c150-4a8e-ab06-60c933c4f920)

Here's the whole script.
```GDScript
extends Control

@onready var network_manager : NetworkManager = get_node("/root/Node3D/Network_Manager")
@onready var ip : LineEdit = get_node("IP LineEdit")
@onready var port : LineEdit = get_node("Port LineEdit")
@onready var connect : Button = get_node("Connect")
@onready var host : Button = get_node("Host")

# Called when the node enters the scene tree for the first time.
func _ready() -> void:
	connect.pressed.connect(_connect)
	host.pressed.connect(_host)

func _connect():
	network_manager.networker.ip = ip.text
	network_manager.networker.port = int(port.text)
	network_manager._connect_client()
	hide()

func _host():
	network_manager.networker.port = int(port.text)
	network_manager._create_server()
	hide()
```

Now go back to the node 3D at the top of the scene and make a regular node and call it Move Cube

![image](https://github.com/user-attachments/assets/9407ff81-27ef-4e62-aea9-0469b77a8fe3)

Make a new script called move_cube.gd and attach it to the node we just made 

![image](https://github.com/user-attachments/assets/461bafd9-1abd-4e1b-8705-0925a3f86771)

Underneath the new Move Cube node we just made add a MeshInstance3D node and set the mesh to be a New BoxMesh

![Boxmesh](https://github.com/user-attachments/assets/40a5d313-f021-46a6-8499-3bfc9a737019)

Open up the move_cube.gd script we made and change it from extends Node to extends NetworkObject

![image](https://github.com/user-attachments/assets/32e3f918-faf6-4527-8218-06c501437708)

In the _ready function call super(). This is needed to initialize the network object.

![image](https://github.com/user-attachments/assets/b18bb917-5b10-4f20-a0b1-311d018feda9)

Under the line where we extended the NetworkObject now make a variable called sync_position of type Vector3 and set it equal to Vector3.ZERO
**variables that start with sync_ on NetworkObjects are automatically synced across the network**

![image](https://github.com/user-attachments/assets/b1b68fab-7035-41a1-9258-7485bf63dca9)

Now get the reference to the MeshInstance3D node that we have childed to our Move Cube node thought @onready

![image](https://github.com/user-attachments/assets/70491902-7325-4514-b718-7721a3c127e3)

In the _process function check if this client isn't the server by calling network_manager.is_server

![image](https://github.com/user-attachments/assets/18197fb4-b6af-41e9-a3aa-40b8093f0924)

If they aren't the server set the cubes position to be equal to the sync_position then return
**sync_ variables can only be changed on the server**

![image](https://github.com/user-attachments/assets/9d1acb65-28dd-4e71-9c6e-8ec8ffd946e5)

to finish the _process function make a variable called update_position and set it equal to the cube.postion. Then we will move the updated position based on what arrow keys the user is holding down.

![image](https://github.com/user-attachments/assets/3dd7056e-e387-4ca0-88dd-34fa4e5d9484)

Now our move_cube.gd script is done so here is all of the code.
```GDScript
extends NetworkObject

var sync_position : Vector3 = Vector3.ZERO

@onready var cube : MeshInstance3D = get_node("MeshInstance3D")

# Called when the node enters the scene tree for the first time.
func _ready() -> void:
	super()


# Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta: float) -> void:
	if !network_manager.is_server:
		cube.position = sync_position
		return
	
	var updated_position = cube.position
	
	if Input.is_action_pressed("ui_down"):
		updated_position.z += delta
	
	if Input.is_action_pressed("ui_up"):
		updated_position.z -= delta
	
	if Input.is_action_pressed("ui_left"):
		updated_position.x -= delta
	
	if Input.is_action_pressed("ui_right"):
		updated_position.x += delta
	
	sync_position = updated_position
	cube.position = updated_position
```

Go back to Godot and click on the Move Cube. Then set the Network Manager Name property to be Node3D/Network_Manager

![image](https://github.com/user-attachments/assets/b9be3e46-00ce-4f55-a337-b19ee53ed848)

Make a Camera3D and set its position to (0.0, 5.0, 5.0) and rotation to (-45.0, 0.0, 0.0)

![image](https://github.com/user-attachments/assets/f282efde-8867-44e7-b0d3-37a743595fba)

Make a DirectionalLight3D and set its rotation to (-90.0, 0.0, 0.0)

![image](https://github.com/user-attachments/assets/f28d3988-2457-4c65-a164-399d941f2610)

Finally go to Debug at the top and click Customize Run Instances...

![image](https://github.com/user-attachments/assets/74f85cb9-442c-4823-b301-ecc70bc7441f)

Check Enable Multiple Instances and set the number below it to be 2 or greater

![run_instances](https://github.com/user-attachments/assets/68198505-bdc1-45d6-9cdb-442fc8c40f8d)

Now run the project and select one of the game instances as the host and then connect the other one. Use the arrow keys to move the server arround and the movements will be automatically synced to the clients!

![move_cube_gif](https://github.com/user-attachments/assets/3271853a-15c2-48ca-9c7f-9b01ce94cbfc)

