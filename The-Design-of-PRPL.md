# Design Opportunities

The task of building test rigs, machines, props, robots and other assemblies from 3D-printed components is made much easier if a collection of re-usable printed parts is built up over time. When more and more parts are added to the collection, fewer and fewer new parts are needed with each successive build. This reduces build time and expenses, and provides a way for objects created this way to be reused rather than being put into the waste stream.

This opportunity to improve 3D printing workflows for students, makers, and hobbyists is what prompted the creation of PRPL.


# Approach: 

* **Do no harm**. Parts and processes should be designed with safety first in mind. Parts or assemblies designed to do harm to humans or other animals are strictly prohibited. Off-the-shelf components should not be attached, modified, or used in ways that contravene their intended purpose or associated safety practices. Parts and processes should also be designed to minimize their environmental impact.

* **Embrace both the capabilities and constraints of 3D printing technology**. Parts should be highly printable. The strength and dimensional precision requirements placed on a part should not exceed the capability of common FFF 3D printers and materials. When a particular function could be achieved better and/or more economically by an off-the-shelf component, there is no compelling reason to 3D print a component to perform that function.

* **Maximize reusability through simplicity and versatility**. Instead of designing highly tailored parts for each successive build, where possible we use assemblies of simple, reusable parts. 


# Layout: 

* Parts fall into three categories: **Strucure,** **Function,** and **Transition.**

* **Structure** parts can have different morphologies, including **plate,** **solid,** and **truss.** Plate components include both flat and shell pieces, where the walls are multiples of 2.5 mm in thickness, i.e. 2.5 mm, 5 mm, 7.5 mm. Shell pieces are portions of a shell **outside** a 10n mm x 10p mm x 10q mm rectangular prism, where n, p, and q are whole numbers. **Solid** components are made up of 10n mm x 10p mm x 10q mm rectangular prisms or multiple of these prisms joined together. **Truss** parts consist of links and hubs. Links are long, thin pieces that slot into multifaceted hubs. Both hubs and links may have 3mm holes. Many links and hubs can be assembled into a rigid, lightweight truss structure. A link is joined to a hub without fasteners simply by inserting one end into a "twistlock" joint on a hub and rotating the link 90 degrees. 

* **Structure** parts have 3mm holes laid out on a 10mm grid. These holes are used for through-bolt joining with standard M3 machine screws, and as bushings for 3mm round rods. A 3D printed 3mm hole can be effectively smoothed by spinning a 3mm round rod in it with a power drill. The result is a bushing with surprisingly low friction and slop. 10 mm is considered a whole unit. It is understood that if the size of a part is described as "one by two by four," then what is meant is the part is 10mm x 20mm x 40mm. 2.5 mm is the smallest sub-unit for the dimensions of all parts. Wherever possible, the outer dimensions of a part should align with a 2.5mm 3D grid. This way, parts can be stacked or layered when assembled and line up properly.

* Parametric (editable) part files are written in OpenSCAD, a script-based CAD language built on C++. Printable files are shared as STL files.  

* Structural or bridge pieces may have rectangular pockets into which a M3 machine screw nut can be inserted, such that the nut cannot rotate within the pocket. A machine screw can be screwed into these captive nuts from outside the part, making joining parts easier and more versatile.

* Wheels and gears can be fastened to a 3mm round rod using either an M3 machine screw or an M3 grub screw as a set screw. Wheels and gears have nut pockets near the center bore for this set screw. 3mm round rods should have flat spots ground into them wherever a wheel or gear is attached, which can be achieved using a hand file.

* Transition pieces connect to off-the-shelf components using the intended mounting hardware and method. For example, to make a transition piece for a mini servo motor, we could make a clamshell-like printed case that snugly encloses it. Or we could make a mounting plate with holes aligned to the servo's mount holes. We choose the second option because it is consistent with the mounting arrangement intended by the motor's design.

 




