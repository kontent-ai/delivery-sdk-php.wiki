This article describes how to set up your tooling if you want a free and lightweight option for developing PHP projects on Windows.

# Install PHP
1. Download PHP from http://windows.php.net/download/. I'm using the `VC14 x64 Non Thread Safe` version
2. Extract it to `c:\php`
3. Copy contents of `php.ini-production` to `php.ini`
4. Edit `php.ini` and uncomment `extension_dir = “ext”`
5. Uncomment some basic extensions
```
extension=php_bz2.dll
extension=php_curl.dll
extension=php_fileinfo.dll
extension=php_gd2.dll
extension=php_intl.dll
extension=php_mbstring.dll
extension=php_exif.dll
extension=php_openssl.dll
```
# Install XDebug
1. Go to `c:\php`
2. `SHIFT`+`Right click` in the folder -> `Open PowerShell window here`
3. Run `php -i` (alternatively, in case you receive `'php' not recognized`, run `c:\php\php.exe`, input `phpinfo();` and press Enter)
4. Copy the output
5. Paste it here https://xdebug.org/wizard.php and follow the instructions which basically say:
6. Click download
7. Extract it to `C:\php\ext`
8. Open `c:\php\php.ini` and append the XDebug section to the end of the file (if it's already there, adjust it accordingly):
```
[XDebug]
zend_extension = php_xdebug-2.5.4-7.1-vc14-nts-x86_64.dll
xdebug.default_enable = 1
xdebug.scream = 1
xdebug.coverage_enable = 1
xdebug.profiler_enable = 0
xdebug.profiler_enable_trigger = 1
xdebug.profiler_output_dir = "C:\php\profiles"
xdebug.remote_enable = 1
xdebug.remote_autostart  = 1
xdebug.remote_host=127.0.0.1
xdebug.remote_port = 9000
```
9. Add `c:\php` to your PATH environment variable
10. Add key: `XDEBUG_CONFIG` with value: `idekey=VSCODE` to your System Variables

# Install Visual Studio Code
1. Download and install VS Code https://code.visualstudio.com/
2. Learn `CTRL`+`SHIFT`+`P` to run any command (aka Command Palette)
3. Use the Command Palette shortcut and search for "Inst Ext"
4. Install Composer into your OS from https://getcomposer.org/doc/00-intro.md#installation-windows
* You might experience error during installation, validate the `php_xdebug-XYZ.dll` file name from error is the same as in the `C:\php\ext` dir. Change name or config appropriately.
5. Install the following extensions:
* [Composer](https://marketplace.visualstudio.com/items?itemName=ikappas.composer)
  * You can also download it separately: https://getcomposer.org/download/
  * You must set composer.executablePath user setting as:
`"composer.executablePath": "C:\\ProgramData\\ComposerSetup\\bin\\composer.bat"`
  * You will be unable to use this plugin unless you configure this setting before first use.
  * Validate correct settings via `Composer: Validate`
* [PHPUnit](https://marketplace.visualstudio.com/items?itemName=emallin.phpunit)
  * Can be installed also via Composer by running `composer global require phpunit/phpunit`
* [PHP IntelliSense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)
* [PHP Debug](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug)
* [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml)
6. Use the Command Palette to "Open User Settings"
7. Configure PHP-related settings
```
{
    "php.executablePath": "C:\\php\\php.exe",
    "php.validate.executablePath": "C:\\php\\php.exe",
    "php.validate.enable": true,
    "php.validate.run": "onType",
    "phpunit.execPath": "C:\\Users\\<yourusername>\\AppData\\Roaming\\Composer\\vendor\\bin\\phpunit.bat",
    "phpunit.args": [ ]
}
```

# Done
You're ready to start coding in PHP!

[**Part 2: Continue reading about debugging, unit testing, autoloading, bootstrapping...**](https://github.com/Kentico/kontent-delivery-sdk-php/wiki/Doing-PHP-stuff-on-Windows-with-VS-Code)

# More resources

More detailed resources that helped me assemble this tutorial:
- [Woah! I switched to Windows and it’s awesome for PHP development](https://www.newmediacampaigns.com/blog/woah-i-switched-to-windows-and-its-awesome-for-php-development)
- [Configuring Visual Studio Code for PHP development](https://blogs.msdn.microsoft.com/nicktrog/2016/02/11/configuring-visual-studio-code-for-php-development/)
- [PHP Programming with VS Code](https://code.visualstudio.com/docs/languages/php)
- [VS Code PHP Unit Extension Documentation](https://github.com/elonmallin/vscode-phpunit)
- [VS Code PHP Debug Extension Documentation](https://github.com/felixfbecker/vscode-php-debug)

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/kontent-delivery-sdk-php/wiki/Developing-PHP-in-Visual-Studio-Code-for-Dummies?pixel)