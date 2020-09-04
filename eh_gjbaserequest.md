Inherits: HTTPRequest > Node > Object  
Inherited by: eh_GJUsersAuthRequest, eh_GJUsersFetchRequest  

# eh_GJBaseRequest  

## Description  
 This Class is not to be used directly, rather it is the base class for all of GameJolt's 
 Endpoint Requests. This will contain the base to build urls and manage responses
 @category: HTTPRequests
 @tags: abstract

## Properties Description  

- String **game_id**  
<table><tbody>  
<tr> <th>_Default_</th> <th>`joaozinho`</th> </tr>  
_Getter_  | get_game_id  
</tbody></table> The game_id in Gamejolt. Should be set in the "GameJolt" Tab that appears in Project Settings
 after enabling the plugin.
  
```gdscript  
var game_id: String = "joaozinho"  
```  
---------
- String **private_key**  
<table><tbody>  
_Setter_  | set_private_key  
</tbody></table> The game's private_key in Gamejolt. Should be set in the "GameJolt" Tab that appears in Project 
 Settings after enabling the plugin.
  
```gdscript  
var private_key: String  
```  
---------
- String **username**  
<table><tbody>  
</tbody></table> The player's username. Will be aquired automatically if the game was downloaded through GameJolt's
 client. Otherwise, will be set by a login screen, but player only needs to login once.
  
```gdscript  
var username: String  
```  
---------
- String **user_token**  
<table><tbody>  
</tbody></table> The player's game_token. Will be aquired automatically if the game was downloaded through 
 GameJolt's client. Otherwise, will be set by a login screen, but player only needs to login once.
  
```gdscript  
var user_token: String  
```  
---------
