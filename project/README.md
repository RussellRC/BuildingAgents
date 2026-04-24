# Udacity Agentic AI Nanodegree - Building Agents Project

This repository contains the implementation for the Project of **Course 3: Building Agents**,
of the **Udacity Agentic AI** Nanodegree program.

## Getting Started

### Dependencies

* **Python 3.14+**
* **Poetry** (for dependency management)
* **API Keys**:
    * OpenAI API Key
    * ChromaDB API Key
    * Tavily API Key (for web search capabilities)

To install Poetry, follow the instructions: https://python-poetry.org/docs/

### Installation

**1\. Clone the repository**


**2\. Install dependencies**\
Use Poetry to create a virtual environment and install the required packages.\
From the root project directory, run the following command: 
```shell
poetry install
```

**3\. Add a `.env` file** inside the `project/starter` directory.\
File must have the following variables:
```dotenv
OPENAI_BASE_URL=https://openai.vocareum.com/v1
OPENAI_API_KEY=voc-***.***
CHROMA_OPENAI_API_KEY=ck-***
TAVILY_API_KEY=tvly-***
```


## Testing

The project is implemented across two main Jupyter notebooks. You can test the implementation by running the cells in order:
1. **Part 1: Offline RAG** `Udaplay_01_starter_project.ipynb` - Validates the vector database creation and game indexing.
2. **Part 2: AI Agent** `Udaplay_02_starter_project.ipynb` - Validates the agent's ability to use tools (RAG + Web Search) to answer user queries.

To run Jupyter using poetry, execute the following command from the root project directory:
```shell
poetry run jupyter notebook
```

### Break Down Tests
* **Test 1**
  * Validate that the agent uses the vector database and evaluation tools.
  * The answer from the vector database is sufficient, so the agent proceeds to augment it and generate a response
* **Test 2**
  * Validate that the agent uses it's short term memory to answer a question
* **Test 3**
  * Validate that the agent uses the vector database and evaluation tools.
  * The answer from the vector database is sufficient, so the agent proceeds to augment it and generate a response
* **Test 4**
  * Validate that the agent uses the web search tool after receiving an insufficient answer from the vector database
  * Validate that citations are present in the result

## Project Instructions
[starter/README.md](starter/README.md)

## Project Structure
* `project/starter/lib/`: Core logic for LLM interaction, RAG, and Agent tools.
* `project/starter/games/`: Source data for the internal vector database.
* `project/starter/chromadb/`: Persistent storage for the vector database.

## Built With
* Poetry - Dependency Management
* ChromaDB - Vector Database
* OpenAI - LLM Provider
* Tavily - AI Search Engine
* Pydantic - Data Validation

## License
[LICENSE](../LICENSE)
