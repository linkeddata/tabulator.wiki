The Sharing control allows you to control who you share your documents and data with.  It allows you to give individuals, groups, or the whole world, specific levels of access.

## How to use it

Suppose we are using it look at a folder.  In this case, the folder doesn't actually have its own access set, so the access to this folder is just determined by the defaults for a higher folder.

![Greyed out interface](images/sharing/pane-using-defaults.png)


* The panel is grey font because it cannot be edited at this stage.

If you want to set specific access to this folder, then you press the button "Set specific sharing for this folder".  Then the control becomes colored and allows you to change the access.

![Colored sharing control](images/sharing/sharing-control-editing.png)

After pressing the button, the display changes to indicate that we are now specifically controlling sharing for this folder. Looking at this panel, it divides people by what access they have.  The bottom row, green, is of people who can read the thing, but they can't change it in any way.  The red row, in the middle, is of people who can read information and change it. The top row (purple) has people who have complete control -- they can control who else has what form of access.  (Roles like "Poster" and "Submitter" do not apply to all applications.)

Now the sharing for the folder is being controlled, that level of sharing will affect access to the folder itself -- listing of the things in it for example, but also it will be the default sharing for new things in the folder which do not 
have their own sharing set up.

When folders are set up by applications, this may all be taken care of by the applications when they create new tools and work objects.

There is a button in fact to break that link, and control the access to the folder itself but give different default access to things within it.

![separate editing](images/sharing/sharing-separate.png)



***
### Design decisions

* Instead of giving separate checkboxes for each person for different types of access (Read Write and Control) the control organizes people by the combinations, which are given names like "Owner" (RWC), "Viewer" (R).

* Some of the combinations are emphasized, in that they are less useful or intuitive, and not offered unless an access control list is found which has that combination.

* When an ACL is not editable, then only the combinations used are shown, like in the first figure above.
 
* This means that any agent can only appear on one row. 

* This means that people access can be changed by dragging them up or down the control.




