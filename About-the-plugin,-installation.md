# About
This plugin imports task data from Plussa to Moodle environment, so that the tasks can be completed in Moodle course page. Plugin then sends the answers to the grading system, and returns the grades back to Moodle. The plugin works as a updated version for the original Astra plugin, which is no longer viable with the current version of Moodle.

The plugin is made for course admins mainly from Tampere University, for its usage of both Moodle and Plussa. This plugin helps the students by removing some of the need of using both systems. 
## Installation
At the moment plugin can be only installed manually to the Moodle platform, but the requirement of the finished product will be implementation to the Moodle plugin library. The plugin requires Moodle version 3.8.
## Structure
Plugin works as two different plugins, other being the actual plugin handling movement of information. The other part acts as an interface to use the plugin, and is implemented as a standard Moodle block plugin. In the latter, the settings are inserted (Plussa course url etc.), after which the auto setup fetches course data and different tasks to Moodle.

