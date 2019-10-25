This app helps managing the frame range in the currently open scene. 
You can access it from the Shotgun menu by clicking the **Sync Frame
Range with Shotgun** menu option.

When you click it, the Shotgun Toolkit will look at the shotgun entity associated with the current 
work area (typically a Shot) and look for in and out fields which contain the in and out
frame information. Typically, this is something used in conjunction with Shots and in that case
the app uses the standard shot in and out fields defined in Shotgun's default config. However,
it is perfectly possible to configure the app to pull the frame ranges from other fields too.

<center>
![Shotgun](images/shotgun.png) 
</center>


Once you run the App, it will update the current scene with those ins and 
outs and finally display a summary message:

<center>
![Nuke](images/nuke.png)
</center>

If you would like to be able to choose between which fields to sync, you can define separate instances of this app in the environment configuration.
To do this, set a different app instance name, `menu_name` and in and out frame fields for each instance:

```yaml
tk-multi-setframerange_cuts:
  menu_name: Sync frame range using cut fields
  sg_in_frame_field: sg_cut_in
  sg_out_frame_field: sg_cut_out
  location: "@apps.tk-multi-setframerange.location"
tk-multi-setframerange_handles:
  menu_name: Sync frame range using handle fields
  sg_in_frame_field: sg_handle_in
  sg_out_frame_field: sg_handle_out
  location: "@apps.tk-multi-setframerange.location"
```
These should then appear as separate options in the Shotgun menu:
<center>
![Multiple instances](images/multiple_instances.png)
</center>

