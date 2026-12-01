# CAM program archive


This directory contains 14 historical NC program exports supplied by Luca Fiumana for the Drake mechanical project. The original filenames and contents are preserved, with separate folders used where the source folders contained identically named files.


## CAM contribution


I carried out the CAM programming for the listed parts independently as part of the mechanical-design work. I have included the NC exports as a record of that contribution; they document the CAM work, without implying that I performed every downstream manufacturing or assembly operation.


## Program groups


| Folder | Included programs | Source naming and comments |
|---|---|---|
| [`rondine-femmina/`](rondine-femmina/) | `femmina_1_sotto.txt`, `femmina_2_sopra.txt`, `prova1.NC.txt`, `snellimento.NC.txt` | Female rotating-dovetail connector programs; the trial and lightening labels are retained from the source names/comments. |
| [`rondine-maschio/`](rondine-maschio/) | `maschio_1_sotto.txt`, `maschio_2_sopra.txt`, `snellimento.NC.txt` | Male rotating-dovetail connector programs. |
| [`supporto-motore/`](supporto-motore/) | `supmot_1_sotto.NC.txt`, `supmot_2_fianco.NC.txt`, `supmot_3_faccia.NC.txt`, `snellimento.NC.txt` | Motor-support machining programs, with the original face/orientation labels. |
| [`attrezzature/`](attrezzature/) | `MORSA_MILLING.NC.txt`, `PIASTRATAGLIO_MILLING.NC.txt`, `TAMPONE_MILLING.NC.txt` | Programs named for the vice, cutting plate and tampone/tooling piece. |


## What the files show


- Program headers contain 2014 timestamps, revision `0.70`, tool-number/diameter comments and operation labels. Some source labels explicitly identify a backup, trial cut or concept program.
- The NC text contains `G54` work-offset codes and both `G90` and `G91` motion modes. No explicit `G20`/`G21` unit-selection command was found in the supplied programs, so units must be established from the original machine setup rather than inferred from the filenames.
- These are exported NC files only. No native CAM project, controller/postprocessor identification, setup sheet, stock definition or fixture-zero drawing was supplied with them.


## Reuse and provenance


The programs are retained as a historical record of the CAM work. Before using any file on a machine, reconcile its controller and postprocessor, units, work offset, tool table, stock, fixture, clearances and feeds/speeds with the intended setup, then simulate and dry-run the operation. The files are not presented as a machine-independent production release.

