# Welcome to the AdavancedInventorySystem wiki!

# 1、How to run the sample project

## UE5.2-5.5:

## 1.1 Download the following github project：
    https://github.com/vimhe/InventorySystem
## 1.2 Buy plugins
   After downloading the plugin, put AdvancedInventorySystem in the project plugins directory

## UE4.27-5.1
## 1.1 Buy plugins, add to project on fab library

## 1.2 need add Axis Mappings 

![image](https://github.com/user-attachments/assets/96404c6b-3763-4a58-b704-827d6022559e)

## 1.3 Open InventoryProject.uproject, wait rebuild, Activate plugins
Open Edit -> Plugins, find AdvancedInventorySystem 
 
![image](https://github.com/user-attachments/assets/d80c90fc-0649-4bcc-8d06-2ab01a79671b)

## 1.4 Run in editor

![image](https://github.com/user-attachments/assets/e4f2c096-4add-40dd-898f-adf10c2d3c46)
## UE5.2-5.5:
The one on the left is a treasure chest, which can hold multiple items, and the four on the right are single items.

The item on the right will be automatically picked up when it approaches.

Open the backpack button. When the player approaches the treasure chest, the UI on the right will show the items in the treasure chest. You can interact with the treasure chest by clicking and dragging with the mouse.

![image](https://github.com/user-attachments/assets/eb42f8e0-b873-4c20-b5da-605514059c46)

Display item image when dragging

![image](https://github.com/user-attachments/assets/3d17e463-d20c-43f8-86e7-dfdb5e43d9ea)

Hovering over an item will display its information.

![image](https://github.com/user-attachments/assets/3b7f12d9-e73f-4a24-be75-0b4cf64273a9)

# 2、How to add a new item

## 2.1 find file DT_ItemConfig, add a new item info

![image](https://github.com/user-attachments/assets/ce377437-3025-426c-b178-1e69781d00ac)
![image](https://github.com/user-attachments/assets/84276aa3-5564-4e8a-99db-2dbc337874c5)

![image](https://github.com/user-attachments/assets/7b235034-f67c-44cb-a435-0a7b0be22ff0)

* ResID: unique identifier
* Item Type: has different types, they have different uses
* Item Name: display name
* ItemQuality:Rarity Information
* Item Desc: detailed description
* ResIcon : display Icon
* OccupyGridCount: number of backpack slots occupied
* MaxStack: Maximum number of stacks in a backpack
* GAClassName： Associate your system's skill data
* BuffID: Associate your system's buff data
* ItemClass: a Actor that inherits from AZItemActor

## 2.2 Create an Actor that inherits from AZItemActor

![image](https://github.com/user-attachments/assets/35d03ead-0fd7-4b57-94f9-78e8c094cf72)

config resID and item count, and configure it to the Itemclass attribute in the DT_ItemConfig table.

![image](https://github.com/user-attachments/assets/60e0cce7-386f-4f9d-a010-01c36b1b3ecd)

## 2.3 Drag it into the scene and you can interact directly

![image](https://github.com/user-attachments/assets/4401f05d-cad1-46dc-be84-428532fa7847)

# 3、 How to use the AdvancedInventorySystem in your own projects.

find your playercharacter, and add UZItemComponent and UZSceneInteractComponent,as follows：

![image](https://github.com/user-attachments/assets/61727b92-9e0e-48b9-bb38-1c081e377eda)
![image](https://github.com/user-attachments/assets/20c18baf-9a7c-474d-8bbb-2f75c0a3ea7a)

After compiling, you will see these two components.
On ItemComponent, you can modify the maximum capacity of the backpack and the initial items.

![image](https://github.com/user-attachments/assets/94fcace8-70d7-4649-bd71-a5c95e43fcc9)

On SceneInteractComponent, you can modify the pickup range of items.

![image](https://github.com/user-attachments/assets/cf58d4ae-8d6f-4e82-aa93-f770986cc9f8)

# 4、How to add backpack items
Backpack items can hold multiple items
## 4.1 Create an Actor that inherits from AItemPackActor

![image](https://github.com/user-attachments/assets/bca0cb17-c3f9-4cbd-b2c4-7f697c5d0165)

## 4.2 Configure multiple item information including itemID and itemCount

![image](https://github.com/user-attachments/assets/568fd8e1-aa98-4a07-b5cb-ec75821c0260)

## 4.3 Interaction
Drag the created Actor into the scene, operate the character to get close to the Actor, open the backpack button, and you can see the created items on the treasure chest panel on the right.

![image](https://github.com/user-attachments/assets/d5b23a7a-263f-4a49-b162-3a6666833238)

Press and hold the icon to drag.
Drag from the left to the right to drag the player's backpack items into the treasure chest.
Drag from the right to the left to drag the items in the treasure chest into the player's backpack.

# 5、Call Method  

## 5.1 C++:  
ItemComponent.cpp : 
AddItem : Add data to inventory
ReduceItem: Reduce data from inventory
GetAllItems: Get all inventory data

![image](https://github.com/user-attachments/assets/1e3590c8-c174-4d6d-a56d-cf7b4e04ae77)

`ACharacter* ActCharacter = GetCharacter();
if (!IsValid(ActCharacter))
{
    return;
}
	
UZItemComponent* ItemComponent = ActCharacter->GetComponentByClass<UZItemComponent>();
if (ItemComponent == nullptr)
{
    return;
}
bool bResult = ItemComponent->AddItem(ItemData, CanPickNum);`

UZSceneInteractComponent.cpp

How to exchange items with treasure chests

![image](https://github.com/user-attachments/assets/81002130-63f5-45dd-89cd-723c4da72f14)

## 5.2 Blueprint:

AddItem/ReduceItem/GetAllItems

![微信截图_20241104082312](https://github.com/user-attachments/assets/bfd1af97-c730-4661-88b9-bac72b214bd9)

How to exchange items with treasure chests

![微信截图_20241104091543](https://github.com/user-attachments/assets/2b8bb884-0dc4-41b3-8e7f-5576d6cb7c19)

videos:
[youtube](https://youtu.be/FqF-ypL_vSE)













