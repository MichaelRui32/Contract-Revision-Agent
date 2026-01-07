# Contract Revision Agent

An intelligent contract revision system that integrates document extraction, legal clause identification, legal provision retrieval, and automatic contract revision. The system adopts a modular design, supports interactive command-line interface and modern web interface, and can intelligently process PDF and Word format contract documents.

## System Architecture

```
Contract Documents (PDF/Word)
    ↓
Document Extraction Module (Supports Chinese OCR)
    ↓
Legal Clause Identification Module
    ↓
Pinecone Vector Query
    ↓
Contract Revision Module
    ↓
Revised Contract (.txt/.docx) + Revision Suggestions
    ↓
Web Interface / Command-line Interface
```

## Core Features

### 1. Document Extraction Module
- **Word Document Extraction**: Uses python-docx library to extract text and tables
- **PDF Document Extraction**: 
  - Automatically detects PDF type (text version/scanned version)
  - Text version PDFs are directly extracted using PyPDF2
  - Scanned version PDFs use PaddleOCR for OCR recognition
  - **Supports Chinese OCR recognition** to improve recognition accuracy

### 2. Legal Clause Identification Module
- Uses Qwen3-Max large model to analyze contract text
- Automatically identifies and classifies legal-related clauses:
  - Liability clauses
  - Regulatory clauses
  - Compliance clauses
  - Dispute resolution
  - Other legal clauses

### 3. Pinecone Vector Query
- Uses SentenceTransformer to convert legal clauses into vectors
- Queries similar legal provisions in Pinecone index
- Returns top-k most relevant legal provisions and similarity scores

### 4. Contract Revision Module
- Based on original contract and relevant legal provisions
- Uses Qwen3-Max to generate revised complete contract
- Provides detailed revision suggestions and reasons
- Output format is .txt text file

### 5. Interactive Command-line Interface
- User-friendly interactive interface
- Automatically lists available contract files
- Supports selecting contracts by number or filename
- Real-time display of processing progress and status

### 6. Modern Web Interface ⭐ New Feature
- Flask-based web service
- Beautiful gradient design interface
- Real-time contract processing and result display
- Structured revision suggestion presentation
- Supports before/after revision comparison
- Responsive design, supports multi-device access

## Project Structure

```
contract_revision_agent/
├── main.py                 # Main entry file, interactive CLI
├── config.py              # System configuration file
├── README.md              # Project documentation
├── data/
│   ├── contracts/         # Input contract files directory
│   └── outputs/          # Output revised contracts directory
└── src/
    ├── agent.py           # Contract revision agent main class
    ├── document/
    │   └── extractor.py   # Document extraction module
    ├── legal/
    │   ├── identifier.py  # Legal clause identification module
    │   └── retriever.py   # Legal provision retrieval module
    ├── revision/
    │   └── reviser.py     # Contract revision module
    ├── evaluation1/       # Contract evaluation module
    │   ├── CorrectContract/  # Correct contract examples
    │   ├── IncorrectContract/  # Incorrect contract examples
    │   └── Output/  # Evaluation output results
    ├── evaluation2/       # Model vector evaluation module
    │   └── run_model_vector_eval.py  # Model vector evaluation script
    ├── ui/                # Web interface module
    │   ├── app.py         # Flask backend service
    │   └── templates/
    │       └── index.html # Frontend page
    └── utils/
        └── helpers.py     # Utility functions
```

## Quick Start

### 1. Environment Requirements
- Python 3.7+
- Stable network connection

### 2. Install Dependencies

```bash
pip install python-docx pymupdf paddlepaddle paddleocr sentence-transformers pinecone-client openai PyPDF2 pillow numpy
```

### 3. Configure the System

Edit the `config.py` file to configure API keys:

```python
# Qwen3-Max API configuration
QWEN_CONFIG = {
    "api_key": "your-api-key",
    "base_url": "https://dashscope.aliyuncs.com/compatible-mode/v1",
    "model": "qwen3-max"
}

# Pinecone configuration
PINECONE_CONFIG = {
    "api_key": "your-api-key",
    "index_name": "software",
    "top_k": 3
}
```

### 4. Prepare Contract Files

Place the contract files to be processed (.docx or .pdf format) into the `data/contracts` directory.

### 5. Run the Program

#### Method 1: Use Command-line Interface

```bash
python main.py
```

The program will:
1. List all contract files in the `data/contracts` directory
2. Prompt you to select the contract to process (enter number or filename)
3. Automatically process the contract after confirmation
4. Save the revision results to the `data/outputs` directory, with filename `original_filename(revised).txt`

#### Method 2: Use Web Interface

```bash
python src/ui/app.py
```

Web interface features:
- 🌐 Access address: http://localhost:5000
- 🎨 Modern gradient design interface
- 📝 Real-time contract processing and result display
- 📊 Structured revision suggestion presentation
- 🔍 Supports before/after revision comparison
- 📱 Responsive design, supports multi-device access

Usage steps:
1. Start the web server: `python src/ui/app.py`
2. Open in browser: http://localhost:5000
3. Select contract file from dropdown menu
4. Click "Start Processing" button
5. View revision results and suggestions

## Usage Examples

### Example 1: Using Command-line Interface

```bash
$ python main.py
================================================================================
Contract Revision Agent
================================================================================

Found the following contract files in 'data/contracts' directory:

  1. ContractExample.docx
  2. ContractExample.pdf

Please enter the number (1-2) or filename of the contract to process: 1

--------------------------------------------------------------------------------
Input file: data/contracts\ContractExample.docx
File size: 18935 bytes
Output file: data/outputs\ContractExample(revised).txt
--------------------------------------------------------------------------------

Confirm processing this contract? (y/n): y

Initializing agent...
✓ Agent initialization successful

Processing contract...

================================================================================
Starting contract processing
================================================================================

[Step 1] Extracting contract text
✓ Contract text extraction completed, total 1234 characters

[Step 2] Identifying legal clauses in contract
✓ Legal clause identification completed

[Step 3] Querying relevant legal provisions
✓ Query completed, obtained 3 relevant legal provisions

[Step 4] Generating revised contract
✓ Contract revision completed

================================================================================
✓ Processing completed!
================================================================================

Revised contract has been saved to: data/outputs\ContractExample(revised).txt
```

### Example 2: Using Filename Selection (Command-line)

```bash
$ python main.py
Please enter the number (1-2) or filename of the contract to process: ContractExample.pdf
```

### Example 3: Using Web Interface ⭐ New Feature

```bash
# Start web server
$ python src/ui/app.py
================================================================================
Contract Revision Agent - Web UI Service
================================================================================

Starting service...
Access address: http://localhost:5000
================================================================================
```

After opening http://localhost:5000 in browser:

1. **Select Contract File**: Choose the contract to process from the dropdown menu
2. **Start Processing**: Click the "Start Processing" button
3. **View Progress**: The interface will display processing progress and status
4. **View Results**: After processing is complete, the page will display:
   - 📝 Revision suggestions (including modification location, original text, revised text, and revision reason)
   - 📄 Complete revised contract
   - 🎨 Different colors to distinguish original text (yellow), revised content (green), and revision reasons (blue)

Web interface features:
- Real-time progress display
- Structured revision suggestion presentation
- Clear visual hierarchy
- Responsive design, supports mobile access

### Example 4: Using Programmatically

```python
from src.agent import ContractRevisionAgent
from config import CONFIG

# Initialize agent
agent = ContractRevisionAgent(CONFIG)

# Process contract file
result = agent.process_contract(
    input_file="data/contracts/ContractExample.docx",
    output_dir="data/outputs",
    output_file="ContractExample(revised).txt"
)
```

## Workflow Details

### Step 1: Document Extraction
- Automatically identifies file type (PDF/Word)
- Extracts complete contract text content
- Preserves document structure and formatting information
- Supports Chinese OCR recognition to improve processing accuracy for Chinese contracts

### Step 2: Legal Clause Identification
- Uses Qwen3-Max to analyze contract text
- Identifies clauses involving legal provisions
- Marks them according to predefined categories
- Extracts specific legal clause text

### Step 3: Legal Provision Query
- Converts identified legal clauses into vectors
- Queries similar legal provisions in Pinecone
- Returns most relevant legal provisions and similarity
- **Offline Mode**: Skips this step when network is poor

### Step 4: Contract Revision
- Combines original contract and relevant legal provisions
- Uses Qwen3-Max to generate revised contract
- Provides detailed revision suggestions and reasons
- Outputs as .txt format text file

## Output Format

Revision results include two parts:

### 1. Revised Complete Contract
Complete revised contract text, ready for direct use.

### 2. Revision Suggestions
Detailed list of revision suggestions, including:
- Modification location
- Original content
- Revised content
- Revision reason

## Configuration Instructions

The following parameters can be configured in `config.py`:

### Qwen3-Max Configuration
```python
QWEN_CONFIG = {
    "api_key": "your-api-key",
    "base_url": "https://dashscope.aliyuncs.com/compatible-mode/v1",
    "model": "qwen3-max"
}
```

### Pinecone Configuration
```python
PINECONE_CONFIG = {
    "api_key": "your-api-key",
    "index_name": "software",
    "top_k": 3
}
```

### Model Configuration
```python
MODEL_CONFIG = {
    "sentence_transformer": "sentence-transformers/all-MiniLM-L6-v2",
    "hf_endpoint": "https://hf-mirror.com"
}
```

### OCR Configuration
```python
OCR_CONFIG = {
    "use_textline_orientation": True,
    "lang": "ch"  # Chinese OCR
}
```

## System Features

### 1. Intelligent Document Processing
- Automatically identifies PDF type (text version/scanned version)
- Supports Chinese OCR recognition
- Preserves document structure and table information

### 2. Offline Mode Support
- Automatically switches to offline mode when network is poor
- Performs contract revision based on general legal knowledge
- Ensures the system works normally in various network environments

### 3. User-Friendly Interface
- Interactive command-line interface
- Real-time display of processing progress
- Clear error prompts and warning messages

### 4. Modular Design
- Each functional module is independently testable
- Easy to extend and maintain
- Supports separate use of each module

### 5. Error Handling
- Comprehensive exception capture and handling
- Timeout control mechanism
- Graceful degradation strategy

## Notes

1. **API Keys**: Ensure all API keys are correctly configured in `config.py`
2. **Model Download**: Models will be automatically downloaded on first run, using HF-Mirror for acceleration
3. **Pinecone Index**: Ensure the Pinecone index contains relevant legal provision data
4. **File Formats**: Currently supports .docx and .pdf format contract files
5. **Network Connection**: Stable network connection is required for API services (optional in offline mode)
6. **Output Format**: Output files are uniformly in .txt format

## Performance Optimization Suggestions

1. **Model Caching**: Models are automatically cached after first download, making subsequent use faster
2. **Batch Processing**: The system can be extended to support batch processing of multiple contract files
3. **Parallel Querying**: Pinecone queries can be optimized for speed
4. **Result Caching**: Query results can be cached for identical legal clauses

## Troubleshooting

### Problem 1: Model Download Failure
- Solution: Use HF-Mirror or manually download models
- Configuration: Set `hf_endpoint` in `config.py`

### Problem 2: Pinecone Connection Failure
- Solution: Check API key and network connection
- Alternative: The system will automatically switch to offline mode

### Problem 3: Poor OCR Recognition
- Solution: Adjust DPI parameters or use higher quality PDF
- Configuration: Modify `text_config` parameters in `config.py`

### Problem 4: Qwen3-Max Call Failure
- Solution: Check API key and quota limits
- Check: Ensure network connection is normal

### Problem 5: SentenceTransformer Loading Timeout
- Solution: The system will automatically switch to offline mode without manual intervention
- Note: The system can still work normally in offline mode

## Testing

Run test scripts to verify system functionality:

```bash
# Basic functionality test
python test_fix.py
```

Tests include:
- Document extractor test
- Legal clause identifier test
- Legal provision retriever test
- Contract reviser test
- Complete integration test

## Extended Features

### Future Extendable Features
1. Support more document formats (.txt, .rtf, etc.)
2. Add confidence scoring for legal clauses
3. Support custom legal classification labels
4. Add contract template library
5. Implement contract version comparison functionality
6. Add contract risk assessment functionality
7. Support batch processing of multiple contract files
8. Add web interface

## Technology Stack

- **Document Processing**: python-docx, PyPDF2, PyMuPDF
- **OCR Recognition**: PaddleOCR (Supports Chinese)
- **AI Models**: Qwen3-Max (Alibaba Cloud)
- **Vector Retrieval**: SentenceTransformer, Pinecone
- **API Client**: OpenAI SDK
- **Web Services**: Flask, Flask-CORS
- **Data Visualization**: matplotlib

## License

MIT License

## Contact

For questions or suggestions, please contact the project maintainer.

## Update Log

### v1.0.0 (Current Version)
- ✅ Implemented complete contract revision process
- ✅ Supported PDF and Word document processing
- ✅ Integrated Chinese OCR recognition
- ✅ Implemented interactive command-line interface
- ✅ Supported offline mode
- ✅ Unified output format as .txt, one-click export to .docx
- ✅ Comprehensive error handling and timeout control
- ✅ Modular design, easy to extend