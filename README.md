# Awesome Civil Engineering Bangladesh / বাংলাদেশের সিভিল ইঞ্জিনিয়ারিং রিসোর্স

A small, honest list for civil engineering students in Bangladesh: free tools, open-source code, and Bangladesh-specific tools. Contributions welcome via pull request (one link per PR, with a one-line reason).

> **Link policy:** only links the maintainer has opened and checked are listed under "Verified". Items under "Names to look up" are real organisations or documents, but their web addresses were **not** verified when this list was made, so search for the official site yourself. Open an issue if something is broken.

## Bangladesh-specific open tools (made by this author, MIT)
All at https://github.com/Heijahid (live pages at https://heijahid.github.io/).
- **bnbc-seismic-calculator**: BNBC 2020 equivalent static seismic base shear (unofficial)
- **bnbc-quick-lookup**: seismic zone coefficient by town, basic wind speed, live loads, load combinations (unofficial)
- **bnbc-2020-data**: BNBC 2020 tables as JSON
- **bd-land-calculator**: শতাংশ / কাঠা / বিঘা / acre conversion
- **bangla-calendar**: Bangladesh Bangla calendar converter
- **rebar-weight-calculator**, **construction-quantity-estimator**, **section-properties**, **rainfall-idf**, **beam-analyzer**, **truss-analyzer**, **rc-beam-checker**

## Names to look up (addresses not verified here)
- **BNBC 2020** (Bangladesh National Building Code): get the gazette from an official source; always design from the official text, not from third-party tables
- **BUET** Department of Civil Engineering, **HBRI** (Housing and Building Research Institute), **RHD** (Roads and Highways Department), **LGED** (Local Government Engineering Department), **BMD** (Bangladesh Meteorological Department)

## Verified
- Bangladesh Water Development Board (BWDB): https://www.bwdb.gov.bd/

## Open-source engineering software on GitHub (repositories seen in the research for this list)
| Area | Repository | What it is |
|---|---|---|
| Earthquake / FEA | [OpenSees/OpenSees](https://github.com/OpenSees/OpenSees) | Open System for Earthquake Engineering Simulation (C++) |
| Structural FEA | [JWock82/Pynite](https://github.com/JWock82/Pynite) | 3D structural finite element library for Python |
| Structural FEA | [xcfem/xc](https://github.com/xcfem/xc) | FEA package for civil engineering structures |
| Structural analysis | [BrianChevalier/StructPy](https://github.com/BrianChevalier/StructPy) | Direct stiffness method in Python |
| Calculations | [Blueprints-org/blueprints](https://github.com/Blueprints-org/blueprints) | Python civil engineering calculations (Eurocode-oriented) |
| Calculations | [fib-international/structuralcodes](https://github.com/fib-international/structuralcodes) | Structural code calculations in Python |
| RC sections | [robbievanleeuwen/concrete-properties](https://github.com/robbievanleeuwen/concrete-properties) | Section properties of reinforced concrete sections |
| Drawing review | [serhanapak/pafta_araci](https://github.com/serhanapak/pafta_araci) | Structural CAD Analyzer checks geometry in structural DXF and DWG plans. Includes generated practice drawings. No BNBC compliance assessment. |
| Geotechnics | [snakesonabrain/groundhog](https://github.com/snakesonabrain/groundhog) | Geotechnical functions in Python |
| Web structural analysis | [madil4/awatif](https://github.com/madil4/awatif) | Browser-based structural analysis |
| Lists | [QuantumNovice/awesome-civil-engineering](https://github.com/QuantumNovice/awesome-civil-engineering) | Curated civil engineering software list |
| Lists | [osama-ata/Awesome-AECO](https://github.com/osama-ata/Awesome-AECO) | Architecture, engineering, construction resources |
| Lists | [FrancescaBurali/awesome-geotechnics](https://github.com/FrancescaBurali/awesome-geotechnics) | Geotechnical resources |

Note: stars measure popularity, not quality. Most of these follow Eurocode or US codes, not BNBC.

## Free software to know (names only)
EPANET (water distribution), QGIS (GIS), SageMath, Scilab, Julia, IfcOpenShell (BIM), Speckle. Look up each official site.

## Study tips for BUET CE students
- Re-derive every formula once by hand; use tools above only to **check** answers
- Keep one small script or spreadsheet per course topic; publish the good ones

## Contributing
Open a pull request adding **one** item with its link, and say how you checked it.

## License
MIT
