# MedAssistAI 🩺

**AI-powered medical laboratory report organizer and educational explainer**

MedAssistAI is a Python + Streamlit student project that turns uploaded lab-report images and PDFs into structured test results using Google Gemini, saves them to SQLite, and helps users explore their report history with interactive charts and simple AI-generated explanations.

> **Medical disclaimer:** This project is for educational use only. It is not a medical device, diagnostic service, or substitute for professional clinical advice. AI-extracted values must be checked against the source report.

## What it does

- **Multimodal extraction:** Gemini reads JPG/PNG images and the first page of PDF reports, returning test names, values, units, reference ranges, and visible report metadata.
- **Report categorization:** CBC, Blood Sugar, Lipid Profile, Liver Function Test, Kidney Function Test, Thyroid Profile, and Other are inferred from extracted test names; coverage and quality vary by lab and layout.
- **Result status:** Numeric values are compared with extracted reference ranges and labeled Normal, Low, High, or Unknown.
- **Account and report history:** Signup/login, saved reports, CSV export, and report deletion.
- **Dashboard:** Report counts, status breakdowns, and trends for repeated lab tests.
- **AI Insights:** Educational summaries and general guidance in English or Urdu, plus optional Urdu dietary suggestions.
- **Settings:** Update profile/password and export report data as CSV or JSON.
- **Optional Google Sheets:** Syncs limited user-account metadata when configured; does not sync passwords.

## How it works

```mermaid
flowchart TD
  A[Upload image or PDF] --> B[Gemini Vision extraction]
  B --> C[Validate and normalize extracted rows]
  C --> D[SQLite report history]
  D --> E[Reports and CSV export]
  D --> F[Dashboard and trends]
  D --> G[English or Urdu AI Insights]
```

## How to use it

1. Create an account in the app, or log in with an existing one.
2. Go to Upload and choose a lab-report image (JPG/PNG) or a PDF. Only the first page of a PDF is read.
3. Check the extracted values against your original report. Do not rely on them without checking.
4. Open Reports to see a single report, or Dashboard to see trends for a repeated test over time.
5. Open AI Insights for an educational explanation in English or Urdu.

## Tips for a clearer upload

- Use a clear, straight photo or scan with all test names, values, units and reference ranges visible.
- Avoid glare, shadows and cropped edges, as they can cause values to be misread.
- JPG/PNG images are read in full; for a PDF, only the first page is read.
- Always check the extracted values against your original report.

## Before you trust a result

- Compare the extracted values, units and reference ranges with the original report.
- Only the first page of a PDF is read.
- Normal, Low and High are a simple guide, not a medical judgement.
- Use synthetic or de-identified reports, and never commit private reports or API keys.

## If extraction looks wrong

- Check the photo or scan is clear, straight and not cropped, with no glare or shadows.
- For a PDF, remember only the first page is read.
- Compare every extracted value, unit and reference range with the original report before using it.
- If extraction fails, check that a valid Gemini API key is set and that the model/quota is available.

## Supported report types

- CBC
- Blood Sugar
- Lipid Profile
- Liver Function Test
- Kidney Function Test
- Thyroid Profile
- Other

Coverage and quality vary by lab and layout.

## Report status labels

- Numeric values are compared with the reference ranges extracted from the report.
- Each value is labelled Normal, Low, High or Unknown.
- These labels are a simple guide, not a medical judgement. Always check the extracted values against the original report.

## Exporting your data

- Saved reports can be exported as CSV.
- Report data can also be exported as CSV or JSON from Settings.
- A saved report can be deleted from your history when you no longer need it.

## Languages

- AI Insights explanations are available in English or Urdu.
- Optional Urdu dietary suggestions are also available.
- These explanations are educational only and are not a substitute for professional clinical advice.

## Privacy notes

- Use synthetic or de-identified lab reports when testing the app.
- Never commit private reports or API keys to the repository.
- Optional Google Sheets sync, when configured, syncs limited user-account metadata and does not sync passwords.
- A saved report can be deleted from your history when you no longer need it.

## Project structure

```
MedAssist-AI/
├── .devcontainer/
├── LICENSE
├── .gitignore
├── README.md
└── MedAssistAI/
    ├── app.py
    ├── requirements.txt
    ├── theme.py
    ├── test_user.py
    ├── test_google_sheet.py
    ├── ai/
    ├── auth/
    ├── database/
    ├── ocr/
    ├── pages/
    ├── uploads/
    └── views/
```

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | Streamlit, custom CSS |
| AI | Google Gemini (`google-genai`), Pydantic |
| Database & auth | SQLite, bcrypt |
| Data & charts | Pandas, Plotly |
| PDF processing | PyMuPDF (first page) |
| Optional integration | Google Sheets (`gspread`, Google Auth) |

## Quick start

The runnable app is in the **`MedAssistAI/`** directory.

```bash
git clone https://github.com/Usmanshakir7/MedAssist-AI.git
cd MedAssist-AI/MedAssistAI
python -m venv .venv
```

Activate the environment on Windows with `.venv\Scripts\activate` or on macOS/Linux with `source .venv/bin/activate`, then install dependencies:

```bash
python -m pip install -r requirements.txt
```

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). Set `GEMINI_API_KEY` in a local `.env` file in the `MedAssistAI/` folder:

```dotenv
GEMINI_API_KEY=replace_with_your_key
# Optional: use a supported model available to your account
# GEMINI_MODEL=your_model_id
```

Run the app:

```bash
streamlit run app.py
```

**Do not commit** `.env`, `.streamlit/secrets.toml`, service-account files, SQLite databases, or uploaded reports containing private health information.

## Current limitations

- **Student prototype:** extraction is not validated for clinical use and may misread values or reference intervals.
- **PDFs:** only the first page is processed by the active Gemini extractor.
- **Review:** results are saved automatically after extraction; a required edit/verification step is a planned enhancement.
- **Reference ranges:** simplified Normal/Low/High logic cannot replace age-, sex-, or clinical-context interpretation.
- **Privacy:** report content is sent to the configured Gemini API; use synthetic or de-identified reports during development.
- **API access:** requires a valid Gemini key and an available model/quota for the account.

## Project roadmap

- Improve extraction validation across different CBC layouts.
- Add a user-confirmation step before storing results.
- Handle multi-page PDFs.
- Improve clinical-context and reference-interval safeguards.
- Strengthen privacy and security.
- Expand evaluation to other lab report types.

---

**Developed by [Usman Shakir](https://github.com/Usmanshakir7)**

## Known limitations

- Only the first page of a PDF report is processed.
- Extraction quality can vary with image clarity, report layout, and lab format, so extracted values should be checked against the original report.
- Report categories and Normal, Low, and High labels are simple guides based on extracted names and reference ranges; they are not a clinical interpretation.
- This is an educational student prototype and has not been clinically validated.

## Reporting an issue

- Describe the steps that led to the problem and what you expected to happen.
- Include the file type you uploaded (JPG, PNG, or PDF) and any error message shown.
- Do not share private lab reports, personal health information, API keys, or passwords.
- If possible, test again with a synthetic or de-identified report before reporting.

## What this project is not

- It is not a replacement for a doctor, a laboratory, or professional medical advice.
- It does not diagnose any condition, prescribe treatment, or decide whether a result is safe.
- It is a student learning project for organising reports and understanding them in simple words.
- If a value looks worrying, or you feel unwell, please consult a qualified clinician.

## Comparing reports over time

When you compare two lab reports, check that the test names and units match before comparing the numbers. A value can look different only because the unit changed. Also note the report dates, so older and newer results are not mixed up.

If a change looks large or confusing, discuss it with a qualified healthcare professional instead of relying only on the app's educational explanation.

## Reading reference ranges

A result should be read with the reference range printed on the same lab report. Reference ranges can differ between laboratories, and they may also vary by age, sex, and testing method, so a range from another report or website may not apply.

MedAssistAI shows extracted values for educational understanding only. If a value falls outside the printed range, or if you have symptoms or concerns, discuss the original report with a qualified healthcare professional.

## Questions to take to your clinician

If a result is outside the printed reference range, it can help to ask:

- Does this result need to be repeated, and if so, when?
- Could food, fasting, medicines, or a recent illness have affected it?
- Which other results should be read together with this one?
- What change would matter, and what follow-up do you recommend?

Bring the original lab report to the appointment. MedAssistAI explanations are educational only and cannot replace advice from a qualified healthcare professional.

## A simple record-keeping routine

- Save each report soon after you receive it, while the date and lab details are still clear.
- Check the extracted test names, values, and units against the original report before saving.
- Keep the original lab report with your records; MedAssistAI is a companion to it, not a replacement.
- Export your saved data from time to time so you have a backup outside the app.
- Delete test or duplicate reports from your history so trends stay easy to read.

## Keeping report dates clear

- Check that the report date shown in the app matches the date printed on the original lab report.
- If you upload an older report later, keep its original date so trends stay in the right order.
- When two reports are from the same day, note which lab each one came from before comparing values.
- A wrong date can make a normal change over time look sudden, so fix the date before reading the trend.

MedAssistAI organises reports for educational understanding only. Always confirm dates and values against the original lab report.

## Keeping one copy of each report

Save one clear copy of each lab report with its date in the file name. If you upload the same report twice, keep the clearer copy and remove the duplicate from your own records so trends are not counted twice.

## Checking trends over time

When comparing repeated tests, look at the report dates together with the values. A trend is easier to understand when reports are in date order and the units stay the same.

## Checking the report date

Before saving a report, check that the date shown in the app matches the date printed on the lab report. Trends are only useful when reports are in the right order, and an upload date is not always the same as the test date.

If the date looks wrong, note the correct date from the original report before comparing values over time.

## Units matter when comparing values

The same test can be reported in different units by different labs — for example, glucose in mg/dL or mmol/L. Before comparing two reports, check that the units match; a value can look very different when only the unit has changed.

MedAssistAI keeps the unit from each report alongside the value, so always read them together. If the units differ between reports, convert one before judging whether a result has risen or fallen, and confirm anything unclear with your clinician.
