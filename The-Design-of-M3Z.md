# Design Problem / Opportunity
Makers should be able to take advantage of 3d printing technology to complete builds without having to design their own basic parts. Designers of functional 3D printed parts should have a standardized system to allow for enhanced versatility of parts through universal compatibility. Students and other makers of all backgrounds should be able to construct simple and moderately complex machines quickly and cheaply. 

# Design Specs, Approach, and Layout
## Design Specs: A printable build system that is both expansive and accessible.

* **Expansive:** this system should truly be used to _build anything._ Standardized, general purpose structural pieces form the skeleton of a build, and customized brackets, mounting plates, and other transition pieces make it easy to incorporate off-the-shelf components into a build.

* **Accessible:** Anyone around the world should be able to contribute to, customize, and access this system. Printable part files should be shared freely, and editable part files should be shared in formats accessible to free, open-source software.

## Approach: design guidelines used to meet specs

* Embrace both the capabilities and constraints of 3D printing technology. Parts should be highly printable. The strength and dimensional precision requirements placed on a part should not exceed the capability of common 3D printers and printed materials.

* The set of structural pieces should be parsimonious: Each piece should be simple and versatile, and there should be only a very limited number of them. It may be tempting to design bespoke structural parts for particular use cases, but it is preferable to use simple, versatile parts for the sake of re-usability and to ensure accessibility of the part system as a whole, even if it is less efficient or elegant to do so.

* Off-the-shelf components should be used in lieu of 3D-printed components whenever it is economical to do so.The classic example is the 3D-printed omnidirectional wheel. One could in theory 3D-print and assemble an omnidirectional wheel, but commercially available ones are so cheap and perform so much better than printed wheels that there is no compelling reason to design printable ones. Rather, if necessary a printed transition piece should be designed to bridge between this off-the-shelf component and M3Z structural pieces. 

* Transition pieces should connect to off-the-shelf components using the intended mounting hardware and method. For example, to make a transition piece for a mini servo motor, we could make a clamshell-like printed case that snugly encloses it. Or we could make a mounting plate with holes aligned to the servo's mount holes. The second option is preferable not because it performs better but because it is simpler and more robust.

## Layout: specific design choices that define the system

* Parametric (editable) part files are written in OpenSCAD, a script-based CAD language built on C++. Printable files are shared as STL files.

* 10 mm is considered a whole unit. It is understood that if the size of a part is described as "one by two by four," then what is meant is the part is 10mm x 20mm x 40mm. 2.5 mm is the smallest sub-unit for the dimensions of all parts. Wherever possible, the outer dimensions of a part should align with a 2.5mm 3D grid. This way, parts can be stacked or layered when assembled and line up properly.  

* Structural pieces have two primary morphologies: plate and solid. Plate components include both flat and shell pieces, where the walls are multiples of 2.5 mm in thickness, i.e. 2.5 mm, 5 mm, 7.5 mm. Shell pieces are portions of a shell **outside** a 10n mm x 10p mm x 10q mm rectangular prism, where n, p, and q are whole numbers. Solid components are made up of 10n mm x 10p mm x 10q mm rectangular prisms or multiple of these prisms joined together.

* Structural pieces have 3mm holes laid out on a 10mm grid. These holes are used for through-bolt joining with standard M3 machine screws, and as bushings for 3mm round rods. To reduce friction, holes can be smoothed by rotating a 3mm round rod and moving it back and forth in a hole using a power drill. 

* Structural or bridge pieces may have rectangular pockets into which a M3 machine screw nut can be inserted, such that the nut cannot rotate within the pocket. A machine screw can be screwed into these captive nuts from outside the part, making joining parts easier and more versatile.

* Components such as wheels and gears can be fastened to a 3mm round rod using either a M3 machine screw or an M3 grub screw as a set screw. 3mm round rods should have flat spots ground into them using a hand file.



 




