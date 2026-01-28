# Multi-Source Research Agent

An intelligent research agent that searches multiple sources (Google, Bing, and Reddit) in parallel, analyzes the results using AI, and synthesizes comprehensive answers to user questions.

## 🚀 Features

- 🔍 **Multi-Source Search**: Parallel searches across Google, Bing, and Reddit
- 🤖 **AI-Powered Analysis**: Uses NVIDIA NIM (Llama 3.1) for intelligent analysis
- 📊 **Comprehensive Synthesis**: Combines insights from all sources into a unified answer
- 🔄 **LangGraph Workflow**: State-based graph architecture for complex research workflows
- ⚡ **Parallel Processing**: Searches run simultaneously for faster results

## 📋 Table of Contents

- [Architecture](#architecture)
- [Workflow](#workflow)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Customization](#customization)

## 🏗️ Architecture

### System Architecture Diagram

```mermaid
graph TB
    User[👤 User Query] --> Agent[Research Agent]
    
    Agent --> LangGraph[🔄 LangGraph Workflow Engine]
    
    LangGraph --> GoogleAPI[🔍 Google Search API]
    LangGraph --> BingAPI[🔍 Bing Search API]
    LangGraph --> RedditAPI[💬 Reddit Search API]
    
    GoogleAPI --> BrightData[🌐 BrightData API]
    BingAPI --> BrightData
    RedditAPI --> BrightData
    
    LangGraph --> NIM[🤖 NVIDIA NIM API]
    NIM --> LLM[🧠 Llama 3.1 LLM]
    
    LLM --> Analysis[📝 AI Analysis Engine]
    Analysis --> Synthesis[✨ Final Synthesis]
    Synthesis --> User
    
    style Agent fill:#4A90E2,color:#fff
    style LangGraph fill:#FF6B6B,color:#fff
    style NIM fill:#00D4AA,color:#fff
    style BrightData fill:#FFA500,color:#fff
    style Synthesis fill:#9B59B6,color:#fff
```

### Component Overview

- **LangGraph**: Orchestrates the entire workflow using state-based graph architecture
- **BrightData API**: Handles web scraping for Google, Bing, and Reddit searches
- **NVIDIA NIM**: Provides LLM capabilities via OpenAI-compatible API
- **State Management**: Passes data between workflow nodes efficiently

## 🔄 Workflow

### Complete Workflow Diagram

```mermaid
graph TD
    Start([🚀 START]) --> Google[🔍 Google Search]
    Start --> Bing[🔍 Bing Search]
    Start --> Reddit[💬 Reddit Search]
    
    Google --> AnalyzeReddit[📋 Analyze Reddit Posts]
    Bing --> AnalyzeReddit
    Reddit --> AnalyzeReddit
    
    AnalyzeReddit --> RetrieveReddit[📥 Retrieve Reddit Posts]
    
    RetrieveReddit --> AnalyzeGoogle[🤖 Analyze Google Results]
    RetrieveReddit --> AnalyzeBing[🤖 Analyze Bing Results]
    RetrieveReddit --> AnalyzeRedditResults[🤖 Analyze Reddit Results]
    
    AnalyzeGoogle --> Synthesize[✨ Synthesize All Analyses]
    AnalyzeBing --> Synthesize
    AnalyzeRedditResults --> Synthesize
    
    Synthesize --> End([✅ END])
    
    style Start fill:#90EE90
    style End fill:#FFB6C1
    style Google fill:#4285F4,color:#fff
    style Bing fill:#008373,color:#fff
    style Reddit fill:#FF4500,color:#fff
    style Synthesize fill:#FFD700
```

### Workflow Phases

#### Phase 1: Parallel Search
- **Google Search**: Executes search query via BrightData
- **Bing Search**: Executes search query via BrightData
- **Reddit Search**: Executes Reddit search via BrightData datasets

#### Phase 2: Reddit Post Analysis
- Analyzes Reddit search results
- Selects most relevant posts using LLM
- Retrieves detailed post data and comments

#### Phase 3: AI Analysis
- **Google Analysis**: LLM analyzes Google search results
- **Bing Analysis**: LLM analyzes Bing search results
- **Reddit Analysis**: LLM analyzes Reddit discussions and comments

#### Phase 4: Synthesis
- Combines all analyses into a comprehensive answer
- Identifies common themes and conflicting information
- Presents balanced view from multiple perspectives

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant LangGraph
    participant BrightData
    participant NIM
    
    User->>Agent: Ask Question
    Agent->>LangGraph: Initialize State
    
    par Parallel Searches
        LangGraph->>BrightData: Google Search
        LangGraph->>BrightData: Bing Search
        LangGraph->>BrightData: Reddit Search
    end
    
    BrightData-->>LangGraph: Search Results
    
    LangGraph->>NIM: Analyze Reddit Posts
    NIM-->>LangGraph: Selected URLs
    
    LangGraph->>BrightData: Retrieve Reddit Data
    BrightData-->>LangGraph: Post Data
    
    par Parallel Analysis
        LangGraph->>NIM: Analyze Google
        LangGraph->>NIM: Analyze Bing
        LangGraph->>NIM: Analyze Reddit
    end
    
    NIM-->>LangGraph: Analysis Results
    
    LangGraph->>NIM: Synthesize All
    NIM-->>LangGraph: Final Answer
    
    LangGraph-->>Agent: Complete State
    Agent-->>User: Display Answer
```

## 📦 Installation

### Prerequisites

- Python 3.13 or higher
- `uv` package manager (recommended) or `pip`
- API Keys:
  - NVIDIA NIM API Key
  - BrightData API Key

### Using `uv` (Recommended)

```bash
# Install uv if you haven't already
curl -LsSf https://astral.sh/uv/install.sh | sh

# Navigate to project directory
cd Advanced-Langflow-Web-Agent

# Create virtual environment
uv venv

# Activate virtual environment
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate  # On Windows

# Install dependencies
uv pip install langchain langchain-openai langgraph python-dotenv requests
```

### Using `pip`

```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate  # On Windows

# Install dependencies
pip install langchain langchain-openai langgraph python-dotenv requests
```

## ⚙️ Configuration

Create a `.env` file in the project root with your API keys:

```env
# NVIDIA NIM API Configuration
NIM_API_KEY=your_nim_api_key_here

# BrightData API Configuration
BRIGHTDATA_API_KEY=your_brightdata_api_key_here
```

### Getting API Keys

1. **NVIDIA NIM API Key**:
   - Sign up at [NVIDIA NIM](https://build.nvidia.com/)
   - Get your API key from the dashboard
   - Default model: `meta/llama-3.1-8b-instruct` (can be changed in `main.py`)

2. **BrightData API Key**:
   - Sign up at [BrightData](https://brightdata.com/)
   - Configure your zone (default: `agent_1`)
   - Get your API key from the dashboard

## 🎯 Usage

Run the research agent:

```bash
python main.py
```

The agent will prompt you for questions. Type your question and press Enter. The agent will:

1. Search Google, Bing, and Reddit in parallel
2. Analyze results from each source
3. Synthesize a comprehensive answer

Type `exit` to quit.

### Example

```
Ask me anything: What is the current Amazon stock price?

Starting parallel research process...
Launching Google, Bing, and Reddit searches...

Searching Google for: What is the current Amazon stock price?
Searching Bing for: What is the current Amazon stock price?
Searching Reddit for: What is the current Amazon stock price?

[Analysis and synthesis happens...]

Final Answer:
[Comprehensive answer combining all sources]
```

## 📁 Project Structure

```
Advanced-Langflow-Web-Agent/
├── main.py                 # Main application and LangGraph workflow
├── web_operations.py       # Web scraping functions (Google, Bing, Reddit)
├── snapshot_operations.py  # BrightData snapshot polling and download
├── prompts.py             # AI prompt templates for analysis
├── pyproject.toml         # Project dependencies
├── uv.lock               # Dependency lock file
├── .env                  # Environment variables (not in git)
└── README.md             # This file
```

## 📚 Dependencies

- **langchain**: LLM framework and abstractions
- **langchain-openai**: OpenAI-compatible API client (used for NIM)
- **langgraph**: Graph-based workflow orchestration
- **python-dotenv**: Environment variable management
- **requests**: HTTP library for API calls

## 🔧 Customization

### Changing the LLM Model

Edit `main.py` to use a different NIM model:

```python
llm = ChatOpenAI(
    model="mistralai/mixtral-8x7b-instruct-v0.1",  # Change model here
    openai_api_key=nim_api_key,
    openai_api_base="https://integrate.api.nvidia.com/v1",
    temperature=0.7
)
```

### Changing BrightData Zone

Edit `web_operations.py`:

```python
payload = {
    "zone": "your_zone_name",  # Change zone here
    "url": f"{base_url}?q={quote_plus(query)}&brd_json=1",
    "format": "raw"
}
```

## 🐛 Troubleshooting

### API Request Failed (400 Bad Request)

- Verify your `BRIGHTDATA_API_KEY` is correct
- Check that your BrightData zone name matches your account
- Ensure your BrightData account has the necessary permissions

### Missing API Key Errors

- Make sure your `.env` file exists in the project root
- Verify all required environment variables are set
- Check that `.env` is in `.gitignore` (it should be)

### Import Errors

- Ensure your virtual environment is activated
- Run `uv pip install` or `pip install` to install dependencies
- Check that Python 3.13+ is being used

## 📝 Notes

- Reddit functionality requires a paid BrightData subscription
- The agent uses NVIDIA NIM API which is OpenAI-compatible
- All API keys should be kept secure and never committed to git

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

[Add your license here]

