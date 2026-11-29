# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## Procedure:

1. Open Autodesk Fusion 360 and create a New Part Design. Set the document units to millimetres (mm). 

2. Select Create Sketch and choose the XY plane to draw the base plate.(i.e., choose top view) 

3. Select Create → Slot → Center-to-Center Slot and draw an elongated slot-shaped profile for the 
base plate. Set the width to 36 mm using the dimension R18 at both rounded ends and set the distance 
between the end centres to 56 mm. Choose Create → Circle → Center Diameter Circle and draw two 
circles of diameter Ø16 mm at the centres of the two rounded ends of the base plate.

<img width="875" height="593" alt="image" src="https://github.com/user-attachments/assets/3570c510-eb7d-402b-a236-9dd32e3b806c" />

<img width="630" height="535" alt="image" src="https://github.com/user-attachments/assets/9e67b771-313e-40c1-a66b-f68089e85efa" />

4. Click Finish Sketch. Select Create → Extrude, select the slot-shaped profile and make sure that the 
circles are not selected, hence we would get 2 holes automatically.Finally extrude it upward by 8 mm. 
Click OK to form the base plate.

<img width="545" height="627" alt="image" src="https://github.com/user-attachments/assets/0757ae7b-4309-4b86-b41f-2bef5e852e6f" />

<img width="618" height="607" alt="image" src="https://github.com/user-attachments/assets/2a4e4d47-27ab-4348-a61e-1b3f90d9a674" />

5. Select the top face of the base plate and click Create Sketch. Select Create-> Two-Point Rectangle, 
draw a rectangular profile of length and breadth 40mm and 10mm respectively, and make sure its 
topside is along the topside of the slot and the rectangle is between the 2 circles. Select Create->sketch 
dimensions , then adjust the horizontal distance between the centre and the 10mm side is 8mm

<img width="463" height="466" alt="image" src="https://github.com/user-attachments/assets/532047b9-049c-4a8e-aa88-0158b8a9171f" />

6. Click Finish Sketch. Select Create → Extrude, select the rectangular profile and extrude it upward 
by 32 mm. Set the operation to Join and click OK to form the vertical support.

<img width="896" height="625" alt="image" src="https://github.com/user-attachments/assets/a6073226-6865-4420-ae7a-07524d745595" />

7. Select the top face of the horizontal arm and click Create Sketch.Select Create->line, then draft a 
line of length 32mm from the centre of the outer side of the rectangle(40 by 10 )  .Choose 
Create->Center Diameter Circle and draw two concentric circles with outer diameter Ø30 mm and 
inner diameter Ø20 mm at the line’s end point that’s outside the sketch. 

8. From the 2 endpoints of the rectangular profile draw 2 lines that just touches the circle.Select 
constraints->Tangent , and apply it between the line and circle on each side.Finally trim out the extra 
line peeking out the other side of circle and the lower portion of the Ø30 mm circle.

<img width="438" height="439" alt="image" src="https://github.com/user-attachments/assets/3ec915ba-48a6-4239-a5c8-fb918efd15af" />

9. Click Finish Sketch. Select Create → Extrude and select the newly created  profile excluding the 
inner circle. To a distance of 10mm below, keeping the operation as Join. Click OK

<img width="786" height="508" alt="image" src="https://github.com/user-attachments/assets/1c8ff1b0-bf14-4ec4-a236-fb3629e8fefa" />

10. Now select the newly extruded profile and click Create Sketch. At the centre of the circular hole 
use Create->centre diameter circle, then draw 2 concentric circles of diameter Ø20mm and Ø30mm.

<img width="535" height="422" alt="image" src="https://github.com/user-attachments/assets/c3856b4a-4e63-43a1-a700-dbb99e8d3a74" />

11. Click Finish Sketch. Select Create → Extrude, select the circular profile, excluding the inner circle   
and extrude it by 10 mm upwards. Set the operation to Join and click OK

<img width="805" height="497" alt="image" src="https://github.com/user-attachments/assets/3cb7490f-8b96-43bd-938a-b7aafdbd7fb1" />

12.Select the base plate or the slot profile and click create sketch.Then select Create->Centre rectangle, 
draft at the centre point of the lower side of the slot whose length is 12mm and breadth is 52mm. Then 
finally Select Modify->Trim, and trim out the rectangular parts outside the slot profile 

13.Finally select finish sketch.click create->extrude and select the newly created rectangular profile 
and extrude to a height of 32mm.Click Ok.

<img width="497" height="326" alt="image" src="https://github.com/user-attachments/assets/ef7df6e0-00f3-4b47-ab82-5dcb2ec713cd" />

<img width="637" height="535" alt="image" src="https://github.com/user-attachments/assets/3abc1e4e-0a70-4300-894a-63278a8f1112" />

14.Now select Modify->chamfer, then chamfer the edges sharply at the top edge by 26mm and bottom 
edge by 32mm.

<img width="711" height="521" alt="image" src="https://github.com/user-attachments/assets/d1e76313-76bb-46de-9fe0-b752d5ccc435" />

15. Select Design → Drawing → From Design to generate the engineering drawing of the completed 
model. 

16. Choose the drawing standard, sheet size and orientation as required. Place the base view of the 
model on the drawing sheet. 

17. Select Projected View, click the base view and place the front, side and top views by moving the 
cursor in the required directions. 

18. Place an isometric view in an open area of the drawing sheet to represent the completed 3D model. 

19. Use the Dimension tool to add the required dimensions and annotations, including Ø30 mm, Ø20 
mm, Ø16 mm, R18, 56 mm, 40 mm, 32 mm, 12 mm and the thickness dimensions.

## Output:

<img width="583" height="644" alt="image" src="https://github.com/user-attachments/assets/7d694079-c558-416d-82e0-305e3d46723d" />

<img width="805" height="583" alt="image" src="https://github.com/user-attachments/assets/dbfe8f90-c4c9-4a6d-9945-2ab6e8e3bb0a" />

## RESULT: 
Thus, the 3D model is created from given isometric drawing.


