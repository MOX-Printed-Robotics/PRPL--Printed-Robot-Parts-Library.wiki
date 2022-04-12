# M3Z Design Specs, Approach, and Layout
## Desigh Specs: A printable build system that is both expansive and accessible.

* **Expansive:** M3Z can truly be used to _build anything._ Standardized, general purpose structural pieces form the skeleton of a build, and customized brackets, mounting plates, and other transition pieces make it easy to incorporate off-the-shelf components into a build.

* **Accessible:** Anyone around the world can contribute to, customize, and share the M3Z part library. Printable part files are shared freely, and editable part files are shared in formats accessible to free, open-source software.

## Approach: design guidelines used to meet specs

* Embrace both the capabilities and constraints of 3D printing technology. Parts should be highly printable. The strength and dimensional precision requirements placed on a part should not exceed the capability of common 3D printers and printed materials.

* The set of structural pieces should be parsimonious: Each piece should be simple and versatile, and there should be only a very limited number of them. It may be tempting to design bespoke structural parts for particular use cases, but it is preferable to use simple, versatile parts for the sake of re-usability and to ensure accessibility of the part system as a whole, even if it is less efficient or elegant to do so.

* Off-the-shelf components should be used in lieu of 3D-printed components whenever it is economical to do so.The classic example is the 3D-printed omnidirectional wheel. One could in theory 3D-print and assemble an omnidirectional wheel, but commercially available ones are so cheap and perform so much better than printed wheels that there is no compelling reason to design printable ones. Rather, if necessary a printed transition piece should be designed to bridge between this off-the-shelf component and M3Z structural pieces. 

* Transition pieces should connect to off-the-shelf components using the intended mounting hardware and method. For example, to make a transition piece for a mini servo motor, we could make a clamshell-like printed case that snugly encloses it. Or we could make a mounting plate with holes aligned to the servo's mount holes. The second option is preferable not because it performs better but because it is simpler and more robust.

## Layout: specific design choices that define the system

* Structural pieces have 3mm holes laid out on a 10mm grid. These holes are used for through-bolt joining with standard M3 machine screws, and as bushings for 3mm round rods. 

* Structural pieces have two primary morphologies

 




