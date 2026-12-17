# OPRA, as used by MyHead

`database_v1.jsonl.gz` is OPRA's distributed database (`dist/database_v1.jsonl`), unchanged, only gzipped, so that MyHead (https://gopeek.app/myhead/) can search headphone EQ presets without asking people to load the file themselves. `version.json` gives the OPRA commit it comes from.

OPRA is an open, community-maintained directory of product information and EQ compensation curves that optimize a wide range of headphone models: https://github.com/opra-project/OPRA

Its manufacturer, product and EQ data are licensed under CC BY-SA 4.0 (`LICENSE.md`); it includes data from other projects listed in `THIRD_PARTY_LICENSES.md`. This copy is shared under the same terms. In MyHead each preset names its creator and is marked as distributed by OPRA.

`myhead-targets.json` is MyHead's own addition: for the AutoEq presets of OPRA that were measured on another ear simulator (B&K 5128 or 4620, or HypetheSonics' rigs), the target curve AutoEq used, found from AutoEq's published results and settings (https://github.com/jaakkopasanen/AutoEq, MIT licence). MyHead plays heads diffuse-field equalised, so it converts each preset from its target (most often Harman's) to the diffuse field, and says so next to the preset's credit.
