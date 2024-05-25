This is a summary of the code analysis conducted by instrumenting the [ActiveOberon parser/code model](https://github.com/rochus-keller/ActiveOberon/).

- The latest Current release of the AOS/Bluebottle system consists of 354 kSLOC in 635 modules/source files.
- There are 735 OBJECT declarations concentrated in 222 modules; therefore the majority of modules (413) has no OBJECT declarations. These are the 11 modules with the most OBJECT declarations: ModuleParser (32), XML (28), WebStd (26), PCB (21), WebAccounts (14), CSS2 (13), XMLComponents (12), AosFATFiles (11), WMWindowManager (10), PCARMRegisters (10), AosTV (10), and AosTexts (10).
- Of the 735 OBJECT declarations, 660 are passive and only 75 are ACTIVE; the latter are concentrated in 56 modules. These are the 6 modules with the most ACTIVE OBJECT declarations: AosTestServer (4), WMTCPTracker (3), TFTPServer (3), EnsoniqSound (3), AosVNCServer (3), and AosTV (3).
- 619 of the 735 OBJECT declarations include one or more procedures; therefore there are 116 OBJECT declarations without procedures.
- Only 178 of the 619 OBJECT declarations with procedures have an EXCLUSIVE block; therefore the far majority of OBJECT declarations doesn't use critical sections.
- Only 91 of the said 178 OBJECTs have public procedures with a critical section; of these 91 OBJECTs, 54 OBJECTs have more public procedures without a critical section than with a critical section. It has to be further analyzed, why these monitors grant access to threads without locking the monitor.
- There are 622 procedures in total which have at least one EXCLUSIVE block.
- 80 procedures have the EXCLUSIVE attribute in a nested block, not on the procedure or module body level; there is no nested block without an EXCLUSIVE attribute; 32 of the 80 procedures are in an ACTIVE module body.
- Only one procedure has more than one EXCLUSIVE block: WMWindowManager.DoubleBufferWindow.Draw.
- There are 419 passive OBJECTs with no EXCLUSIVE block, 135 passive OBJECTs with one or more EXCLUSIVE blocks, 21 ACTIVE OBJECTs with no EXCLUSIVE block, and 41 ACTIVE OBJECTs with one or more EXCLUSIVE blocks.

More observations:
- DEFINITIONs are a specified feature of ActiveOberon, but never used in the code.
- Two syntax errors have a very high probability: unnecessary semicolon after `OBJECT(basetype)`, and a missing semicolon at the last item of a DeclSeq in an ObjectType, usually if no procedures are declared.