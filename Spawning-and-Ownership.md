In this tutorial we will learn how to spawn things across the network with EzNet and how to manage the ownership of objects as well. 

To get started what we need to do is to create a new project in Godot 4.0+

![image](https://github.com/user-attachments/assets/17128224-277b-4819-8497-89378831f46c)

Once the project is created we will make a 2D scene 

![image](https://github.com/user-attachments/assets/cf746202-6c39-4f7f-8301-003df72507fd)

Now save the scene and name it whatever you like. I will name mine ball pit

![image](https://github.com/user-attachments/assets/549d83cd-dbda-4f96-8548-3c4121f420bf)

Then we will go to the AssetLib tab in the top center of the screen

![image](https://github.com/user-attachments/assets/ee18ba63-9edb-4408-b9e3-82c22b3b0623)

In the AssetLib search for and install EzNet by Royas **If its below version 1.0.2 you will have to make the connection menu yourself. To learn how check out our [Move Cube](https://github.com/RoyasDev/EzNet/wiki/Quick-Start-%E2%80%90-Move-Cube) example** 

![image](https://github.com/user-attachments/assets/0e51937e-ae49-417b-bd0d-70b9c78593a9)

Go back to our scene and create an empty node and call it Ball_Pit_Network_Manager

![image](https://github.com/user-attachments/assets/130501c9-0757-4dfa-a23d-d15456c5d5ca)

Now create and attach a script to the Ball_Pit_Network_Manager called ball_pit_network_manager.gd script

![image](https://github.com/user-attachments/assets/c108059e-5e24-4951-9952-f80a9dae84ab)

In our ball_pit_network_manager script we will extend the NetworkManager class. Save the script and go back to the scene

![image](https://github.com/user-attachments/assets/40191e8e-948e-489f-9aef-78d8a46a28d3)

Click on the Ball_Pit_Network_Manager node we created and you will now notice it has two properties in the Inspector tab. Networker and Ticks per Second. The Networker determines what multiplayer peer EzNet will use. It could use ENet, GodotSteam, WebSockets or whichever other multiplayer peer we would like. The Ticks per Second is kind of like the frame rate of the network. It will determine how frequently things on the network are updated like sync vars and batched spawns.

![image](https://github.com/user-attachments/assets/72c17650-125f-4b24-bdfd-60f2b8519f3b)

Because the Networker determines what multiplayer peer we are going to use, we have to assign something to it. Luckily there is a pre-made ENet networker already made for us. Just go to the folder EzNet > resources >  enet_networker.tres and drag the enet_networker.tres into the Networker property in the inspector 

![image](https://github.com/user-attachments/assets/08b669b1-de88-4193-99c3-4b8c7dbd9ebf)

Set the Networker's max clients to 2

![image](https://github.com/user-attachments/assets/839d27aa-c5b8-46c5-aaa8-54cd8b237630)

Now lets make the connection menu. Make a Control Node just in our scene and Call it UI 

![image](https://github.com/user-attachments/assets/7060785e-6827-4d9f-9658-c862276a1483)

Then go to the folder EzNet > scenes > connection_menu.tscn and drag it underneath our UI node 

![image](https://github.com/user-attachments/assets/4f2bf481-cd01-4749-812d-57823a915e06)

Then we will create another control underneath the UI Control Node and we will call this SpawnButtons

![image](https://github.com/user-attachments/assets/33d273da-03c9-4692-b68f-6dc422cc2145)

Under the SpawnButtons Node we will make 2 Nodes ServerSpawner and ClientSpawner

![image](https://github.com/user-attachments/assets/c2884b69-d3cf-4522-85f5-deb410f81559)

Now we will put a button underneath the ServerSpawner and set it's text to "Spawn Server Ball"

![image](https://github.com/user-attachments/assets/bdea5246-2e2e-4d27-bb7d-7f5bc18a9d11)

Do that again underneath the ClientSpawner, but set its text to "Spawn Client Ball", set its Anchors Preset to Top Right and set its x position to 1010.0

![image](https://github.com/user-attachments/assets/62d0793c-d326-49c1-b3ea-0add6bc4c36a)

Create a script on either the ServerSpawner or the ClientSpawner called spawner_network.gd

![image](https://github.com/user-attachments/assets/9c3f3ca7-43e0-4a1c-b442-4c36bbd3e430)

Add the script to both the ServerSpawner and the ClientSpawner 

![image](https://github.com/user-attachments/assets/28aa0d48-801f-4ca1-98f8-b087fbe64f1a)

In the script we will extend NetworkObject

![image](https://github.com/user-attachments/assets/d744c051-b36d-498d-bb59-e1481d4c4bad)

Save the script and go back to the scene. You will notice that the ServerSpawner and the ClientSpawner have two new properties as well. Network Manager Name and Set Server to Owner on Disconnect. The Network Manager Name is how the NetworkObject finds the NetworkManager we created. The Set Server to Owner on Disconnect when it is checked returns this NetworkObject to the ownership of the server when the player that owns it disconnects. Usually it would just destroy the object. This is handy for some games, but not for what we are doing today. So we will just leave it unchecked.

![image](https://github.com/user-attachments/assets/29eb6fc9-7003-4b9a-b4be-dabc77181b4f)

Then we will make scenes out of our Ball_Pit_Network_Manager, ServerSpawner and ClientSpawner

![image](https://github.com/user-attachments/assets/92900ddf-861b-40c1-9e63-a85c88c97ecb)

Now go to the Project tab at the top and click Project Settings...

![image](https://github.com/user-attachments/assets/d72c03e3-e67c-40e9-b0d2-295d38a74bc7)

In the window that pops up go to the Globals tab at the top. Then open the Autoload tab just beneath it. Click the folder icon between the Path: and Node Name: and then select the ball_pit_network_manager.tscn scene that we just created.

![image](https://github.com/user-attachments/assets/99090e7c-22a7-4504-b176-bdfa50220a5f)

**Copy the name in the Node Name: field after you select the ball_pit_network_manager scene**

Once you have selected the ball_pit_network_manager.tscn click the +Add button 

![image](https://github.com/user-attachments/assets/795a47ff-928f-426b-9759-46d3f19ed8fa)

Close out of the project settings window and delete the Ball_Pit_Network_Manager, ServerSpawn and Client Spawn Nodes. 

![image](https://github.com/user-attachments/assets/b0e25b74-2540-41b0-bb88-10f9c5f36a6f)

Paste the name you just copied into the Network Manager Name field of the server_spawner.tscn and the client_spawner.tscn scenes. Then save those scenes

![image](https://github.com/user-attachments/assets/2111f70a-48ba-431a-946e-04f3aa94ef42)

Click on the ConnectionMenu and set the path to /root/BallPitNetworkManager or whatever the name was you copied

![image](https://github.com/user-attachments/assets/acfd1013-9014-4f0a-88ed-083a1361dfa9)

Time to make the balls we are going to spawn. Get yourself an image of a ball. I will be using this [football/soccer ball](https://pixabay.com/vectors/football-ball-sport-soccer-round-157930/) from pixabay by [OpenClipart-Vectors](https://pixabay.com/users/openclipart-vectors-30363/)

Once you have your ball image go back to Godot and make a RigidBody2D Node and name it Ball. Give it Sprite2D and CollisionShape2D Nodes underneath it

![image](https://github.com/user-attachments/assets/2fb9ba40-e2fe-4c5f-9234-0af328d67d3a)

Give the CollisionShape2D a New CircleShape2D 

![image](https://github.com/user-attachments/assets/e487d14d-3cf1-4089-9df9-7f05e0314c7e)

Set the texture on the Sprite2D to be the ball you selected and scale it to be the same size as the CircleCollider2D

![image](https://github.com/user-attachments/assets/60d2a696-ec77-44d4-88dd-d7c29b665a97)

Now turn our ball into a scene and delete it from the level

![image](https://github.com/user-attachments/assets/e633c9e8-7576-4394-b094-bb22e04231ff)

Last thing we have to do before we get into the actual coding part is to make the ball pit itself. To do that we will make three StaticBody2Ds, with a Sprite2D and a CollisionShape2D underneath them

![image](https://github.com/user-attachments/assets/4282e9c0-2a43-4fdb-b0a2-fb9de3df8ab7)

Set all of the Sprite2D's Texture to a CanvasTexture

![image](https://github.com/user-attachments/assets/94bf3126-d378-4e2c-9585-bf670eec009c)

Then set all of the CollisionShape2D's Shapes to be a new RectangleShape2D

![image](https://github.com/user-attachments/assets/dc0c846f-85ad-452c-950e-68d74e973584)

Rename the first StaticBody2D to Left, the second to Right and the last one to Bottom

![image](https://github.com/user-attachments/assets/00834425-f906-4173-ac40-e45f961541cd)

The Sprite2D under the Left StaticBody2D set its position to x: 8.0 y: 324.0 and its scale to x: 16.0 y: 648.0

![image](https://github.com/user-attachments/assets/755cc635-b484-48c1-b8d0-7394ab9b3b00)

Set the Left's CollisionShape2D's Size to x: 15.0 y: 648.0 and its position to x: 8.0 y: 324.0

![image](https://github.com/user-attachments/assets/53cffea8-5c8c-4022-8dd9-f651a3804c14)

Set the Rights Sprite2D's Position to x: 1144.0 y: 324.0 and Scale to x: 16.0 y: 648.0

![image](https://github.com/user-attachments/assets/61125ce3-a225-48d0-9eec-aa9d102a7cd6)

Set the Rights CollisionShape2D's Size to x: 15.0 y: 648.0 and its Position to x: 1144.0 y: 324.0

![image](https://github.com/user-attachments/assets/03c8f8b6-5f9e-49f4-a25a-d589cceac73a)

Set the Bottom's Sprite2D's Position to x: 576.0 y: 640.0 and its Scale to x: 1120.0 y: 16.0

![image](https://github.com/user-attachments/assets/5b84179e-d10a-4dd2-9ef2-f6609aaa48c7)

And finally set the Bottom's CollisionShape2D's Position to x: 576.0 y: 640.0 and its Size to x: 1120.0 y: 16.0

![image](https://github.com/user-attachments/assets/7ff6b0e0-0808-4aa5-b285-c66d9edd2e3d)

And finally drag the UI to be below all of the static bodies. I used a CanvasTexture, because I was lazy and didn't want to make a proper white square texture myself. But this causes the issue of the textures rendering over the UI

![image](https://github.com/user-attachments/assets/b2d2867e-1b72-492f-a792-02ccea7f7c54)

Now that we are done all of our prep work we can finally move on to coding our ball_pit_network_manager.gd and our spawner_network.gd to tie this all together!!




![Server Spawner](https://github.com/user-attachments/assets/63575142-7687-46db-8663-4f9895d38a8e)


![Client Spawner](https://github.com/user-attachments/assets/4af228ae-5186-403f-bacb-b76b11f68abb)
