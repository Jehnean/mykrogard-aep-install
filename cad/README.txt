Mykrogard Shed - Southwest (SW) Corner Siding + 8.5/12 Roof 3D CAD Package
==========================================================================

ROOF PITCH: 8.5/12 (35.31 deg from horizontal; 54.69 deg eave bend; 109.38 deg ridge angle)

FILES:
1. sw_corner_assembly.step  - 1:1 ISO 10303-21 AP214 3D CAD (98 named manifold solids, mm)
                              Open in Fusion 360, FreeCAD, Onshape, Shapr3D, or SolidWorks.
                              Toggle Step01_* through Step12_* bodies in the model tree to walk
                              through the exact siding + 8.5/12 pitched roof build sequence.
2. sw_corner_assembly.obj   - 1:1 Color-coded 3D CAD (inches) paired with sw_corner_assembly.mtl.
   sw_corner_assembly.mtl     Double-click or press Spacebar in macOS Finder (Quick Look / Preview).

COORDINATE SYSTEM (Standing outside facing SW corner):
  +X = East  (South wall: STARTS left-to-right here, running toward 6' French doors)
  +Y = North (West wall:  ENDS left-to-right here, arriving from NW corner & 4' window)
  +Z = Up    (0" base flashing line to 96" eave height)

WALL BUILDUP (Concrete to Outer Rib Face):
  - Concrete wall outer faces:      X=0" (West), Y=0" (South)
  - 2" Continuous rigid insulation: out to -2.0"
  - Longboard Hitch clips:          anchored to concrete, bridging 0" to -2.0"
  - 1" Galvalume hat channels +
    nested 3/4" Longboard girts:    5 horizontal rows @ Z = 3.5", 25.5", 47.5", 69.5", 91.5"
                                    (outer steel attachment plane at -3.0"; shifts to -3.75"
                                    if 3/4" girts stack outside 1" vertical hat channels)
  - Vertical corner backing girt:   16ga steel angle @ (-3.0", -3.0") full height Z=0" to 96"
  - 18" AEP Design Span hp panels:  back pan @ -3.08", 1-3/4" ribs project to -4.83"
  - OC111 outside corner apex:      @ (-4.94", -4.94"), overlapping ZC219 on both walls

STEP-BY-STEP SOLID SEQUENCE (Matches Model Tree):
  Step01: Structural poured concrete SW corner (8" thick walls)
  Step02: 2" exterior insulation wrapped around corner + Longboard Hitch clips
  Step03: 1" hat channels + 3/4" Longboard metal girts (<=24" O.C.) + vertical corner steel backing
  Step04: 3" perforated rainscreen vent/bug base strip (closes 2" insul + 1" hat gap at Z=0")
  Step05: DF030 base flashing (Invoice L2: 4" x 1-3/4" x 1/2"@45 x 3/8" O.H.), mitered at SW corner
          Fasten 4" back leg to bottom steel girt @ 12" O.C. w/ #10-16 x 1" SD pancake screws
  Step06: South Wall Starting Panel #1 (install LEFT TO RIGHT from SW corner!)
          Rip left female rib off so flat pan starts flush at SW corner girt (X=-2.95")
          Float panel bottom 1/4" above DF030 shelf (Z=0.25"); pin TOP flat pan to Z=91.5" girt
  Step07: Design Span hp 18ga concealed clips hooked over Panel #1 right male rib (X=11.0")
          One clip at EVERY horizontal girt (bottom clip @ Z=4.0" <= 8" max; spacing 22" <= 24" max)
          Fasten 2x #10-16 x 1" SD pancake screws per clip (ASC Fastener #5, min 3/16" projection)
  Step08: Snap South Panel #2 (18" net) over Panel #1 male leg + clips WORKING BOTTOM TO TOP ONLY
          Continue east toward French doors; finish West Wall ending panel ripped flat at SW corner
  Step09: Continuous 3/16" x 7/8" butyl tape + 2x vertical ZC219 Z-closures (Invoice L3)
          Screw through butyl + panel flat into vertical corner steel girt @ 12" O.C. (#10-16 SD)
  Step10: Cap corner with OC111 Outside Corner (Invoice L5: 1/2" x 4" x 4" x 1/2")
          Rivet OC111 to both ZC219 outer flanges @ 12" O.C. w/ 1/8" painted aluminum or marine-coated rivets
          (CRITICAL per AEP TB #17 p. 23: DO NOT use stainless steel fasteners/rivets in ZINCALUME steel
          in Orcas Island coastal air, and NEVER use graphite pencils - mark only with Sharpie ink!)
          Install South Wall-to-Eave Box Receiver (1-7/8" open U-channel) or DS-07 Waterfall Transition
  Step11: 8.5/12 Pitched Roof Deck + E41 Pitched Eave Drip (54.7 deg bend) + 18" Roof Panels + Roof Clips
  Step12: 8.5/12 West Gable Roof Rake Stack (AEP Detail DS-10):
          TC209 Cleat (L7) + PR138 Receiver (L8) + AT004 Angle Trim (L4) + RT175 Gable Trim (L6)

NOTE ON AT004 vs AT005:
  - AEP rep's email p.10 showed AT005 (2" batten variant), while standard Design Span hp is AT004 (1-3/4").
  - NW Metal Shop caught this and built Invoice L4 to 1-1/2" x 1-3/4" x 1/2" (exact AT004 spec).
  - Per AEP Detail DS-10, AT004 is for ROOF GABLES (with RT175 + TC209 + PR138), NOT the SW wall corner.
