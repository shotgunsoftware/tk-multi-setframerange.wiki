> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-multi-setframerange/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v0.6.2
**2025-Mar-14**

Accurately get the frame range from site to Houdini.

# v0.6.1
**2024-Sep-9**

Run mogrify to strip the problematic profiles

# v0.6.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v0.5.2
**2024-Jan-1**

Fix error handling issue (Thanks to @diegogarciahuerta) and documentation updates.

# v0.5.1
**2021-Dec-1**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v0.5.0
**2021-Jun-02**

Rebranded to ShotGrid

# v0.4.1
**2020-Mar-16**

Adds Python 3 support for the Maya hook.

# v0.4.0
**2019-Oct-24**

- Get and set frame range methods broken out into hooks.
- Added a `menu_name` app setting.

*Details:*

- Software specific logic for getting and setting the frame range have now been split out into hooks.
Each hook contains a `get_frame_range` and `set_frame_range` method. This makes it possible to implement behaviour for different engines without needing to modify the base app.
A big thank you goes to Diego Garcia Huerta for submitting this, and to Alex Hughes for making numerous revisions to get it ready for release.
- There is now a `menu_name` app setting, that allows you to define multiple instances of the app in an environment with different Shotgun menu names. This means you can now have multiple instances pointing at different fields in Shotgun, so that you can choose which fields to synchronize against.

# v0.3.0
Adds context changing support.

# v0.2.4
Improved formatting for display of frame ranges in nuke.

# v0.2.3
Added support for the new 3DS Max Engine supporting MaxPlus and Max version 2015.

# v0.2.2
Improved handling of multiple frame range updates.

*Details:*
The app now attempts to update the frame range every time you run it.
This is a slight change to the behaviour - previously it would first check
and see if the frame range needed updating and if so attempt to update it.
This was causing some issues when a shot for example had different anim and render
frame ranges. This release solves this by running the update every time to 
ensure that all fields are updated.

# v0.2.1
Minor tweaks and bug fixes.

*Details:*
- Softimage logic now sets the global in and out range as well as the render range.
- Houdini logic now sets the global frame ranges via hscript tset command.

# v0.2.0
Added support for 3dsmax.

# v0.1.7
Maya frame range adjustments now also updates the render globals and the animation frame range.

# v0.1.6
Maya frame range adjustments now also updates the render globals and the animation frame range.

# v0.1.5
Added Houdini support

*Details:*
Added Houdini support

# v0.1.4
Renames and support for the new name Sgtk.

# v0.1.3
Added Softimage support.

# v0.1.2
Added icon.

# v0.1.1
Uses new Tank QT access. Updated manifest to be v0.12.5 compliant.

# v0.1.0
Initial release
























