# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1.Open autodesk fusion 360 .Convert part design to hybrid

<img width="418" height="240" alt="image" src="https://github.com/user-attachments/assets/36440c02-72b7-4676-bb5f-475a6f1567db" />

2.Convert the part design into hybrid design by pressing the notepad symbol near the part design in the browser dialog box and the chossing hybrid design in the opened box and pressing ok.



3.This component has 4 parts.We are gonna start with the base plate.Press create sketch and choose the XY plane.

4.Now Sketch a asymmetrical octagon with; top = 15.98mm, base = 22mm, vertical = 30.3mm, left and right diagonals = 14.1mm and 17.6mm, and bottom and top of the right side = 20mm and 18.85mm.



Holes



Create a centralised 17mm diameter hole 13mm from the right hand side and 17.6mm from the base. Further create 6 3mm diameter holes for pins. These should be positioned identically to those shown in the sketch.  top right is 2.75mm and 4mm from the relevant corner, top left is 7mm and 10.3mm and bottom right is 5mm and 4mm. Subsequent holes continue this trend.



Centre hole



Employ the Fit Point Spline function to sketch a freeform kidney shaped hole in the centre of the plate. This should only be created if it is included on your design. As it is not visible on the 3D view, do not include it if you are assembling from this.



Extrusion



Extrude the sketched plate 3mm.



Gear arm



Gear



Navigate to Utilities, Add-Ins and Scripts and Add-Ins. Execute the SpurGear script. Input values of; module = 1.125, number of teeth = 24, root radius = 0.1mm, gear thickness = 3mm and hole size = 3mm. Although 18 complete teeth are illustrated, in reality approximately 6 are removed to allow for the gear arm.



Conversion to arm



Create a fresh sketch on the gears top face. Project the centre hole. Sketch a construction line 31mm right of centre. On this, create a 8mm outer circle and a 3mm inner hole. Sketch further construction lines, again 31mm right of centre and horizontal. These should also be tangential to the outer circle and projected onto the gear. Remove sections of the gear which impede the arm. Extrude the arm 3mm to merge it with the gear.



Connecting link



Sketch two circles on the XY plane. These should be 31mm apart. Both should have a 7mm outer diameter and 3mm hole. Connect them using two further horizontal construction lines. These symbolise the link and result in a 3mm width. Finally, clip the inner arcs. Extrude the enclosed area 3mm.



Clamp (Gripper Jaw)



Arm



Sketch two 3mm diameter holes on the XY plane. These must be 22mm apart. Around the left hole, sketch a 10mm diameter arc. Extend horizontal 10mm wide lines beyond the right hole.



Slanted jaw



Approximately 1.95mm beneath the top of the plate and 3mm to the right of the right hand hole, sketch a line rising at an angle of 157.65 degrees for a length of 34.39mm. Complete the jaw’s curved, ‘thumb’ like end as depicted. Ensure that the lower arc is parallel to the slanting upper arc.



Extrusion



Extrude the clamp 3mm.



Assembly and joints



Ensure that the root part is selected.



Reproductions



Either copy and paste or, if individual alteration of components is required, utilise Paste New. This should yield two gear arms (one reversed to produce symmetrical arms), two connecting links and two clamps (one mirrored to ensure jaws face each other).



Plate anchoring



Right click on the plate and Ground it.



Joints



Either click J or navigate to Assemble and then Joint.



Link the 3mm central holes on both gear arms to the 3mm central plate mounting holes. Confirm that the gears engage and do so without overlapping.



Connect the 3mm end holes on the connecting links to the 3mm top mounting holes on the plate.



Relate the back 3mm hole on each clamp to the outer 3mm hole on its gear arm via a Revolute joint.



Also, join the 3mm central hole on each clamp to the open end of its connecting link using another Revolute joint.



Gear synchronisation



Access Assemble then Motion Link. Select the central Revolute joints of both gears. Input 360 and -360 degrees for the angles. Confirm the Reverse box to ensure that the gears rotate in opposing directions.

## INPUT: 

#### LINKAGE
<img width="1033" height="530" alt="image" src="https://github.com/user-attachments/assets/b86cfe88-f1ed-427b-864c-1386eb4b5fd4" />


#### BASE PLATE  

<img width="1067" height="702" alt="image" src="https://github.com/user-attachments/assets/3176b9eb-8ad8-4f33-9a56-6071fdf66e51" />


#### GEAR LINKAGE
<img width="1061" height="598" alt="image" src="https://github.com/user-attachments/assets/3d78c703-13d6-46bb-a463-7b07f843a11b" />


#### FINGER
<img width="1055" height="658" alt="image" src="https://github.com/user-attachments/assets/99778358-f966-4fea-9767-4beae71f7b85" />

#### ASSEMBLED VIEW
<img width="1035" height="683" alt="image" src="https://github.com/user-attachments/assets/1688355c-849d-4fd5-85f9-0c26d0ede1ba" />

## OUTPUT:

<img width="1035" height="683" alt="image" src="https://github.com/user-attachments/assets/1688355c-849d-4fd5-85f9-0c26d0ede1ba" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
