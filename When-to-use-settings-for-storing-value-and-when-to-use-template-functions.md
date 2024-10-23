There are several ways of storing information to be used in templates.
This is a very basic way of describing this, it will be more clear when the admin panel is working. 

## Settings table
All settings in the setting table will in the future be edited the same place in admin, all template-function settings will have their own place (one for each). Making template-functions work more like modules and settings like general settings shown in the same place.

The way you should this of the setting table is like this: Can the store work without setting XXXX or can it not.

**Example: **

**Can the site work without a storeName:** No not really.

**Can the site work without storeUrl:** No

**Can the site work without a storeAdminEmail:** No


**Can the site work without a link to your 3rd part review site:** YES

**Can the site work without the API key for your newsletter integration:** YES


If the answer is **No**, then its a setting for the table, and if the answer is **Yes**, then it's a template-function OR if you want the setting to have its own place in /admin then it's a template-function.

## Can you have both template functions and settings
Yes, it is possible to add settings to a template function. Currently, the plan is not to do this but instead, all settings from template-functions will be in a separate table. 

Generally, you should not be adding settings manually but use template functions to do this and let the system handle it. 
This will be demonstrated how in the future ("maintenance mode" will be a template function to demonstrate this)