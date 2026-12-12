# PDF Table Parser

A Python-based tool for detecting and extracting tables from PDF documents and exporting them to Excel (`.xlsx`).

The project is designed to work in **Google Colab** and uses **PaddleOCR / PP-Structure** to process PDF pages. It supports Russian, English, and combined Russian-English processing modes, and can process multi-page PDFs containing one or more tables.

## Screenshots

### 1. Starting the application

The notebook prompts the user to select the document language and upload a PDF file.

![Application start and PDF upload](assets/interface1.png)

### 2. Extracted tables

After processing, the application displays the detected tables and provides a preview of the extracted data.

![Extracted tables and table preview](assets/interface2.png)

### 3. Processing summary and download

At the end of processing, the application displays summary statistics and prepares the generated Excel files for download as a ZIP archive.

![Processing statistics and download](assets/interface3.png)

### 4. Project file structure

The screenshot shows the folders and files used to organize the application and its generated results.

![Project file structure](assets/interface4.png)

## Features

- **PDF table extraction** — detects and extracts tables from PDF pages.
- **Language selection** — supports Russian, English, and combined Russian-English processing modes.
- **Multi-page processing** — processes PDF documents page by page.
- **Multiple tables** — supports exporting detected tables into separate Excel files.
- **Table preview** — reads the generated Excel files and displays their contents in the notebook.
- **Processing statistics** — reports the processing results, including the number of processed pages and exported tables.
- **ZIP export** — packages the generated Excel files into a ZIP archive for convenient download.
- **Google Colab interface** — uses notebook prompts and file upload/download features without requiring a separate web application.

## Technologies

- Python
- Google Colab
- PaddleOCR
- PP-Structure
- Pandas
- OpenPyXL
- ZIP file handling (`zipfile`)

## How to use

1. Open the notebook in Google Colab.
2. Run the notebook cells in order.
3. Select the document language when prompted.
4. Upload a PDF file.
5. Wait for the document pages to be processed.
6. Review the detected tables and their previews.
7. Check the processing statistics.
8. Download the ZIP archive containing the exported Excel files.

### Open in Google Colab

Add your notebook's GitHub URL to the badge below:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/PDF-Table-Parser/blob/main/PDF_Table_Parser.ipynb)

Replace `YOUR_USERNAME` with your GitHub username. Adjust the repository or notebook path if your names are different.

## Repository structure

```text
PDF-Table-Parser/
├── PDF_Table_Parser.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
│   ├── interface1.png
│   ├── interface2.png
│   ├── interface3.png
│   └── interface4.png
└── examples/
    └── sample.pdf
```

The `assets/` directory contains screenshots used in this README. The `examples/` directory can contain small sample PDFs for testing.

## Output

The application exports detected tables as Excel workbooks (`.xlsx`). The generated files are organized in an output directory and can also be downloaded together as a ZIP archive.

Example output structure:

```text
output/
└── document_name/
    ├── page_1_table_1.xlsx
    ├── page_2_table_1.xlsx
    └── document_name_results.zip
```

Actual filenames may vary depending on the PDF and the export implementation.

## Limitations

- Extraction quality depends on the PDF's resolution, text clarity, layout, and table complexity.
- Scanned or low-quality documents may produce recognition errors.
- Complex merged cells, unusual layouts, and tables split across pages may require manual correction.
- Always review the exported Excel files before using the extracted data.

## Future improvements

- Improve recognition of complex and mixed-language tables.
- Add more robust handling of merged cells and multi-page tables.
- Expand validation and automated testing with different PDF layouts.
- Improve export formatting and table reconstruction.

## License

Add a license file and specify the license here if you intend to distribute the project under an open-source license.
