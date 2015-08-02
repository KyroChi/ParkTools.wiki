One of the core features of ParkTools is the ability to create complex rails in mere seconds, with a whole range of customization options. This tool currently supports flat bars of any length.

### Parameters:

#### Rail: Type
Rail: Type specifies the type of rail that you want to create. ParkTools currently supports two types of rails; `Bar` and `Tube`.
* Bar: This is a standard bar rail, this is defined by a width and thickness and is extruded along the rail's length
* Tube: This is a standard circular rail, defined by a width, this type of rail ignores thickness and is extruded along the rail's length

#### Rail: Length
Rail: Length specifies the length of the rail being created, this parameter is in feet, not inches (i.e. 3 = 3')

#### Rail: Width
Rail: Width specifies the width of the grindable surface, for bar rails this will be how wide the steel is, for tube and handrails this is the diameter of the circle surface. This parameter is in inches, not feet (i.e. 3 = 3")

#### Rail: Thickness
Rail: Thickness specifies the thickness of the rail's sliding surface. This parameter will be ignored by tube rails. This parameter is in inches, not feet (i.e. 3 = 3")

#### Rail: Overhang
Rail: Overhang defines how much space is between the endcap supports and the endcap of the sliding surface. This parameter is in inches, not feet (i.e. 3 = 3")

#### Rail: Color
Rail: Color has not been implemented and can therefore be ignored
#### Support: Diameter
Support: Diameter specifies the length of one side of a support, make sure that this is a smaller number than `Rail: Width`. This parameter is in inches, not feet (i.e. 3 = 3")

#### Support: Height
Support: Height specifies the distance between the ground and the bottom of the rail surface. This parameter is in feet, not inches (i.e. 3 = 3')

#### Support: Feet Width
Support: Feet Width has not been implemented and can therefore be ignored

#### Support: Density
Support: Density tells ParkTools how many supports to put in-between the end supports of the rails. if this is set to 0 the rail will have 2 supports, and every number adds a support that is evenly distributed throughout the length of the rail.

#### Support: Color
Support: Color has not been implemented and can therefore be ignored

#### Skirting: Distance From Snow
Skirting: Distance From specifies the distance between the ground and the bottom of the skirting. This parameter is in inches, not feet (i.e. 3 = 3")

#### Skirting: Width
Skirting: Width determines the thickness of the rail skirting. This parameter is in inches, not feet (i.e. 3 = 3")

#### Skirting: Color
Skirting: Color has not been implemented and can therefore be ignored