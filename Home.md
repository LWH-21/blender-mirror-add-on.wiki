Welcome to the blender-mirror-add-on wiki!

Add-On is the general term for any optional script that extends Blender's functionality. This one is used to copy vertex groups from one side to the other of the model. You can also assign the weight on one half of a model and then copy these weights on the other side. It’s an easy way to spare you half of the weight painting work ! 

It complements the "Mirror Vertex Group" and "Mirror Vertex Group (topology)" functions, who I never managed to run correctly.

It is of course written in Python and released under the GNU Licence.

I tested it with Blender 2.73a, 2.72a, 2.72b, 2.69, 2.60

*****************

**Installation :**

1. Start Blender. Open User Preferences, the addons tab 
2. Click "install from file" and point Blender at the downloaded zip. The add-on would be installed in the "Mesh" categories.
3. Activate the Mirror Vertex Groups addons from user preferences
3. Save user preferences if you want to have it on at startup.

![](https://github.com/LWH-21/blender-mirror-add-on/blob/master/install.png)

*****************

**Interface:**

This addon adds the panel "Mirror Vertex Group" in the "Properties Window", "Object Data" tab. It also adds three items in the "Vertex special groups" menu.

The new functions are :

1. « From left to right » : Copies the vertex groups from left to right. For each group of vertices identified by name as being on the left side of the model, the script will create the corresponding group right. For example, to Ear.L, the script will create Ear.R and will assign the corresponding vertices.
2. « From right to left » : Copies the vertex groups from right to left. For each group of vertices identified by name as being on the right side of the model, the script will create the corresponding group left. For example, to Ear_R, the script will create Ear_L and will assign the corresponding vertices.
3. « Unmirrored vertices » : Create a group containing all vertices for which no match could be found.
4. Textbox « Filter » : Limits the action buttons "From left to right" and "From right to left" on groups corresponding to the filter. For example, if you enter "finger" in this area, only the vertex groups containing the letters "finger" will be mirrrored.
5. Menu « Mirror active group » : Work only with the selected vertex group.
6. Menu « Sort by position » : Sort the vertex groups according to their Z position.
7. Menu « Sort by side » : Sort the vertex group  regardless of the side indication. E.g. "L_Head", "R_Head", "Head.Right" or "Head Right" will only be sorted on "Head".
 
*****************

**Remarks:**

1. The script work properly if the model is symmetrical (or at least approximately symmetrical) and position (0,0,0). In case of imperfect symmetry, the script tries to find for each vertex, its opposite.
2. The script identifies the vertex groups side with their names. It is necessary that each group name contain an “side suffix” (or prefix).The Left/right separators can be either the second position or last-but-one. If there is a lower or upper case L, R, left or right, the script handles the counterpart correctly. Valid separators are :  Underscore (arm_L -> arm_R or Left_arm -> Right_arm), Point (arm.Left -> arm.Right or L.arm -> R.arm), Dash (arm-l -> arm-r or left-arm -> right-arm), Space(arm L -> arm R or LEFT arm -> RIGHT arm).
