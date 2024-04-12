# Prerequisites
GLPISAML has some prerequisites in order to function optimal. GLPISAML is written exclusively for GLPI10, PHP8 and later versions of both. Using earlier versions 'might' actually work, but we will not be able to help you with any issues. Simply put, if it breaks you are on your own. Anywayz, running older versions is a bad idea, so please dont and consider upgrading as soon as possible. 

GLPISAML uses the openssl library to validate provided certificates. Openssl IS NOT a php module, but should be included in the PHP binairy at compile time. You can check its availability using `phpinfo();` in a PHP script or `# php -i | grep openssl`. Search for something simular to: 'libSSH Version => libssh/0.10.5/openssl/zlib`

# GLPI Marketplace
Installation should be as easy as clicking the GLPISAML plugin in the GLPI marketplace. 

# Manual installation
If you cant use the marketplace manual install is also possible. For manual installation, simply download the latest published version from this repository and place its contents inside the `GLPI_ROOT/marketplace/glpisaml` directory. If the files are placed and accessible by the webserver, the plugin should show up in the GLPI plugin page.

![image](https://github.com/DonutsNL/glpisaml/assets/97617761/c17f57dd-3066-44eb-8bdc-789681b6a354)


 