#cloud-server-engine

##Overview
Cloud Server Engine is a file server implemented as Java servlet. It works over HTTP and in response to POST and GET requests performs operations on server's file system and returns directory listings, file data, etc. in JSON format. This makes building clients in JavaScript a convenient and natural process. 

##Supported commands
Cloud Server Engine supports the following commands (in alphabetical order):  
**add_user** - adds a new user  
**change_pass** - changes the password of a user  
**copy_file** - copies a file  
**delete_user** - deletes a user  
**download** - initiates a file download  
**edit_user** - edits a user's profile  
**file_info** - returns information about a particular file  
**list_contents** - returns the contents of a directory  
**list_dirs** - returns the sub-directories in a directory  
**list_files** - returns the files in a directory  
**list_settings** - returns all server settings  
**list_users** - returns a list of all users  
**login** - user log in  
**logout** - user log out  
**make_dir** - creates a directory  
**move_file** - moves a file  
**ping** - tests if there is connection and keeps the session alive  
**recycle_dir** - moves a directory to the bin  
**recycle_file** - moves a file to the bin  
**server_info** - returns detailed information regarding the server  
**settings_get** - returns the value of a server setting  
**settings_set** - changes the value of a server setting  
**upload** - initiates a file upload  
**user_info** - returns detailed information regarding user's profile  