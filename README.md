# excel2ged

<!--PAGES_LINK_BANNER-->
> 🌐 **Live page:** [https://socrtwo.github.io/excel2ged/](https://socrtwo.github.io/excel2ged/)  
> 📦 **Releases:** [github.com/socrtwo/excel2ged/releases](https://github.com/socrtwo/excel2ged/releases)
<!--/PAGES_LINK_BANNER-->

Excel2GED is an Excel spreadsheet with a VBA macro that converts genealogy data
into a GEDCOM-formatted text file (`.ged`). Enter individuals, families, BMD
(birth/marriage/death) data, source notes, and photo links in the spreadsheet,
click **Export to GEDCOM**, and import the resulting `.ged` file into the
genealogy program of your choice with family relationships already defined.

Output has been validated to conform to **GEDCOM 5.5.1** using the
[Chronoplex GEDCOM Validator](https://chronoplexsoftware.com/gedcomvalidator)
and ShowMeGEDCOM from [familienbande-genealogie.de](http://www.familienbande-genealogie.de).

## Features (version 3)

- Multiple marriages and adopted children are handled correctly.
- Same-sex marriages/partnerships and children are accommodated.
- Photo file links per individual (column O of the `Individuals` tab).
- Sample family data included on the `SampleFams1` tab.
- See the `ReleaseNotes` worksheet inside the workbook for full details.

## Getting started

1. Download the files in this repo (or a release) and save them to
   `C:\Excel2GED` — or adjust the photo paths in column O of the
   `Individuals` tab to match your folder.
2. Open `Excel2GED3.20.1.15.xlsm` and enable macros.
3. Set the output destination for the generated GEDCOM file in cell `G1`
   (the folder must already exist).
4. Click **Export** / **Export to GEDCOM**.
5. Import the `.ged` file into your genealogy program and verify the data.

Detailed instructions live in `Readme_Excel2GED_v3.txt` and on the workbook's
`Help` tab. If you need it, the spreadsheet protection password is `x2g`.

## Files in this repo

| File | Purpose |
|---|---|
| `Excel2GED3.20.1.15.xlsm` | The macro-enabled workbook (the tool itself) |
| `Excel2GED3.20.1.15.docx` | Documentation |
| `Excel2GED3.20.1.15a.ged` | Sample GEDCOM output |
| `Excel2GED3.23.11.11.zip` | Newer packaged version |
| `Readme_Excel2GED_v3.txt` | Getting-started instructions |
| `Release Notes for Excel2GED_v3.txt` | Release notes |
| `*.jpg` | Sample photos referenced by the sample family data |

## History

Excel2GED 1.0 was first commissioned in 2008 by Paul D. Pruitt. Others have
volunteered development effort since then.

New versions are also published on SourceForge:

- https://sourceforge.net/projects/excel2ged/
- https://sourceforge.net/projects/excel2ged/files/

## License

[MIT](LICENSE)
