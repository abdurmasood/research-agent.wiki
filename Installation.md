# Prerequisites

- Python 3.10 or higher
- API keys:
  - Anthropic API key (for Claude Sonnet 4.5)
  - [Parallel.ai](https://parallel.ai/) API key (for web search)

### Setup

1. **Clone or navigate to the repository**:

   ```bash
   cd research-agent
   ```

2. **Create and activate virtual environment**:

   ```bash
   # Virtual environment already created
   source venv/bin/activate  # On macOS/Linux
   # or
   venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and add your API keys:

   ```
   ANTHROPIC_API_KEY=your_anthropic_api_key_here
   PARALLEL_API_KEY=your_parallel_api_key_here
   ```
