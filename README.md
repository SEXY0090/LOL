# Patient Record Search — Demo Only

## Upload structure
Keep these files in the repository root:

- `index.html`
- `verify.html`
- `patients.json`
- `PDFs/` folder

## PDF naming format
Each record's `pdfFile` value must exactly match the PDF filename inside `PDFs/`.

Example format:
`PATIENT FULL NAME IQAMA NUMBER.PDF`

The sample JSON uses fictional demo names and demo identifiers. Replace them only with fictional test data. Do not publish real patient names, Iqama numbers, medical records, or PDFs in a public repository.

## Add a demo PDF
Upload a fictional sample PDF into `PDFs/`, then set that exact filename in the matching record's `pdfFile` field in `patients.json`. Keep the extension and spaces exactly the same.

## Deploy
Import this GitHub repository into Vercel with Framework Preset `Other`, root directory `./`, and no build command. Deploy.

Open `/` for search. Search using `DEMO-1234567890` or `DEMO-9876543210`.

The original PDF download fetches the file from the public GitHub raw URL. The repository and PDF must be publicly accessible for this static demo.
