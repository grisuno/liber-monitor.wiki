# Recipe: Reduce File Complexity

Target hotspot: [`app.py`](https://github.com/grisuno/liber-monitor/blob/65dcaa2e25487b8a31d56b8c3b92d1969513af42/app.py)
(complexity 0.5, centrality 0.5)

1. Read dependents: `grep -n 'app.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
