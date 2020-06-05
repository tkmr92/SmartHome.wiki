# People
_This collection will be where user credentials and other user specific information is stored._  
`name: Case sensitive username. To be displayed on various screens to indicate to the user whom they are logged in as.  
username: Lowercase name. This will be used to validate the user when they log in, and guarantee usage of unique usernames.`  
`password: Salted and hashed password using passlib with bcrypt.`  

# Shopping
_This collection will be where the various shopping lists users created are stored._  
`name: User selected name for the shopping list. Case sensitive.`  
`list_id: Lowercase name. Allows for easier selecting later.`  
`owner: username of user that created the shopping list. Grants ability to delete or edit the list.`  
`list_type: A short description of what kind of shopping list this is, such as 'Grocery'`  
`store_name: What store this list is for.`  
`invitees: Users that have been invited to view the shopping list.`  
`public: Boolean, determines if anyone other than owner and invitees can see the list.`  
`list_items: List/Array. A list of items`  


# Tasks
_This collection will be where the various task lists users have created are stored._  
`name: User selected name for the shopping list. Case sensitive.`  
`id: Lowercase name. Allows for easier selecting later.`  
`owner: username of user that created the shopping list. Grants ability to delete or edit the list.`  
`invitees: Users that have been invited to view the shopping list.`  
`public: Boolean, determines if anyone other than owner and invitees can see the list.`  
`tasks: List/Array. A list of tasks`  
