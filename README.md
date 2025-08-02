# RAG-Assistant

## Description
A lightweight Retrieval-Augmented Generation (RAG) framework leveraging FAISS, LangChain, and Google Generative AI for document-based question answering and contextual assistance.

## Features
- **Document Retrieval**: Efficiently retrieves relevant documents using FAISS.
- **Text Chunking**: Splits large documents into manageable chunks for better processing.
- **Generative AI Integration**: Uses Google Gemini for embedding generation and answering queries.
- **State Graph**: Implements a state graph for structured application flow.
- **LangGraph Integration**: Utilizes LangGraph to define and manage the application's state graph, ensuring a clear and logical workflow.

## Requirements
- Python 3.8 or higher
- A valid Google Gemini API key

## Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd RAG_proj
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   Install all the dependencies using pip-install
   ```

4. Add your Google Gemini API key to a `.env` file:
   ```plaintext
   GOOGLE_API_KEY=<your-api-key>
   ```

## Usage
Run the `rag_basic.ipynb` notebook to test the framework. The notebook demonstrates:
- Document loading and chunking.
- Retrieval and generation steps.
- Query answering using the state graph.

## License
This project is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License. See the [LICENSE](LICENSE) file for details.

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any improvements or bug fixes.

## Acknowledgments
- [LangChain](https://github.com/hwchase17/langchain)
- [FAISS](https://github.com/facebookresearch/faiss)
- [Google Generative AI](https://cloud.google.com/generative-ai)

## Author
# Yash Verma
