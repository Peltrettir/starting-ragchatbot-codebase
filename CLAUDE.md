# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a full-stack RAG (Retrieval-Augmented Generation) system for querying course materials. The application uses ChromaDB for vector storage, Anthropic's Claude for AI generation with tool calling, and provides a web interface for interaction.

**Technology Stack:**
- Backend: FastAPI (Python 3.13+)
- Vector Database: ChromaDB with sentence-transformers embeddings
- AI: Anthropic Claude API with tool calling
- Frontend: Vanilla HTML/CSS/JavaScript
- Package Manager: uv

## Development Commands

### Setup
```bash
# Install dependencies
uv sync

# Set up environment (copy .env.example to .env and add ANTHROPIC_API_KEY)
```

### Running the Application
```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend
uv run uvicorn app:app --reload --port 8000
```

### Python Environment
```bash
# Run any Python script with uv
uv run python <script_name>.py

# Run with specific module
uv run python -m <module_name>
```

**Note for Windows users:** Use Git Bash to run the application commands.

## Architecture Overview

### Core Components and Data Flow

The RAG system follows a modular architecture with clear separation of concerns:

1. **RAGSystem** (`backend/rag_system.py`) - Main orchestrator that coordinates all components
   - Initializes and manages DocumentProcessor, VectorStore, AIGenerator, SessionManager, and ToolManager
   - Handles document ingestion workflow: process → add metadata → add content chunks
   - Orchestrates query workflow: retrieve conversation history → generate AI response with tools → update session

2. **Tool-Based Search Architecture** - The system uses Anthropic's tool calling for search
   - `ToolManager` (`backend/search_tools.py`) manages available tools
   - `CourseSearchTool` is registered with the ToolManager and exposed to Claude
   - AI decides when to search and with what parameters (query, course_name, lesson_number)
   - Sources are tracked separately and returned alongside AI responses

3. **Two-Tier Vector Storage** - ChromaDB maintains separate collections for different purposes
   - `course_catalog` collection: Stores course titles, instructors, metadata for semantic course name resolution
   - `course_content` collection: Stores chunked course content with course_title and lesson_number filters
   - Search flow: Optional course name → semantic match in catalog → filter content search by exact title

4. **Document Processing Pipeline** (`backend/document_processor.py`)
   - Parses course documents with structured format (title, link, instructor, lessons)
   - Extracts lesson markers (`Lesson N: Title`) and optional lesson links
   - Creates sentence-based chunks with configurable size/overlap (config.CHUNK_SIZE, config.CHUNK_OVERLAP)
   - Adds contextual prefixes to chunks for better retrieval (e.g., "Course X Lesson Y content: ...")

5. **Session Management** (`backend/session_manager.py`)
   - Maintains conversation history per session (configurable via config.MAX_HISTORY)
   - Limits history to prevent context overflow while preserving continuity
   - Formats history as "User: ...\nAssistant: ..." for AI context

### Key Integration Points

- **app.py** exposes REST endpoints (`/api/query`, `/api/courses`) and serves static frontend files
- **config.py** centralizes all configuration (API keys, model names, chunk sizes, database paths)
- **models.py** defines Pydantic models: Course, Lesson, CourseChunk for type safety
- Frontend (`frontend/`) communicates with backend via fetch API calls to query endpoint

### Important Implementation Details

- **Course Title as ID:** Course titles serve as unique identifiers in ChromaDB (used in `ids` parameter)
- **Semantic Course Resolution:** When searching with course_name, VectorStore queries course_catalog first to find exact title match
- **Metadata Serialization:** Lessons are stored as JSON strings in course_catalog metadata (see `lessons_json` field)
- **Tool Execution Flow:** AIGenerator handles tool_use responses by executing tools via ToolManager and sending results back to Claude
- **Startup Data Loading:** app.py's startup_event loads documents from `../docs` folder on initialization
- **ChromaDB Persistence:** Database persists to `./chroma_db` directory (configured in config.CHROMA_PATH)

## Configuration

All configuration is centralized in `backend/config.py`:
- `ANTHROPIC_API_KEY`: Required environment variable
- `ANTHROPIC_MODEL`: Currently "claude-sonnet-4-20250514"
- `EMBEDDING_MODEL`: "all-MiniLM-L6-v2" for vector embeddings
- `CHUNK_SIZE`: 800 characters per chunk
- `CHUNK_OVERLAP`: 100 characters overlap between chunks
- `MAX_RESULTS`: 5 maximum search results
- `MAX_HISTORY`: 2 conversation exchanges to remember

## Course Document Format

Course documents in `docs/` should follow this structure:
```
Course Title: [Course Name]
Course Link: [URL]
Course Instructor: [Instructor Name]

Lesson 0: [Lesson Title]
Lesson Link: [URL]
[Lesson content...]

Lesson 1: [Lesson Title]
Lesson Link: [URL]
[Lesson content...]
```

The DocumentProcessor parses this format to extract structured Course and Lesson objects.

## API Endpoints

- `POST /api/query` - Submit query with optional session_id, returns answer and sources
- `GET /api/courses` - Get course statistics (total_courses, course_titles)
- `GET /` - Serves frontend static files
- `GET /docs` - FastAPI auto-generated API documentation
