# Structure
All the structural pieces described here should be thought of as basic forms that can be resized and modified as needed. A host of different sizes of each part are provided in the part library as STL files, and the source .SCAD files can be used to generate parts of any size desired. 

## Plate 

#### Flat
![Flat Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Flat/Flat%20Example%20Image.png)

*** 

### Shells
Shell structural pieces take the form of thin "shells" around an imaginary 10n mm x 10m mm x 10h mm cube, where n, m, and h are whole numbers. Their default wall thickness is 2.5mm, but thicknesses of 5mm, 7.5mm, or even 10mm may be used if needed. The intended consequence of shell pieces enveloping an imaginary rectangular prism with whole number side lengths is so that solid pieces can fit perfectly inside shell pieces. For example, a 2x2x2 solid cube part would fit perfectly inside a 2x2x2 bin part. 

There are six non-trivial ways to construct a 3D-printable form by removing the sides of a cube. Firstly we may remove one side and be left with an open-topped box, which we will call a "**bin**." There are two unique ways to remove two sides of the cube, the first being to remove two sides that share an edge, which we will call a "**sofa**," and the second being to remove two opposite sides, which we will call a "**tube**." Similarly there are two unique ways to remove three sides: we can remove three sides that share a corner and get a "**corner**" form, or remove two opposite sides and a side connecting them to get a "**cee**" form as the result resembles the letter C. There is only one way to remove four sides and still have the remaining two sides connected: the remaining two sides must share an edge, which we will call a "**vee**." Note that a complete cube is left out of this discussion as it would be impossible to 3D print a hollow cube without having support material inside that is impossible to remove.
#### Bin
![Bin Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Bin/Bin%20Example%20Image.png)

***

#### Sofa
![Sofa Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Sofa/Sofa%20Example%20Image.png)

***

#### Tube
![Tube Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Tube/Tube%20Example%20Image.png)

***

#### Corner
![Corner Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Corner/Corner%20Example%20Image.png)

***

#### Cee
![Cee Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Cee/Cee%20Example%20Image.png)

***

#### Vee
![Vee Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Plate/Vee/Vee%20Example%20Image.png)

***

## Solid
#### quickStick
![quickStick Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Solid/quickStick%20Example%20Image.png)

#### quickFrame
![quickFrame Example Image](https://github.com/M3Z-Robotics/M3Z-part-library/blob/master/Part%20Library/Structure/Solid/quickFrame%20Example%20Image.png)