# smiles_to_chemdraw

Converts an Excel SMILES column into an SDF file with 2D molecular coordinates for opening in ChemDraw.

## The problem

Moving a spreadsheet of molecules into a drawing program means importing each SMILES and arranging its structure repeatedly. At an illustrative one minute per molecule, 50 entries take about 50 minutes; this is a workflow estimate, not a measured benchmark.

## What it does

The Python script `smiles_to_chemdraw` reads the first sheet of an Excel workbook (`.xlsx`), parses each nonblank SMILES with RDKit, computes 2D coordinates, and writes all valid molecules to one `.sdf` file. Molecules are named `mol_0`, `mol_1`, etc., using the pandas row index. Open the SDF in ChemDraw yourself; the script does not create `.cdx` or `.cdxml` files or control ChemDraw.

The script reads three settings at the top of the file:

| Variable | Shipped value | Meaning |
| --- | --- | --- |
| `excel_path` | `"1_filtered.xlsx"` | Input Excel workbook |
| `smiles_col` | `"Canonical SMILES"` | Exact column header |
| `sdf_path` | `"molecules_for_chemdraw.sdf"` | Output SDF file |

## Requirements

Python, pandas, RDKit, and openpyxl for `.xlsx` input. No environment file or dependency versions are supplied. ChemDraw is needed to view or edit the exported structures there, but is not needed to generate the SDF.

## Quickstart

Supply your own Excel file; no workbook is included. The block uses the shipped settings. If your filenames or header differ, edit `excel_path`, `smiles_col`, and `sdf_path` at the top of `smiles_to_chemdraw` before the last command.

```bash
git clone https://github.com/madscientistshobby/smiles_to_chemdraw.git
cd smiles_to_chemdraw
conda create -n smiles_to_chemdraw -c conda-forge python=3.10 pandas rdkit openpyxl -y
conda activate smiles_to_chemdraw

# Place 1_filtered.xlsx here with a column named Canonical SMILES.
# Settings in smiles_to_chemdraw:
# excel_path = "1_filtered.xlsx"
# smiles_col = "Canonical SMILES"
# sdf_path = "molecules_for_chemdraw.sdf"
python smiles_to_chemdraw
```

Open `molecules_for_chemdraw.sdf` in ChemDraw and inspect the structures.

## Example

<!-- TODO: add example input + output screenshot -->

## Notes / Limitations

- The script has no `.py` suffix and no command-line options. Run it with `python smiles_to_chemdraw`. Relative paths use the current working directory; the output directory must exist.
- Only the first Excel sheet is read. A missing `smiles_col` raises an error. Blank cells are silently skipped; invalid SMILES are printed and skipped. Other processing errors are not caught.
- Names use the zero-based data-row index, so skipped rows leave gaps. Other Excel columns are not copied into the SDF.
- Existing output is overwritten. The final message does not report molecule or failure counts and can appear even when no valid structures were written.
- Output contains 2D drawing coordinates, not a 3D geometry. The script does not check ChemDraw import compatibility or perform layout inside ChemDraw.

## 한국어

Excel의 SMILES 열을 읽어 2D 좌표가 포함된 SDF 파일로 저장하는 스크립트입니다. `excel_path`, `smiles_col`, `sdf_path`를 수정하고 위 환경에서 `python smiles_to_chemdraw`를 실행한 뒤, 생성된 SDF를 ChemDraw에서 여세요.

<details>
<summary>기존 한국어 주석 원문 (파일 순서대로 발췌)</summary>

`smiles_to_chemdraw`

```text
# ===== 설정 =====
    # row 번호나 다른 컬럼을 이름으로 저장하고 싶으면 여기서 setProp
```

</details>
