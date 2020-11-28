There is two way of storing information to be used in templates.
This is a very basic way of describing this, it will be more clear when the admin panel is working. 


## Settings table
All settings in the setting table will in the future be edited the same place in admin, all template-function settings will that their own place (one for each).

They way you should this of the setting table is like this: Can the store work without setting XXXX or can it not.

Example: 
Can the site work without a storeName: No not really.
Can the site work without storeUrl: No
Can the site work without a storeAdminEmail: No
Can the site work without a link to your 3rd part review site: YES
Can the site work without the API key for your newsletter integration: YES

If the answer is No, then its a setting for the table and if the answer is Yes, then its a template-function.