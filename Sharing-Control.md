The Sharing control allows you to control who you share your documents and data with.  It allows you to give individuals, groups, or the whole world, specific levels of access.

## How to use it

Suppose we are using it look at a folder.  In this case, the folder doesn't actually have its own access set, so the access to this folder is just determined by the defaults for a higher folder.

<img src="images/sharing/using-defaults.png" align="right" width="80%">

* The panel is grey font because it cannot be edited at this stage.

If you want to set specific access to this folder, then you press the button "Set specific sharing for this folder".  Then the control becomes colored and allows you to change the access.


<img src="images/sharing/sharing-control-editing.png"  width="80%">

After pressing the button, the display changes to indicate that we are now specifically controlling sharing for this folder. Looking at this panel, it divides people by what access they have.  The bottom row, green, is of people who can read the thing, but they can't change it in any way.  The red row, in the middle, is of people who can read information and change it. The top row (purple) has people who have complete control -- they can control who else has what form of access.  (Roles like "Poster" and "Submitter" do not apply to all applications.)

Now the sharing for the folder is being controlled, that level of sharing will affect access to the folder itself -- listing of the things in it for example, but also it will be the default sharing for new things in the folder which do not 
have their own sharing set up.

When folders are set up by applications, this may all be taken care of by the applications when they create new tools and work objects.

There is a button in fact to break that link, and control the access to the folder itself but give different default access to things within it.  

When you press that button, the controls doubles up, the top half being for the folder itself and the bottom the default for its contents.  Initially they are set to the same sharing, but you can edit them separately.


<img src="images/sharing/sharing-separate.png" width="80%">

Now it is possible to edit each separately.  Here is the same control after the person Sarven has been moved from the "Posters" category to the  "editors" category, and public access has been changed to "Submitters".

<img src="images/sharing/separet-after-edit.png"  width="80%">

You can see there is now a button to "Set default for folder contents to just track the sharing for this folder".  This will take the control back to the linked state, throwing away the separate defaults which had been set.

### Editing the sharing

This can be done by 

* dragging existing people groups, or  "Everyone" from one role to another

* dragging in people, groups, etc from other sharing panels of other things 

* TBD: various other pickers, typing in names, webizen.org queries, etc


***
### Design decisions

From the developer point of view, here are some design choices which were made and rationale.

* Instead of giving separate checkboxes for each person for different types of access (Read Write and Control) the control organizes people by the combinations, which are given names like "Owner" (RWC), "Viewer" (R).  For example, the Append bit is implied by the Write bit, so combinations which have both are suppressed. 

* Some of the combinations are de-emphasized, in that they are less useful or intuitive, and not offered unless an access control list is found which already has that combination.

* When an ACL is not editable, then only the combinations used are shown, like in the first figure above.
 
* This means that any agent can only appear on one row. 

* This means that people access can be changed by dragging them up or down the control.

* A region for people in one role is drop target.  When you drop something on it, it  figures out whether the relationship is accessTo, accessClass, origin, originClass as a function of what class of thing was dropped on it.




