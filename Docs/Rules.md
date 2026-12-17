# Component Library Architecture Rules
----------------------------------------------------------------------------------------------------------
1. Altium Library System
   - The library must be built strictly as a Database Library system (DbLib).
   - Version control is managed via Git; parameters are stored in an Excel (.xlsx) file.
----------------------------------------------------------------------------------------------------------
2. IPC-7351 Standard Compliance (Zero Orientation)
   2.1. SMD 2-Pin Components: Oriented horizontally. PIN 1 is on the LEFT, PIN 2 is on the RIGHT.
   2.2. SMD Diodes & LEDs: Oriented horizontally. PIN 1 (LEFT) = Cathode, PIN 2 (RIGHT) = Anode. 
        - Schematic equivalence: C --|<|-- A
        - Silkscreen marker: Cathode bar must be drawn on the left side (e.g., ||____|).
   2.3. Polarized 2-Pin Components (Capacitors): PIN 1 = Plus (+), PIN 2 = Minus (-).
   2.4. Component Origin: For ALL components (symmetrical and asymmetrical), 
        the CAD reference origin (X:0,Y:0) must be placed precisely at the geometric center
        of the physical component body (Pick-and-Place target).

   2.5. Three density levels are recommended for discrete SMD components
        Density Level A [Most]    : Low density     (Adapted for hand soldering)
        Density Level B [Nominal] : Medium density
        Density Level C [Least]   : High density    (Not recommended for manual assembly, automated assembly preferred)
----------------------------------------------------------------------------------------------------------
3. Case Coding System for THT Capacitors
   - Units: Millimeters (mm)
   - Mandatory designator format for Pitch: Always include a decimal point (e.g., P5.0, P15.0).
   - Valid Prefixes: D (Diameter), L (Length), T (Thickness), H (Height), P (Pitch).

   - [Cylindrical (Electrolytic)] -> Format: D[xx]H[xx]P[x.x]
     Example: D10H16P5.0
   - [Prismatic (Film)]          -> Format: L[xx]T[xx]H[xx]P[xx.x]
     Example: L20T10H10P15.0
   - [Disc (Ceramic)]            -> Format: D[xx]T[xx]P[xx.x]
     Example: D20T4P15.0
----------------------------------------------------------------------------------------------------------
