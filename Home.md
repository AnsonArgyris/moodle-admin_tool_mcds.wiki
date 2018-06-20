# Project Documents (PDF)

[Flow Chart](https://github.com/AnsonArgyris/moodle-admin_tool_mcds/files/2115561/MCDS.-.v2.pdf)

[Mockup](https://github.com/AnsonArgyris/moodle-admin_tool_mcds/files/2115827/MOCKUP.pdf)

# Sample config:
**************

https://github.com/moodle/moodle/blob/master/mod/forum/settings.php
https://github.com/moodle/moodle/blob/master/theme/boost/settings.php
https://github.com/moodle/moodle/blob/master/lib/adminlib.php

# Anne/Anna lang => tool_mcds.php
*********************************

defined('MOODLE_INTERNAL') || die();

..
$string['publishcontent'] = 'Publish all content';
$string['publishcontent_desc'] = 'Check to enable sharing your courses';

# Anne/Anna test page (settings.php):
********************

if ($hassiteconfig) {
    $settings = new admin_settingpage('tool_mcds', get_string('pluginname', 'tool_mcds'));
    
// Enable sharing all content  
      
	$settings->add(new admin_setting_configcheckbox('tool_mcds/publishcontent', get_string('publishcontent', 'tool_mcds'),
                    get_string('publishcontent_desc', 'tool_mcds'), 1));

// Enter URL to subscribe to webservice

    $settings->add(new admin_setting_configtext('tool_mcds/subscribeurl', new lang_string('subscribeurl', 'tool_mcds'),
        new lang_string('subscribeurl', 'tool_mcds'), '', PARAM_URL, 60));

    $settings->add(new mcds_config_link('tool_mcds/autconf', new lang_string('autoconfigure', 'tool_mcds'),
        new moodle_url('/admin/tool/mcds/autoconfigws.php')));
    


    $ADMIN->add('tools', $settings);
}

