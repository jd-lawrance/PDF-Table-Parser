# PDF Table Parser

A Google Colab-based Python tool for detecting and extracting tables from PDF documents and exporting them to editable Excel (`.xlsx`) files.

The project is designed to simplify working with research papers, reports, and other PDF documents that contain tables. It supports Russian and English documents, including mixed-language content.

## Screenshots

### 1. Application startup

The first screenshot shows the program starting in Google Colab and prompting the user to select the document language and upload a PDF file.

![Application startup](assets/interface1.png)

### 2. Extracted tables preview

After processing, the program displays the extracted table data so the user can review the recognition results.

![Extracted table preview](assets/interface2.png)

### 3. Processing summary and download

At the end of processing, the notebook displays summary statistics and provides the generated results as a ZIP archive for download.

![Statistics and download](assets/interface3.png)

### 4. Project file structure

The screenshot below shows the project's directory structure, including screenshots, sample PDF documents, the Colab notebook, and configuration files.

![Project file structure](assets/interface4.png)

### 5. Excel output

The exported spreadsheet can be opened and edited in Excel or other compatible spreadsheet applications.

![Excel results](assets/results.png)

## Features

- PDF document upload through the Google Colab interface.
- Language selection: Russian, English, or Russian and English.
- Table detection and extraction with PaddleOCR / PP-StructureV3.
- Processing of multi-page PDF documents.
- Export of extracted tables to separate Excel (`.xlsx`) files.
- Preview of extracted tables in the notebook.
- Processing statistics, including the number of processed pages and exported tables.
- Packaging of generated Excel files into a ZIP archive for download.

## Technologies

- Python
- Google Colab
- PaddleOCR
- PP-StructureV3
- Pandas
- OpenPyXL
- ZIP / `zipfile`

## How to use

1. Open the notebook in Google Colab.
2. Run the notebook cells from top to bottom.
3. Select the document language when prompted:
   - `1` — Russian
   - `2` — English
   - `3` — Russian and English
4. Upload a PDF document.
5. Wait for the document to be processed.
6. Review the extracted tables and processing statistics.
7. Download the ZIP archive containing the Excel files.

## Output structure

The program creates an output directory for the processed PDF. Extracted tables are saved as separate `.xlsx` files. The generated files are then packaged into a ZIP archive.

Example:

```text
output/
└── document_name/
    ├── page_1_table_1.xlsx
    ├── page_2_table_1.xlsx
    └── document_name_results.zip
```

The exact filenames depend on the input document and the export implementation.

## Limitations

- Recognition quality depends on the PDF quality, scan resolution, text clarity, and table layout.
- Complex tables with merged cells, unusual formatting, or multi-level headers may require manual correction.
- OCR can make mistakes, especially with low-resolution scans or unclear characters.
- Extracted Excel files should be reviewed before being used in reports or further analysis.

## Project structure

```text
PDF-Table-Parser/
├── assets/
│   ├── interface1.png
│   ├── interface2.png
│   ├── interface3.png
│   ├── interface4.png
│   └── results.png
├── examples/
│   ├── sample_en.pdf
│   ├── sample_ru.pdf
│   └── sample_ru_en.pdf
├── PDF_Table_Parser.ipynb
├── README.md
├── .gitignore
└── requirements.txt
```

## Running in Google Colab

The project is intended to run in Google Colab. Open the notebook and execute its cells in order.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/16SCRLxZkPgVZyjuNDuHOtP_RP5wr3oaj?usp=sharing)

Replace the placeholder above with the shareable link to your notebook.

## Future improvements

- Improve recognition of complex table layouts.
- Add more robust handling of tables spanning multiple pages.
- Add options for customizing Excel output.
- Expand testing with different PDF formats and scan qualities.

---

## Author

Created by [J. D. Lawrance](https://github.com/jd-lawrance).

## Note

This project was developed for educational and portfolio purposes. Table detection and OCR accuracy depend on the quality and structure of the input PDF. Please review the exported Excel files and manually correct any recognition errors before using the data.
