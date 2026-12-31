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

___



bit : 0 / 1, 2가지, off /on



00 : Release 110

01 : Cup Grasp 80

10 : Block Grasp 44

11 : Board Marker Grasp 25



Grip_All_1

#0: Release

Input -> DI:00 , Output -> RG2-0 Width 110 mm, 15 N, DO :00

#1: Cup Grasp

Input -> DI:01, Output-> RG2-0 Width 80 mm, 15 N, D0: 01

#2: Block Grasp

Input -> DI:10 , Output -> RG2-0 Width 42 mm, 15 N, DO :10

#3: Board Marker Grasp

Input -> DI:11, Output-> RG2-0 Width 25 mm, 40 N, D0: 11





~~ tild

' back tic

!
