moodle-block_cohortspecifichtml
===============================

Changes
-------

### Unreleased

* 2027-01-01 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-16 - Bugfix: Remove the cohort selection and its inversion from a block when a course is restored from a backup of another site, as the cohort IDs of the other site might point to unrelated cohorts. The block is not shown to anybody until it is configured again and a warning is added to the restore log. Restores, imports and duplications on the same site are not affected.
* 2026-11-16 - Bugfix: Pass the context to format_string() as options array instead of as context object in the block configuration form to avoid a developer debugging message, relates to MDL-90621.

### v5.3-r2

* 2026-10-29 - Improvement: Escape the cohort names in the restriction info which is shown above the block content and do not format the restriction info in the format of the block text anymore.
* 2026-10-29 - Feature: Add the block/cohortspecifichtml:selecthiddencohorts capability to offer hidden cohorts in the block configuration form (allocated to the manager role by default).
* 2026-10-29 - Confidentiality: Only offer the cohorts which the configuring user is allowed to view in the block configuration form instead of all cohorts of the site. Already configured cohorts which the user is not allowed to view are still offered as long as they are configured.
* 2026-10-29 - Confidentiality: Do not offer cohorts from other course categories than the block's course category in the block configuration form anymore.
* 2026-10-29 - Improvement: Do not grant the block/cohortspecifichtml:myaddinstance capability to the authenticated user role by default anymore and remove it from the role definition of all roles with the user archetype on upgrade if no user has added the block to their Dashboard yet.
               Please note: If any user has already added a Text (on cohorts) block to their Dashboard, the upgrade assumes that the capability is used deliberately and does not change the role definitions. If the capability is removed, a notification is shown during the upgrade. If you really want your users to be able to add Text (on cohorts) blocks to their own Dashboard and the capability was removed by the upgrade, you have to allow this capability for the authenticated user role again after the upgrade. Overrides of this capability in other contexts than the system context are not touched by the upgrade. The upgrade step is only processed once per site and not on new installations, so a capability which you have allowed again is not removed again when you upgrade to the next Moodle major version later.
* 2026-10-29 - Documentation: Complete the list of capabilities in the README
* 2026-10-29 - Tests: Call the plugin's own privacy provider instead of the mod_forum provider in test_get_users_in_context()

### v5.3-r1

* 2026-10-21 - Upgrade: Adopt changes from MDL-82650 and use new \core\user::can_view_profile()
* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r3

* 2026-10-20 - Bugfix: Fatal error when serving block files while editing mode is on and the global page has no context, resolves #15

### v5.2-r2

* 2026-07-05 - Adopt upstream changes from MDL-85322 to trust dashboard content in WS context

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r2

* 2025-10-23 - Upstream change: Adopt plugin file service access check changes from block_html in MDL-85037
* 2025-10-23 - Upstream change: Adopt PHPUnit test changes from block_html in MDL-84611
* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\html_writer
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r2

* 2023-10-23 - Adopt Moodle core change in block_html from MDL-77164
* 2023-10-23 - Adopt Moodle core change in block_html to show the block config directly when adding the block from MDL-74465
* 2023-10-23 - Adopt Moodle core change in block_html from MDL-76583
* 2023-10-23 - Adopt Moodle core change in block_html from MDL-76577
* 2023-10-22 - Adopt additional privacy PHPUnit tests from block_html

### v4.2-r1

* 2023-09-01 - Upgrade: Fix a behat test which broke on Moodle 4.2.
* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r2

* 2022-08-11 - Regression: Files and pictures within the block were not shown anymore - Credits to Ian Wild.

### v4.0-r1

* 2022-07-12 - Rename HTML block to Text (similar to MDL-72118).
* 2022-07-12 - Make codechecker happy again
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r5

* 2022-07-28 - Make codechecker happy again

### v3.11-r4

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Update UPGRADE.md

### v3.11-r3

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r2

* 2021-12-25 - Bugfix: Safer unserializing during block restore (see MDL-70823 for details)

### v3.11-r1

* 2021-12-08 - Prepare compatibility for Moodle 3.11.

### v3.10-r2

* 2021-09-29 - Make Moodle Codechecker happy again
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Change Bootstrap labels to badges to comply with Bootstrap 4 standards
* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### Release v3.9-r1

* 2020-07-16 - Prepare compatibility for Moodle 3.9.

### Release v3.8-r1

* 2020-02-21 - Added new functions due to upstream changes in block HTML and Moodle core.
* 2020-02-18 - Prepare compatibility for Moodle 3.8.
* 2019-06-16 - Removed additional tags for dev purposes from behat tests.

### Release v3.7-r1

* 2019-06-17 - Adjusted lib.php due to upstream changes in block HTML.
* 2019-06-17 - Prepare compatibility for Moodle 3.7.

### Release v3.6-r1

* 2019-01-15 - Added newly introduced core function "get_content_for_external".
* 2019-01-15 - Check compatibility for Moodle 3.6, no functionality change.
* 2018-05-12 - Changed travis.yml due to upstream changes.

### Release v3.5-r1

* 2018-05-28 Fixed PHPDoc errors.
* 2018-05-28 Added hr to all possible cases to separate content from cohort restriction info.
* 2018-05-25 Improved Behat tests slighty and added new scenarios.
* 2018-05-25 Changed Behat tests due to changes in the parent block_html.
* 2018-05-25 Check compatibility for Moodle 3.5, no functionality change.

### Release v3.4-r2

* 2018-05-16 Implement Privacy API.
* 2018-04-11 Updated README.md.

### Release v3.4-r1

* 2018-04-10 Prepare compatibility for Moodle 3.4, no functionality change.

### Release v3.3-r1

* 2018-04-06 Prepare compatibility for Moodle 3.3, no functionality change.

### Release v3.2-r4

* 2018-03-29 Added cohorts check for file serving.
* 2018-03-21 Improved displaying of blocks depending on editing mode and ability to edit the block instance.
* 2018-03-20 Improved SQL statement for function block_cohortspecifichtml_cohorts_is_member.
* 2018-03-20 Minor improvements to language file and behat tests.

### Release v3.2-r1 - v3.2-r3

* 2017-12-19 Initial version.
