# User Guide

## Overview
GameDB is a Unity Plugin that provides an easy to use and powerful game and meta data editor. With this asset your scripts no longer have to use hard-coded references and instead can refer to your database for lists of values, files, prefabs, and other data types. GameDB is designed to produce JSON and associated classes to load and access this data easily within a game. It supports many data types, relationships between tables and hot-reloading to make working with game data easy and intuitive.

Some examples of usages would be for data relating to things like Loot tables, NPC balancing data, Prefab lookups for procedural assets, game configuration, and many many more.

![Screenshot of GameDB Unity Editor](https://github.com/reefbarman/gamedb-unity-plugin/blob/master/Images/GameDB.png)

## Getting Started
The GameDB Editor window is opened via navigating to _Window > GameDB_ menu and clicking on Open Editor menu item.
 
To get started creating and editing a gameDB click on the Create GameDB button. This will ask you to select a location to save your gameDB. When you click OK this will create two files a .json and .schema.json file in the directory chosen (recommended location is within a Resources folder as using Resources.Load is one of the easier ways to access the data).
 
The gameDB will then be loaded and ready to edit.
 
The first thing to do with your new gameDB is set a Scope Name for the gameDB. This name will be appended to the namespace of the exported C# classes your gameDB creates. For example A scope name of “MyData” would produce the namespace GameDBMyData. This scope name is also used as an identifier for various other things explained in more detail later.

Next you can create tables by entering a Table Name, select a key type and clicking on Create Table. This will create a table below that is collapsed by default. Click on the table name and it will expand to show your table. By default this will be a table with no keys or fields.
 
To create a field click on the _Edit Table_ button, then enter a Field Name under the Modify Schema section. Select a data Type, check the tick-box for whether you would like it to be an array of data and then click Create Field.
 
This will then add a field to your table that can be removed with the [x] button (only visible after clicking _Edit Table_) if required.
 
To add some data enter a Key in the field at the top of the table then click Create Key. This will create a entry in the table below where you can now enter data for each of your fields.
 
Once you are happy with the data you have entered you can save the gameDB by clicking on _Save GameDB_, this will serialise out the data and the schema to the location selected earlier.
 
Next to use the data in your game you need to export the C# classes that will allow you to access the data. To do this click _Generate Classes_ and select where to export the classes. This will generate C# classes that will provide easy and strongly typed access to your data.


