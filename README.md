# AI PDF Assistant

An AI-powered PDF question-answering system built using Retrieval-Augmented Generation (RAG). It allows users to ask questions about a PDF and receive answers based on its content.

## Features
- Extracts text from PDF documents.
- Splits text into smaller overlapping chunks.
- Generates embeddings using the Gemini API.
- Stores and retrieves relevant chunks using ChromaDB.
- Generates context-based answers using Gemini.
- Supports processing different PDF documents.

## Technologies Used
- Python
- Google Gemini API
- ChromaDB
- PyPDF
- NumPy
- python-dotenv

## Project Workflow
PDF Upload → Text Extraction → Text Chunking → Embeddings → ChromaDB Storage → Context Retrieval → Gemini Answer Generation

## Installation

1. Clone or download this repository.
2. Install the required packages:

   `pip install -r requirements.txt`

3. Create a `.env` file in the project folder.
4. Add your Gemini API key:

   `GEMINI_API_KEY=your_api_key_here`

5. Open `AI_PDF_Assistant.ipynb` in Jupyter Notebook.
6. Run the notebook cells in order.

## Usage

Set the PDF filename in the notebook:

`pdf_path = "AI_PDF_Assistant_Sample_ML_Notes.pdf"`

Process the PDF:

`chunks = process_pdf(pdf_path)`

Ask a question:

`ask_question("What is machine learning?")`

The assistant retrieves relevant information from the PDF and generates an answer. If the information is not available in the retrieved context, it responds accordingly.

## Note
This initial version processes one PDF at a time. Processing another PDF replaces the previously stored document in the active ChromaDB collection.