```
research-agent/
├── config/                      # Configuration and prompts
│   ├── settings.py             # Environment settings
│   └── prompts/                # Agent system prompts
│       ├── lead_researcher.py
│       ├── subagent.py
│       └── citation_agent.py
├── research_system/            # Main package
│   ├── core/                   # Core orchestration
│   │   ├── models.py          # Pydantic data models
│   │   └── orchestrator.py    # Multi-agent coordinator
│   ├── agents/                 # Agent implementations
│   │   ├── base.py
│   │   ├── lead_researcher.py
│   │   ├── subagent.py
│   │   └── citation_agent.py
│   ├── tools/                  # LangChain tools
│   │   └── parallel_search.py # [Parallel.ai](https://parallel.ai/) integration
│   └── utils/                  # Utilities
│       ├── parsers.py
│       ├── formatters.py
│       └── logging.py
├── scripts/                    # CLI scripts
│   └── run_research.py
├── examples/                   # Usage examples
│   └── simple_research.py
├── outputs/                    # Generated reports
│   └── reports/
└── logs/                       # Log files
```