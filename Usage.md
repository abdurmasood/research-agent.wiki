# Command Line Interface

Run a research query from the command line:

```bash
python scripts/run_research.py "What are the environmental impacts of electric vehicles?"
```

The script will:

1. Display progress in real-time
2. Show research summary
3. Save results to `outputs/reports/` in Markdown, JSON, and HTML formats

# Python API

Use the research system programmatically:

```python
import asyncio
from research_system.core.orchestrator import MultiAgentResearchSystem

async def main():
    # Initialize system
    system = MultiAgentResearchSystem()

    # Run research
    result = await system.research(
        "What are the environmental impacts of electric vehicles?"
    )

    # Access results
    print(result.cited_report)
    print(f"Sources: {len(result.bibliography)}")

asyncio.run(main())
```

## With Progress Tracking

```python
from research_system.core.orchestrator import MultiAgentResearchSystem

def progress_callback(update):
    print(f"[{update.percent}%] {update.message}")

system = MultiAgentResearchSystem(progress_callback=progress_callback)
result = await system.research("Your query here")
```