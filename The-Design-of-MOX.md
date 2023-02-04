# Design Opportunities

The task of building test rigs, machines, props, robots and other assemblies from 3D-printed components is made much easier if a collection of re-usable printed parts is built up over time. When more and more parts are added to the collection, fewer and fewer new parts are needed with each successive build. This reduces build time and expenses, and provides a way for objects created this way to be reused rather than being put into the waste stream.

This opportunity to improve 3D printing workflows for students, makers, and hobbyists is what prompted the creation of MOX.


# Approach: 

* **Do no harm**. Parts and processes should be designed with safety first in mind. Parts or assemblies designed to do harm to humans or other animals are strictly prohibited. Off-the-shelf components should not be attached, modified, or used in ways that contravene their intended purpose or associated safety practices. Parts and processes should also be designed to minimize their environmental impact.

* **Embrace both the capabilities and constraints of 3D printing technology**. Parts should be highly printable. The strength and dimensional precision requirements placed on a part should not exceed the capability of common FFF 3D printers and materials. When a particular function could be achieved better and/or more economically by an off-the-shelf component, there is no compelling reason to 3D print a component to perform that function.

* **Maximize reusability, simplicity, and versatility**. Each piece should be simple and versatile, and there should be only a very limited number of them. It may be tempting to design bespoke structural parts for particular use cases, but it is preferable to use simple, versatile parts for the sake of re-usability and to ensure accessibility of the part system as a whole, even if it is less efficient or elegant to do so. 


# Layout: 

* There are several scales at which a 3D-printed part system may be expected to operate, from tiny maze-navigating robots to kitchen-table sized scientific test rigs. Therefore it is useful to have separate part systems for separate contexts. We have chosen to achieve this by creating several related part systems based on the different sizes of metric fasteners. The MO2 system uses 2mm machine screws as its primary joining method, the MO3 system used 3mm machine screws, and so on. Each successive system is designed to withstand larger loads and interface with larger off-the-shelf components.

* Parametric (editable) part files are written in OpenSCAD, a script-based CAD language built on C++. Printable files are shared as STL files.

* 10 mm is considered a whole unit. It is understood that if the size of a part is described as "one by two by four," then what is meant is the part is 10mm x 20mm x 40mm. 2.5 mm is the smallest sub-unit for the dimensions of all parts. Wherever possible, the outer dimensions of a part should align with a 2.5mm 3D grid. This way, parts can be stacked or layered when assembled and line up properly.  

* Structural pieces have two primary morphologies: plate and solid. Plate components include both flat and shell pieces, where the walls are multiples of 2.5 mm in thickness, i.e. 2.5 mm, 5 mm, 7.5 mm. Shell pieces are portions of a shell **outside** a 10n mm x 10p mm x 10q mm rectangular prism, where n, p, and q are whole numbers. Solid components are made up of 10n mm x 10p mm x 10q mm rectangular prisms or multiple of these prisms joined together.

* Structural pieces have 3mm holes laid out on a 10mm grid. These holes are used for through-bolt joining with standard M3 machine screws, and as bushings for 3mm round rods. To reduce friction, holes can be smoothed by rotating a 3mm round rod and moving it back and forth in a hole using a power drill. 

* Structural or bridge pieces may have rectangular pockets into which a M3 machine screw nut can be inserted, such that the nut cannot rotate within the pocket. A machine screw can be screwed into these captive nuts from outside the part, making joining parts easier and more versatile.

* Wheels and gears can be fastened to a 3mm round rod using either an M3 machine screw or an M3 grub screw as a set screw. Wheels and gears have nut pockets near the center bore for this set screw. 3mm round rods should have flat spots ground into them wherever a wheel or gear is attached, which can be achieved using a hand file.

* Transition pieces connect to off-the-shelf components using the intended mounting hardware and method. For example, to make a transition piece for a mini servo motor, we could make a clamshell-like printed case that snugly encloses it. Or we could make a mounting plate with holes aligned to the servo's mount holes. The second option is preferable because it performs better and is simpler and more robust.

 




