# Paper Copilot
* Paper Copilot will be an AI-driven learning platform explicitly designed for students and researchers in STEM. The mission is to deliver a comprehensive, interactive, and tailor-made learning experience that paves a smoother path to success.

* In the academic landscape, <xxx major> students often find themselves in the minority. Compared to mainstream fields such as computer science, the disparity in resources and peer support can sometimes dampen our enthusiasm and curiosity. In the age of Large Language Models (LLMs), I envisioned a solution to bridge this gap: an AI-powered companion dedicated solely to <xxx field>. Thus, Paper Copilot was born.

* As the very first component, it's the **Paper Chat** tool. While there are numerous "ChatPDF"-style tools available, what sets the Paper Chat apart is its customization. It tailored questions and prompts meticulously designed for textbooks, research papers, and the <xxx field>. This unique design not only guides users to frame more precise questions but also ensures answers are delivered in an easily comprehensible manner.

# Installation guide
#### Check python version
* `python3 --version` 
#### Install virtualenv
    $ python3 -m pip install --user virtualenv
#### Create Virtual env
    $ python3 -m venv env_chatbot
* This will create a folder with name <virtual_env_name> under where you execute the command
#### Activate virtual env
    $ source env_chatbot/bin/activate
#### Install dependencies
    $ pip install -r requirements.txt

# Usage
    $ source env_chatbot/bin/activate
    $ streamlit run app.py

# Project Documentation

## Overview

This document serves as a comprehensive guide for the application developed, detailing the usage of classes and modules to facilitate understanding and maintenance.

---

## Class: PDFWrapper

A wrapper class that simplifies interactions with PDF files. It allows for extracting text, counting pages, and splitting the text into manageable chunks for further processing.

### Methods

- **__init__(self, reader)**: Initializes the PDFWrapper instance with a PDF reader object, typically from PyPDF2.
- **get_num_pages(self)**: Returns the total number of pages in the PDF document.
- **get_page(self, page_num)**: Retrieves the text of a specified page within the PDF document.
- **get_all_text(self)**: Concatenates and returns all text extracted from the PDF document.
- **create_chunks(self)**: Splits the entire text of the PDF into smaller chunks.
- **from_local_file(file_path)**: Loads a PDF from a local file path into a PDFWrapper instance.
- **from_byte_stream(byte_stream)**: Initializes a PDFWrapper instance from a byte stream.

---

## Class: PaperDigest

Processes and analyzes PDF documents by digesting them into manageable components such as summarizing text, creating embeddings, and storing vectors for efficient retrieval.

### Methods

- **__init__(self, pdf_wrapper)**: Initializes with a PDFWrapper instance to manage PDF operations.
- **digest(self)**: Processes the PDF file by embedding its textual content into a vector space model.
- **rerank_docs()**: reranking to enhance RAG
- **save_to_local(self, store_path)**: Saves the vector store to a local file.
- **get_best_doc(self, query)**: Performs a similarity search to find and return the most relevant document chunks based on the input query.
- **load_from_local(store_path)**: Loads a saved vector store from a local file.

---

## Class: LLMWrapper

A utility class for interfacing with OpenAI's language models, simplifying the process of generating responses and follow-up questions.

### Methods

- **init(api_key)**: Initializes the OpenAI API with the provided API key.
- **rewrite_query(query)**: query rewrite to enhance RAG
- **ask(query, docs)**: Generates an answer to a given query based on provided documents.
- **generate_next_question(prev_query, prev_ans, docs)**: Generates potential follow-up questions based on a previous question and its answer.

---

## Application Flow

1. **Upload PDF**: User uploads a PDF file to be processed.
2. **Process PDF**: The application uses PDFWrapper to extract text and perform operations like summarization or chunking.
3. **Digest and Analyze**: PaperDigest takes the processed data to create embeddings and allows for efficient querying.
4. **Interact**: Users can ask questions about the content of the PDF, and the system uses LLMWrapper to generate and provide answers.
5. **History and Navigation**: Users can view past questions and answers, facilitating deeper engagement with the document's content.

