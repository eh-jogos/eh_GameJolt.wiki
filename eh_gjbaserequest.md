**Inherits:** _[HTTPRequest](https://docs.godotengine.org/en/stable/classes/class_httprequest.html) > [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
**Inherited by:** _[eh_GJUsersAuthRequest](eh_gjusersauthrequest), [eh_GJUsersFetchRequest](eh_gjusersfetchrequest)_  

# eh_GJBaseRequest  

## Description  
 This Class is not to be used directly, rather it is the base class for all of GameJolt's 
 Endpoint Requests. This will contain the base to build urls and manage responses

## Properties Description  

- ### _int_ test_int  
<table><tbody>  
<tr> <th>_Default_</th> <th>`1`</th> </tr>  
</tbody></table> Test variable to test doc hugo export
  
---------
- ### _String_ game_id  
<table><tbody>  
<tr> <th>_Default_</th> <th>`joaozinho`</th> </tr>  
<tr> <th>_Getter_</th> <th>get_game_id</th> </tr>  
</tbody></table> The game_id in Gamejolt. Should be set in the "GameJolt" Tab that appears in Project Settings
 after enabling the plugin.
  
---------
- ### _String_ private_key  
<table><tbody>  
<tr> <th>_Setter_</th> <th>set_private_key</th> </tr>  
</tbody></table> The game's private_key in Gamejolt. Should be set in the "GameJolt" Tab that appears in Project 
 Settings after enabling the plugin.
  
---------
- ### _String_ username  
 The player's username. Will be aquired automatically if the game was downloaded through GameJolt's
 client. Otherwise, will be set by a login screen, but player only needs to login once.
  
---------
- ### _String_ user_token  
 The player's game_token. Will be aquired automatically if the game was downloaded through 
 GameJolt's client. Otherwise, will be set by a login screen, but player only needs to login once.
  
---------
