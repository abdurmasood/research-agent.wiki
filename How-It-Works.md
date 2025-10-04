1. **Query Analysis**: LeadResearcher analyzes the query and identifies 3-5 research dimensions
2. **Task Decomposition**: Creates specific, non-overlapping research tasks
3. **Parallel Execution**: Spawns ResearchSubagents that work concurrently
4. **Web Research**: Each subagent uses [Parallel.ai](https://parallel.ai/) to search and gather information
5. **Synthesis**: LeadResearcher aggregates findings into coherent narrative
6. **Citation**: CitationAgent adds inline citations and bibliography
7. **Output**: Results saved in multiple formats