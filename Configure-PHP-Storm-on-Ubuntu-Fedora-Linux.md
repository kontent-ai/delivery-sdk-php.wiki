This guide describe how to configure and run SDK in [JetBranis WebStorm](https://www.jetbrains.com/webstorm/) on Linux. It has been written for [Fedora Linux 26](https://getfedora.org) and tested on [Ubuntu 17.04](https://www.ubuntu.com).

## Prerequisites</summary>
* PHP
* [JetBrains WebStorm](https://www.jetbrains.com/webstorm/)
* [Composer](https://getcomposer.org)

## How to Install and Check Prerequisities
### PHP
PHP is included in workstation installation. To check this type in a terminal:
```
php --version
```

Expected output:
```
PHP 7.1.9 (cli) (built: Sep  6 2017 11:45:26) ( NTS )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
```
### Composer
Composer is PHP package management system. You can install it via terminal from official repositories:
````
# Fedora
sudo dnf install composer
# Ubuntu
apt-get install composer
````
After installation you can check correct state in a terminal:
```
composer --version
```
Expected output:
```
Composer version 1.5.2 2017-09-11 16:59:25
```
Now we have installed all prerequisites and can move forward to configure PHPStorm.

## PHPStorm configuration
After cloning a repository we need to restore packages with Composer. Run this command in a PHPStorm Terminal:
````
composer update
````
After successful update is the easiest way to restart the IDE and finish configuration

### Initialize Composer
IDE will inform you about needed initialization:

![Composer Initialization Info](https://github.com/Kentico/delivery-sdk-php/blob/master/wiki/img/01ComposerInitializationInfo.png)

Simply click to Initialize and let the IDE use suggested values:

![Path to Composer](https://github.com/Kentico/delivery-sdk-php/blob/master/wiki/img/02PathToComposer.png)

### Configure Tests run configuration
The final step is create test configuration. In a Project tree right click on the tests folder and choose "Run 'tests'" from the menu. An edit dialog will be displayed:

![Edit Configuration Dialog](https://github.com/Kentico/delivery-sdk-php/blob/master/wiki/img/03EditConfigurationDialog.png)

Choose the fix and setup "PHP language level" and "CLI Interpreter" in this way:

![Interpreter Settings](https://github.com/Kentico/delivery-sdk-php/blob/master/wiki/img/04PHPStormInterpreterSettings.png)

Until now you can run PHPUnit tests.

#### Configure Debugger
Install XDebug in a terminal:
````
# Fedora
sudo dnf install php-xdebug
# Ubuntu
sudo apt-get install php-xdebug