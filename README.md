# Heart health analysis in Excel

I looked at age, resting blood pressure, cholesterol and exercise measurements in a heart health dataset. The first question I had to answer was how many different records the workbook actually contains.

## Why the row count matters

The source has **1,025 rows**. After matching on all recorded fields, **302 distinct records** remain. The other 723 rows repeat earlier values. Without a patient identifier, identical measurements alone can't establish anyone's identity.

The workbook keeps both views. The source rows give a mean age of **54.4 years** and mean cholesterol of **246 mg/dL**. The statistical tests and model evaluation use distinct records. Repeated copies in training and evaluation could otherwise make performance look better than it is.

## How to explore the workbook

Open [Heart Analysis](Heart_Analysis.xlsx) in Microsoft Excel. Start on **Summary**, compare **Source** with **Distinct**, then use **Codes** to interpret the categories before reading **Clinical** and **Models**. The [case study](Heart_Case_Study.docx) sets out the questions.

## What I'd check next

I'd show the same clinical summaries for both sets of rows side by side. That would make it easy to spot which averages move most after removing repeats. Before considering any clinical use, I'd also test the model on an independent patient cohort.
