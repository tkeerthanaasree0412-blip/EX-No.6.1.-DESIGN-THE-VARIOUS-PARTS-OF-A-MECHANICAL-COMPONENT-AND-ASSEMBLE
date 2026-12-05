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

<img width="572" height="250" alt="image" src="https://github.com/user-attachments/assets/b5f5a66d-c6c3-4c11-937a-5eaf5ae06914" />


3.This component has 4 parts.We are gonna start with the base plate.Press create sketch and choose the XY plane.


~Base plate:

4.Press create sketch and choose the XY plane.Now Sketch a asymmetrical octagon with by using the lines; top = 15.98mm, base = 22mm, vertical = 30.3mm, left and right diagonals = 14.1mm and 17.6mm, and bottom and top of the right side = 20mm and 18.85mm.

<img width="507" height="568" alt="Screenshot 2026-11-08 233147" src="https://github.com/user-attachments/assets/33505aa1-b53d-42db-bb86-34c1f77c2064" />
<img width="363" height="461" alt="Screenshot 2026-10-11 172134" src="https://github.com/user-attachments/assets/ca2e852a-e322-4ca9-88e4-7b56271ba089" />


5.Create a centralised 17mm diameter hole by using circle option and draw different circles of the following measurements to create holes 13mm from the right hand side and 17.6mm from the base. Further create 6 3mm diameter holes for pins. These should be positioned identically to those shown in the sketch.  top right is 2.75mm and 4mm from the relevant corner, top left is 7mm and 10.3mm and bottom right is 5mm and 4mm. Subsequent holes continue this trend.

<img width="363" height="461" alt="image" src="https://github.com/user-attachments/assets/494b2f0f-649f-41e6-910f-81e91665c8a6" />


6.Extrude the sketched plate 3mm.

<img width="503" height="605" alt="Screenshot 2026-11-03 211338" src="https://github.com/user-attachments/assets/7c7d4921-820d-43ff-adbf-41c7ada19fd8" />


~Gear:

7.Go to Utilities, Add-Ins and Scripts and Add-Ins. Execute the SpurGear script. Input values of; module = 1.125, number of teeth = 24, root radius = 0.1mm, gear thickness = 3mm and hole size = 3mm. Although 18 complete teeth are illustrated, in reality approximately 6 are removed to allow for the gear arm.

<img width="590" height="224" alt="image" src="https://github.com/user-attachments/assets/7697021b-be65-4eab-a491-e69d387af236" />

<img width="1069" height="678" alt="image" src="https://github.com/user-attachments/assets/8ec18482-1965-42e1-853c-cbe82824a08b" />


<img width="254" height="467" alt="image" src="https://github.com/user-attachments/assets/2bea569d-e887-4ee8-bdb3-68564cd15353" />


8.Create a fresh sketch on the gears top face.Draw a construction line of 31mm.Now using the slot option draw a slot.The outer diameter is 8mm and the inner diameter is 3mm and press finish sketch.


<img width="718" height="350" alt="image" src="https://github.com/user-attachments/assets/85581c33-9a42-4048-b06c-a676b9eb9725" />

9.Now using the extrude option under the join operation and extrude it for 3mm.Now our gear component is done.


<img width="503" height="605" alt="Screenshot 2026-11-03 211338" src="https://github.com/user-attachments/assets/061c78ea-3d50-431b-bb43-b63c28364f57" />


~Gripper:

10.Sketch two 3mm diameter circle on the XY plane. These must be 22mm apart. Around the left circle, sketch a 10mm diameter arc. Extend horizontal 10mm wide lines beyond the right hole.



11.Approximately 1.95mm beneath the top of the plate and 3mm to the right of the right hand hole, sketch a line rising at an angle of 157.65 degrees for a length of 34.39mm. Complete the jaw’s curved, ‘thumb’ like end as depicted. Ensure that the lower arc is parallel to the slanting upper arc.


12.Extrude the clamp 3mm.Ensure that the root part is selected.


<img width="503" height="605" alt="Screenshot 2026-11-03 211338" src="https://github.com/user-attachments/assets/6b203d24-60fd-489d-9e72-61ac133c635f" />


13.Now except for the base plate we have to make copies for the other components using the copy and paste new option  and create duplicates 


14.Now we have to make sure that the base plate is grounded we can do that by Right clicking on the plate and using the ground option to Ground it.

15.For joining the components go to Assemble and then Joint.


<img width="572" height="620" alt="image" src="https://github.com/user-attachments/assets/114337ae-deb5-4797-bc2d-6987057cdc09" />


16.Link the 3mm central holes on both gear arms to the 3mm central plate mounting holes. Confirm that the gears engage and do so without overlapping.Connect the 3mm end holes on the connecting links to the 3mm top mounting holes on the plate.

17.Relate the back 3mm hole on each clamp to the outer 3mm hole on its gear arm via a Revolute joint.
Also, join the 3mm central hole on each clamp to the open end of its connecting link using another Revolute joint.

18.Access Assemble then Motion Link. Select the central Revolute joints of both gears. Input 360 and -360 degrees for the angles. Confirm the Reverse box to ensure that the gears rotate in opposing directions.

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
