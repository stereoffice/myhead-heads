# MyHead head library

1,480 heads from 16 public databases, prepared for MyHead (https://gopeek.app/myhead/). Each database keeps its own licence and must be credited as below. Only databases whose licence allows redistribution are here; MyHead links to the others.

## How it is laid out (v2/)

MyHead does not download whole libraries any more. The analysis of every head was computed once, in advance, with MyHead's own engine:

- `v2/index.json`: the heads (name, database, family, measurement directions, head size when its database publishes one), the families and the databases' credits.
- `v2/feat/reps.bin.gz`: the analysis of one representative head per family (100 families, 1.6 MB). A test starts with these.
- `v2/feat/c000.bin.gz` … `c099.bin.gz`: the analysis of the other heads of each family (22 MB in all). They arrive in the background during the test, most plausible families first, and are kept on the device.
- `v2/ir/c000.bin` …: the head-related impulse responses of each family, raw (48 kHz, 192 taps, 16-bit, both ears per direction). MyHead reads only what it needs with HTTP range requests: one direction per test sound, and the whole head chosen at the end.
- `v2/ctf.bin.gz`: the diffuse-field average of each head (its response averaged over all directions, per ear, 48 points from 50 Hz to 20 kHz, 0.25 dB steps, 60 KB). MyHead removes it when playing a head, so that every head is heard diffuse-field equalised.

Analysis records: 41,600 spectral-slope values in uint8 (0.1 dB steps up to 20 dB, 0.6 dB above), then 800 interaural delays in int16 (0.05 µs steps).

## SONICOM

SONICOM HRTF dataset, Imperial College London (Engel et al. 2023; Poole et al. 2025). 445 heads.

Licence: MIT.

> Creative Commons Attribution-ShareAlike 3.0 Unported License

## ARI

ARI HRTF database, Acoustics Research Institute, Austrian Academy of Sciences. 263 heads.

Licence: CC BY-SA 3.0.

These converted files are shared under the same licence.

> Creative Commons Attribution-ShareAlike 3.0 Unported License

## ARI (loudspeaker array studio)

ARI HRTF database (LAS), Acoustics Research Institute, Austrian Academy of Sciences; mostly the same people as ARI. 160 heads.

Licence: CC BY-SA 3.0.

These converted files are shared under the same licence.

> Creative Commons Attribution-ShareAlike 3.0 Unported License

## HUTUBS

HUTUBS HRTF database, TU Berlin (Brinkmann et al. 2019). 96 heads.

Licence: CC BY 4.0.

> cc-by 4.0 (https://creativecommons.org/licenses/by/4.0/)

## Sound Sphere 2

Sound Sphere 2 HRTF database, Meta Reality Labs (Warnecke et al. 2024). 78 heads.

Licence: CC BY 4.0 (stated in its files).

> CC-BY-4.0

## CIPIC

CIPIC HRTF database, CIPIC Interface Laboratory, UC Davis (Algazi et al. 2001; 2 KEMAR heads included). 45 heads.

Licence: public domain (stated by its authors).

> This is a copy of the original license: The Regents of the University of California hereby grant users permission to reproduce and/or use materials available therein for any purpose- educational, research or commercial. However, each reproduction of any part of the materials must include the copyright notice, if it is present. In addition, as a courtesy, if these materials are used in published re

## 3D3A

3D3A Lab HRTF database, Princeton University (Sridhar et al. 2017). 38 heads.

Licence: CC BY 4.0.

> This work is licensed under the Creative Commons Attribution 4.0 International License. To view a copy of this license, visit http://creativecommons.org/licenses/by/4.0/ or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.

## SADIE II

SADIE II database, University of York (KEMAR and KU100 included). 20 heads.

Licence: Apache 2.0.

> Copyright 2018, University of York, Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0 Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES

> Non-Commercial Licence.1.	This software (â€œSoftwareâ€) is owned by the University of York (the â€œUniversityâ€).2.	The Software is provided to you free of charge subject to the conditions contained in this Licence.3.	You may only use the Software for non-commercial purposes.4.	You may only distribute this Software if you (i) do so without charge or other financial benefit and (ii) include a cop

## SONICOM, simulated

SONICOM HRTF dataset: HRTFs computed from 3D scans (Mesh2HRTF), Imperial College London. 199 heads.

Licence: MIT.

> No license provided, ask the author for permission

## HUTUBS, simulated

HUTUBS HRTF database: HRTFs computed from 3D scans, TU Berlin. 96 heads.

Licence: CC BY 4.0.

> cc-by 4.0 (https://creativecommons.org/licenses/by/4.0/)

## Viking

Viking HRTF dataset: a KEMAR with different pinnae (Spagnol et al. 2019). 21 heads.

Licence: CC BY 4.0.

> Creative Commons Attribution 4.0 International license

## Club Fritz

Club Fritz: dummy heads measured in several labs. 9 heads.

Licence: CC BY-SA 3.0.

These converted files are shared under the same licence.

> Creative Commons Attribution-ShareAlike 3.0 Unported License

## SONICOM KEMAR

SONICOM HRTF dataset: KEMAR variants, Imperial College London. 6 heads.

Licence: MIT.

> Creative Commons Attribution-ShareAlike 3.0 Unported License

## MIT KEMAR

MIT KEMAR (Gardner and Martin 1994). 2 heads.

Licence: no usage restrictions (cite Gardner and Martin).

> This HRTF data is provided without any usage restrictions. It is requested that you cite Gardner and Martin (1995) when using this data for research or commercial applications.

## KEMAR (Aachen)

KEMAR, high-resolution measurement, RWTH Aachen. 1 heads.

Licence: CC BY 4.0.

> Creative Commons Attribution 4.0 (CC BY 4.0)

## FABIAN

FABIAN head and torso simulator, TU Berlin (Brinkmann et al. 2017). 1 heads.

Licence: CC BY 4.0.

> Creative Commons (CC-BY). Visit http://creativecommons.org/licenses/by/4.0/ for licence details.

