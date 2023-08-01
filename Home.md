## Changelog

### Version 0.1.0:
* Initial Release

### Version 0.2.0:
* Added server support (server does not need mod!)
* Added new config options to toggle what is restricted by the food timer
* Made some technical changes to make the code more robust

### Version 0.2.1:
* Updated mod to 1.16.2+

### Version 0.3.0:
* Now the timer restricts use of all non-food items (configurable)

### Version 0.4.0:
* Fixed a bug where the timer didn't actually restrict the use of all non-food items (items that were used on blocks, such as hoes, weren't restricted)
    * Shields are exempt from this restriction, because there's no reason for them not to be
* Now the timer restricts entity interactions, such as shearing sheep (configurable)
* Now the timer is activated when drinking potions as well
* Significant technical design changes