This guide will help you design a neighbor, an add-on board for GreatFET.

# Use the Template

The easiest way to get started is to copy neighbor-template from the repository and use KiCad to edit the design.  The template is a four layer PCB, so you may want to delete the inner two layers under Layer Setup to make a two layer neighbor.

#  Required Elements

Every neighbor should connect to both of the two 2x20 pin headers (J1 and J2) on GreatFET.  You can use female stackable headers mounted on the top of your neighbor, or you can use male headers mounted on the bottom if you do not want your neighbor to be stackable.  For mechanical stability, use 2x20 headers (not headers with fewer pins) even if you don't need to use very many pins.  (TODO: stackable header component recommendations)

You may power your neighbor from the 3.3 V supply (VCC) provided by the GreatFET, but you may only draw 100 mA (TODO: determine exact specification, but it should be at least this much) from this supply.  If you need more current or a different voltage, use VBUS (the 5 V power supply from the USB host) and implement your own voltage regulation.

# Bonus Row

The bonus row of pins (J7) is not required.  Design your neighbor without the bonus row if you can.  However, you may wish to keep J7 as an unpopulated header anyway (see Orientation below).

# Orientation

It is possible for a user to plug in a neighbor rotated 180 degrees.  This could be very bad!  In order to discourage such accidents, give the user visual cues that indicate the correct orientation.

The most obvious visual cue is the PCB shape.  Use the template to match the shape of the GreatFET.  If you need a different shape, try to maintain aspects of the GreatFET shape, especially the curved west edge, to help the user recognize the orientation.  Alternatively you could indicate the curves with markings on the silkscreen layer of your neighbor.

Another cue is the position of the mounting holes.  The west mounting holes are closer together than the east mounting holes.  Your neighbor should have all four mounting holes if possible.  Be careful not to place components or route traces through the keep-out area around each mounting hole.

A third cue is the bonus row (J7).  Even if you don't need the bonus row, keep J7 as an unpopulated header if you can.  This makes the orientation easy to see, and it also allows the user to install a stackable header in J7 if desired.

Last, orient any major text in the same way as the title text on GreatFET.

# Making Your Neighbor Extra-neighborly

An extra-neighborly header is stackable and allows the user maximum flexibility and hackability.  Even if you haven't thought of an application that would require stacking of your neighbor with other neighbors, install stackable headers if you can.

Unfortunately not all neighbors will be electrically compatible with each other even if they fit together mechanically, but there are some things you can do to maximize compatibility.

If you have an option to use I2C as the primary interface to your neighbor, use it and configure your neighbor with an I2C address that is unused by other neighbors.  [Register](../I2C-Registry) your I2C address on this wiki.  If you can provide solderable jumpers or some other means for a user to reconfigure the I2C address on your neighbor, do so.  This could allow a user to solve unforeseen conflicts or to use multiple copies of your neighbor simultaneously.

If your neighbor uses SPI as its primary interface, consider ways to avoid conflicts with your chip select pin.  One way would be to use an I2C I/O expander for your chip select.  This can be an especially good option if you have other uses for an I/O expander.  If you need to use a GPIO pin for your chip select, add solderable jumpers or some other means for the user to change the chip select pin assignment in the event of a conflict.  Register your chip select pin on this wiki.  (TODO: We could use some pin recommendations.)

# Mechanical Specifications

Headers J1 and J2 each have two rows of 20 pins with 0.1 inch pin pitch and row pitch.  J1 and J2 are parallel with centers 1.8 inches apart from each other.  They extend along the north (J2) and south (J1) edges of the board.  The bonus row (J7) is adjacent to J2 with pins 0.1 inch from J2's first row of pins.  Pin one is in the southwest corner of each header.

The west mounting holes are 1.6 inches apart while the east mounting holes are 1.8 inches apart.  The holes should be drilled to a diameter of 0.126 inches.  The east mounting holes are in line with the center lines of J1 and J2 and are 1.2 inches from the center of J1 and J2.  The west mounting holes are similarly positioned but are each offset by 0.1 inches making them 0.2 inches closer together.  The mounting holes have a keep-out area with a radius of 0.12 inches.

The north and south PCB edges are straight and are 2.1 inches apart.  The west and east edges are curved and are approximately 2.7 inches apart.  The radius of curvature is 4 inches.  The west edge is convex.  The east edge is concave.  The four corners are rounded with a radius of 0.15 inches.