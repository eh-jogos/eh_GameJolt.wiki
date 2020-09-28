**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Data Struct that describes the response from `/users/auth/` endpoint
 Further details at [gamejolt\'s api documentation](https://gamejolt.com/game-api/doc/users/auth/)
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) | [success](eh_gjusersauthdata#success) | `False` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [message](eh_gjusersauthdata#message) | `""` |  
  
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
