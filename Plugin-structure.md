# Plugin structure
The following list explains how the plugin code is structured and divided:
## amd
Contains the Javascript code for the frontend
## assets
Contains the main css style for the plugin
## backup
Contains the backup API of Moodle
## classes
Contains class definitions, supports Moodle class auto-loading
* cache: contains classes that define caches in the plugin
* event: contains classes that log events in the log
* form: contains forming classes that use Moodle form API
* local: contains classes that work in a local Moodle environment, including auto setup and forming of data
* output: contains classes that output data with output API
* privacy: contains classes that handle user data
## db
Defines parts of the plugin required by Moodle
* access.php: contains plugin capabilities, uses access API
* caches.php: contains area defining for the caches for the Moodle API
* install.php: contains code run at plugin installation process
* install.xml: contains the database schema of the plugin
* uninstall.php: contains the code run at plugin uninstallation
* upgrade.php: contains the code run when the plugin is upgraded, for example when changes are made to the plugin
* upgradelib.php used to group and clear the upgrading code in the upgrade.php
## lang
Contains the strings used in the plugin, currently supports english
## teachers
Contains several php scripts for tasks used by teachers
## templates
Contains mustache-templates, that are a part of the Moodle output API
## tests
Contains PHPunit tests, that are using Moodle test API
* calls.php: contains scripts for function to call API
* courses.php: contains script to get and set the information of the courses using calls functions
* index.php: script to show all the course information from the requested course in the Moodle page
* lib.php: contains all the functions Moodle requires of all the Moodle plugins
* local_settings.php: contains plugins local settings defined with constants
* locallib.php: sets requirements for the moodle page, for example requirement for custom Javascript and CSS
* mod_form.php: contains the form used to create and edit activities
* submission.php: contains the code for submission cases of the tasks
* settings.php: contains the settings to configure the plugin for the administration
* version.php: contains the required information of plugin version number
* view.php: contains the view configuration of the plugin

