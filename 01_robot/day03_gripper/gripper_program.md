## Gripper Program

____

CUP_Grip_1

#0:  Grasp

 input -> DI : 10 , Output -> RG2-0 Width 80mm, 10 N, DO : 10



#1: Release

 input -> D1 : 01, Output -> RG2-0 Width 80mm, 10 N, DO : 01

___

Grip_1

#0: Grasp

Input -> DI:10 & RG2-0 Width >=44 mm, Output -> RG2-0 Width 80 mm, 15 N, DO :10



#1: Release

Input -> DI:01&RG2-0 Width <= 44 mm, Output-> RG2-0 Width 100 mm, 15 N, D0: 01



bit : 0 / 1, 2가지, off /on



00 : Release 100

01 : Cup Grasp 80

10 : Block Grasp 40

11 : Board Marker Grasp 20



Grip_All



~~ tild

' back tic

!
