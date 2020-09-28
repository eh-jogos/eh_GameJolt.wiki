**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Data Struct that describes the response from `/users/` endpoint
 Further details at [gamejolt\'s api documentation](https://gamejolt.com/game-api/doc/users/fetch)
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [success](eh_gjusersfetchdata#success) | `False` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [message](eh_gjusersfetchdata#message) | `""` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [id](eh_gjusersfetchdata#id) | `0` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [type](eh_gjusersfetchdata#type) | `Null` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [username](eh_gjusersfetchdata#username) | `""` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [avatar_url](eh_gjusersfetchdata#avatar_url) | `""` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [signed_up](eh_gjusersfetchdata#signed_up) | `""` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [signed_up_timestamp](eh_gjusersfetchdata#signed_up_timestamp) | `0` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [last_logged_in](eh_gjusersfetchdata#last_logged_in) | `""` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [last_logged_in_timestamp](eh_gjusersfetchdata#last_logged_in_timestamp) | `0` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [status](eh_gjusersfetchdata#status) | `Null` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [developer_name](eh_gjusersfetchdata#developer_name) | `""` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [developer_website](eh_gjusersfetchdata#developer_website) | `""` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [developer_description](eh_gjusersfetchdata#developer_description) | `""` |  
  
## Enumerations  
  
  
enum **Status**: 
  
- **Active = 0**  
- **Banned = 1**  
---------
  
enum **Type**: 
  
- **User = 0**  
- **Developer = 1**  
- **Moderator = 2**  
- **Administrator = 3**  
---------
  
## Properties Descriptions  
  
### success 
- _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **success**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`False`</th> </tr>  
</tbody></table> Status of the request.
  
---------
### message 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **message**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> Will contain error message if request fails.
  
---------
### id 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **id**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`0`</th> </tr>  
</tbody></table> The ID of the user. 
  
---------
### type 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **type**  
  
 The type of user. Can be any type defined in the enum Types
  
---------
### username 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **username**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> The type of user.
  
---------
### avatar_url 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **avatar_url**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> The URL of the user's avatar. 
  
---------
### signed_up 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **signed_up**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> How long ago the user signed up. 
  
---------
### signed_up_timestamp 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **signed_up_timestamp**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`0`</th> </tr>  
</tbody></table> The timestamp (in seconds) of when the user signed up. 
  
---------
### last_logged_in 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **last_logged_in**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> How long ago the user was last logged in. Will be \"Online Now\" if the user is currently online. 
  
---------
### last_logged_in_timestamp 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **last_logged_in_timestamp**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`0`</th> </tr>  
</tbody></table> The timestamp (in seconds) of when the user was last logged in. 
  
---------
### status 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **status**  
  
 `Status.Active` if the user is still a member of the site. `Status.Banned` if they've been banned. 
  
---------
### developer_name 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **developer_name**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> The user's display name. 
 (This is available to all users and the `developer_` is there for backwards compatibility)
  
---------
### developer_website 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **developer_website**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> The user's website (or empty string if not specified) 
 (This is available to all users and the `developer_` is there for backwards compatibility)
  
---------
### developer_description 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **developer_description**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
</tbody></table> The user's profile markdown description. 
 (This is available to all users and the `developer_` is there for backwards compatibility)
  
---------
