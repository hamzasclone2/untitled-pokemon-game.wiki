Welcome to the untitled-pokemon-game wiki!

## Loading/Saving

JSON files are used to load and save whatever info we want in the game.  

Things that are unchanging will be stored in JSON files in res://json_files  (weapons, items, etc.)

Things that can potentially change (and thus need to be saved) are stored at user://  (Player Attributes, inventory, equipment, etc.)

This is because once Godot is running, it will not WRITE to the res:// folder.

On Windows, user:// is C://Users/_username_/AppData/Roaming/Godot/app_userdata/_projectname_  

A JSON file is basically just a dictionary which you can access similar to an array. 

### Examples

Below is a simplified example of what a JSON file could look like. In this case, there are only two items in the file.   
```
{
   "001": {
      "Name": "Basic Sword",
      "Category": "Weapon",
      "Attack": 25,
      "EquipmentSlot": "MainHand"
   },
   "002": {
      "Name": "Bow",
      "Category": "Weapon",
      "Attack": 10,
      "EquipmentSlot": "OffHand"
   },
}
```
The entire dictionary has two keys, "001" and "002". Each key is itself a dictionary of keys that are some value. 
When the game starts, the entire file is stored in GameData, an AutoLoad script, in a variable called item_data. This variable can then be accessed anywhere in the project to check the properties of any item. The JSON is stored in code like this:
```
func _ready():
	var item_data_file = File.new()
	item_data_file.open("res://json_files/ItemData - Sheet1.json", File.READ)
	var item_data_json = JSON.parse(item_data_file.get_as_text())
	item_data_file.close()
	item_data = item_data_json.result
```
So what does this file allow us to do? Let's look at PlayerAttributes now.  
In PlayerAttributes we have an equipment_data dictionary that tells you what is currently equipped in each slot. By default, it looks like this:  
```
  var equipment_data = {
	"Accessory": null,
	"Chest": null,
	"Feet": null,
	"Hand": null,
	"Head": null,
	"Legs": null,
	"MainHand": null,
	"OffHand": null
  }
```
If we wanted to directly add an item to one of the slots we could do something like this:  
`equipment_data["MainHand"] = 001`  
Now instead of the value being null, it'll be 001. But it's just a number. To get the characteristics of what this number relates to we can do something like this:
```
if equipment_data["MainHand"] != null:
   attack = GameData.item_data[str(equipment_data["MainHand"])]["Attack"]
```
1. Check if there is an item in MainHand (not null)  
2. Get the item in MainHand and convert to a string ("001")  
3. Check item_data for "001" and get its "Attack" value (25)
4. Set it to attack variable (attack = 25)  
Great! A bit complicated for sure but now we can create as many items as we want and can give them whatever values we want. So now that there's an item in our MainHand, how would we save this so we'll still have it if we close and open the game?  
```
save_data = {
  "Equipment": {
	"Accessory": null,
	"Chest": null,
	"Feet": null,
	"Hand": null,
	"Head": null,
	"Legs": null,
	"MainHand": 001,
	"OffHand": null
  },
  "Inventory": {
	"Inv01": {
	  "Item": null,
	  "Stack": null
	},
  #this goes all the way to Inv25
}
```
We have a dictionary that holds all of the equipment_data and also the inventory data. These are both just dictionaries. They are combined into one dictionary called save_data. This is how to save now:
```
func saveFile(filePath):
	save_data["Equipment"] = equipment_data
	save_data["Inventory"] = inv_data
	var file
	file = File.new()
	file.open(filePath, File.WRITE)
	file.store_line(to_json(save_data))
	file.close()
```