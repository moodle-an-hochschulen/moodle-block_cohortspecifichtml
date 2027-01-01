moodle-block_cohortspecifichtml
===============================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-block_cohortspecifichtml%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Fblock_cohortspecifichtml&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/block_cohortspecifichtml)
[![CAMP](https://camp-registry.org/badge/block_cohortspecifichtml.svg)](https://camp-registry.org/plugin/block_cohortspecifichtml.html)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-block_cohortspecifichtml?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-block_cohortspecifichtml)](https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/graphs/contributors)

This Text block provides the possibility to selectively display the block to members of specific cohorts.


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

In Moodle core, there is the Text block which allows you to add Text content to courses. The content of these block instances is shown to all users that are allowed to access the page it is placed on. However, in some scenarios, you need to restrict the visibility of the Text block to members of specific cohorts. This plugin adds this functionality to the Text block. This means that the instances of this block behave generally like any other Text block instance, only with the feature that the visibility of the block is restricted to defined cohorts.


Installation
------------

Install the plugin like any other plugin to folder
/blocks/cohortspecifichtml

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it does not do anything to Moodle yet.

To configure the plugin and its behaviour, please visit:
Site administration -> Plugins -> Blocks -> Text (on cohort)

This plugin has the following additional settings for block instances:

### Cohorts

With this setting you can select the cohorts for which the block should be displayed. A prerequisite is of course that cohorts exist in your Moodle instance and that you are allowed to select them.

Just like the cohort selectors in Moodle core, the cohort selection only offers the cohorts which you are allowed to view in the context of the block:
* Cohorts from the system context and from the course category of the block (including its parent categories) are offered. Cohorts from other course categories are not offered at all.
* Hidden cohorts are only offered if you have the moodle/cohort:view capability in the system context (for system cohorts) or in the course category where the cohort was created (for category cohorts), or if you have the block/cohortspecifichtml:selecthiddencohorts capability (see below) in the block context.

If a block instance has already been configured with cohorts which you are not allowed to select (for example by an admin), these cohorts are still offered in the cohort selection as long as they are configured. If you keep them selected, they remain configured when you save the block configuration. If you unselect them and save the block configuration, they are removed and are not offered to you anymore afterwards.

Example: If a user matches at least one of the selected cohorts the block will be displayed to him.

### Invert the selection (hide it for the selected cohorts)

With this setting you can invert your selection. This means that the block will not be shown to members of the selected cohort but to everyone else.

Examples:
* If a user matches at least one of the selected cohorts the block will not be displayed to him, even if he is also member of a cohort that is not selected.
* If you have selected none of the cohorts and invert that, the block will be visible for all users.


Capabilities
-------------

This plugin also introduces these additional capabilities:

### block/cohortspecifichtml:addinstance

With this capability, users can add Text (on cohorts) blocks to pages like courses or the site homepage. By default, this capability is allocated to the editing teacher and the manager roles.

### block/cohortspecifichtml:myaddinstance

With this capability, users can add Text (on cohorts) blocks to their own Dashboard. As the cohort restriction does not make much sense on a personal Dashboard, this capability is not allocated to any standard roles by default.

### block/cohortspecifichtml:selecthiddencohorts

With this capability, users are additionally offered the hidden cohorts in the cohort selection of a block instance. This applies to hidden cohorts from the system context and from the course category of the block (including its parent categories). Visible cohorts from these contexts are offered anyway, even without this capability. Please note that this capability discloses the names of these hidden cohorts to the capability owners. By default, this capability is only allocated to the manager role.
As an admin, you might want to add this capability to the teacher role to let teachers restrict blocks to hidden cohorts. Cohorts from other course categories are not offered, even with this capability.

### block/cohortspecifichtml:viewalways

With this capability, text (on cohorts) blocks are always visible to the capability owners independently from any membership in defined cohorts. By default, this capability is not allocated to any standard roles.
As an admin, you might want to add this capability to the teacher role to let teachers see all the Text (on cohort) block contents independently from the editing state of the course.


Scheduled Tasks
---------------

This plugin does not add any additional scheduled tasks.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

This plugin does not provide any additional CLI tools.


Expert settings for config.php
------------------------------

There aren't any expert settings without GUI setting which could be defined in config.php only.


How this plugin works
---------------------

This plugin is based on the Text block from Moodle core and adds the cohort selection to it. Every time a block instance is about to be displayed on a page, the plugin decides if the block is shown to the current user:

* If at least one cohort is selected, the block is shown to the users who are a member of at least one of the selected cohorts. If the selection is inverted, the block is shown to the users who are not a member of any of the selected cohorts.
* If no cohort is selected, the block is not shown to anybody. If the selection is inverted, the block is shown to all users.
* If there isn't any cohort on the whole site, the block is not shown to anybody, regardless of its settings.
* Users who have the block/cohortspecifichtml:viewalways capability always see the block. The same applies to users who are allowed to edit the block as long as they have turned editing mode on. These users additionally get a hint at the top of the block content which tells them how the block is restricted.

If the block is not shown to a user, it does not appear on the page at all for this user.


Backup & Restore
----------------

This plugin has the following support for backup & restore:

### Block content and block settings

The block content, including its embedded files, and the block settings are included in course backups.

### Cohort selection

The cohort selection of a block and its inversion are included in course backups as well. However, as cohorts are not part of a course backup, it depends on the backup & restore case how they are handled:
* Restoring a course backup file onto the same site, importing course content from one course into another course on the same site, or copying / duplicating the course on the same site. In this case, the cohort selection of the block is kept as it is. This also applies to cohorts which you are not allowed to select and to cohorts which have been deleted in the meantime.
* Creating a course backup file and restoring it onto another site. In this case, the selected cohorts do not exist on the target site and their IDs might even point to unrelated cohorts. Thus, the cohort selection is removed from the restored block. If the selection was inverted, the inversion is removed as well, as the block would otherwise be visible for all users. This means that the restored block is not shown to anybody (except the users who are allowed to edit it or who have the block/cohortspecifichtml:viewalways capability) until you configure its cohort selection again. A warning about this is added to the restore log. This way, a restore never silently shows a block to users who were not meant to see it.

### Security considerations

Moodle detects the origin of a course backup based on information within the backup file. Thus, a user who is allowed to restore courses could craft a backup file which configures a block with cohorts which this user is not allowed to select in the block configuration form. This is accepted, as this only lets the user address their own block content to the members of these cohorts and does not disclose anything about the cohorts or their members.


Theme support
-------------

This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/block_cohortspecifichtml

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-block_cohortspecifichtml/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built, maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Kathrin Osswald

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
