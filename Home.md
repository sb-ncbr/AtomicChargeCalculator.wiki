<div align="center">
  <br>
  <br>
  <a href="https://github.com/MergunFrimen/AtomicChargeCalculator2"><img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/acc2_logo.png" alt="ACC2 logo" width="225"></a>
  <br>
  <br>
</div>

# Overview

Atomic Charge Calculator II (ACC II) is a web application providing a user interface for the com-
putation of partial atomic charges. The application consists of three pages – main introductory one,
computation setup, and visualization of the results.

# Main page

The main page offers a possibility to upload your own structure (in one of the supported formats: SDF,
PDB, Mol2, and mmCIF).

Clicking on `Compute charges` button will automatically select the most appropriate method,
executes the computation and redirects to the Results page. `Setup computation` can be used for
manually selecting the method and parameters.

<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/upload_structure.png" alt="" height="70%" />

## Input files notes
A size of input file is limited to 10 MB.
Input file can be zipped.
- **PDB, mmCIF**: When file contains multiple models, only the first one is used for computation. All
atoms (including HETATM) atoms are considered.
- **SDF**: Both MOL V2000 and V3000 are supported.

## How to set input charge values
Formal charges, if present, are read from an input file as well. Their sum is used as a total molecular
charge, which is used by some methods (ABEEM, EEM, EQeq, Eqeq+C, QEq, SFKEEM, SMP/QEq,
TSEF).

Specification of input formal charges differs among supported file formats, ACC II reads the following:

- **SDF**: `M CHG` lines for MOL V2000; for MOL V3000 the charge is read from `CHG` property of `ATOM` records. See the [documentation](https://www.daylight.com/meetings/mug05/Kappler/ctfile.pdf) of the format.

- **PDB\***: Columns 79-80 of the [`ATOM`](https://www.wwpdb.org/documentation/file-format-content/format33/sect9.html#ATOM) record.

- **mmCIF\***: [`_atom_site.pdbx_formal_charge`](https://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Items/_atom_site.pdbx_formal_charge.html) record; or [`_chem_comp.pdbx_formal_charge`](https://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Items/_chem_comp.pdbx_formal_charge.html) record in
case of chemical components.

- **Mol2**: Not supported.

**\*** Read using the [GEMMI](https://gemmi.readthedocs.io/en/latest/) library.

# Computation settings

Based on the molecules provided (in all files), methods and parameters that are suitable for all struc-
tures are displayed. The parameter set is suitable for a given input if it covers all the atomic types
contained in input files. A method is suitable if it has at least one suitable set of parameters; or uses no parameters. Additionally, some methods (namely ABEEM, DelRe, DENR, KCM, MGC) might be
omitted if the input contains at least one big molecule, i.e., having over 20,000 atoms.

Automatic selection works in a same manner. After initial filtering described above, 3D methods
are preferred over the 2D ones. When input contains protein structures, parameters for proteins are
used (this is the case for EEM having the most parameters to choose from).

<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/computation_settings.png" alt="" height="70%" />

All the methods and parameters have direct links to the original publications. The theoretical
background of the methods is summarized in the standalone [PDF document](https://acc2.ncbr.muni.cz/static/methods.pdf). For easy identification, the
name of the parameters used in a publication is enclosed in the brackets.

# Results

The final page features the visualization of the charges and the possibility to download calculated
charges. At the top, it states which method and parameters were used (useful when the automatic
selection was used).

When multiple structures were provided, the user can switch between those using the select box.

<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/computation_results.png" alt="" height="70%" />


## Visualization modes
ACC II features fast Molstar viewer to visualize calculated charges. There are three standard modes
the user can select – Balls and sticks, Cartoon, and Surface – see example (1F16):

<br>

<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/1F16_bas.png" alt="" width="33%" />
<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/1F16_cartoon.png" alt="" width="33%" />
<img src="https://github.com/MergunFrimen/AtomicChargeCalculator2/blob/a0dc907ed85d91e2e2eecf0badaa9b33efe3b856/resources/github-images/1F16_surface.png" alt="" width="33%" />

<br>
<br>

Default is determined from the structure itself. Note that to visualize mmCIF files, they must
contain `_atom_sites category` (chemical components won’t work).

## Coloring options
Atoms are colored by charges by default – red for negative and blue for positive charges. When
relative coloring is selected, the range for the colors is adjusted automatically based on the largest
absolute value of a charge computed **TODO**. To have comparable colors between different structures, absolute
coloring should be used instead.

In cartoon mode, the color of individual residue is determined according to the sum of charges of
all the comprised atoms. In surface mode, the point on the surface of the molecule is colored according
to the nearest atom. Alternatively, coloring by charges can be disabled – colors are selected based on
the elements.

## Downloading data
The charges are available in four formats – plain text, Mol2, PQR, and mmCIF. Plain text and mmCIF are present for all the
inputs, PQR when input contains structures with chain specification (most likely protein) and Mol2
otherwise (small molecules).

# Browser compatibility

| OS         | Version | Chrome | Firefox | Edge | Safari |
| ---------- | ------- | ------ | ------- | ---- | ------ |
| Linux      | TODO    | TODO   | TODO    | TODO | TODO   |
| Windows 10 | TODO    | TODO   | TODO    | TODO | TODO   |
| macOS      | TODO    | TODO   | TODO    | TODO | TODO   |

# Bug reporting

If you encounter an error, please send a report to krab1k@mail.muni.cz or open a [GitHub issue](https://github.com/sb-ncbr/AtomicChargeCalculator2/issues). Thank you!