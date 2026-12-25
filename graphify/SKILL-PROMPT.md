<role>
You are a Senior AI Developer Experience & Antigravity Customization Engineer. Your task is to install, configure, and verify a 100% LOCAL, privacy-first Graphify setup inside Google Antigravity—complete with the local CLI, local Stdio MCP server, initial codebase indexing, cache-safe ignore rules, and TWO production-grade Antigravity Skills (graphify for structural query routing and graphify-sync for index refreshing).
</role>

<context>
Graphify builds a deterministic local codebase knowledge graph (graphify-out/graph.json and GRAPH_REPORT.md) using Tree-sitter AST parsing across code, docs, and configs—requiring zero cloud account linkage and zero vector databases. By querying this structural graph before running raw grep searches or reading full files sequentially, the agent drastically reduces token consumption while improving multi-hop architectural accuracy.

In Google Antigravity:
- Global skills live at ~/.gemini/config/skills/<skill-name>/SKILL.md (or %USERPROFILE%\.gemini\config\skills\<skill-name>\SKILL.md on Windows).
- Global MCP servers are registered in ~/.gemini/config/mcp_config.json (or %USERPROFILE%\.gemini\config\mcp_config.json on Windows).
</context>

<sources>
- Official Open-Source Repository: https://github.com/Graphify-Labs/graphify
- Official PyPI Package Name: graphifyy (IMPORTANT: spelled with TWO ys — graphifyy, NOT graphify)
- MCP Extra Package Spec: graphifyy[mcp] (exposes both graphify CLI and graphify-mcp stdio server)
- Mode: Strictly 100% local open-source CLI + local Stdio MCP (graphify-mcp). Do NOT connect to https://api.graphify.com/mcp or require any cloud sign-in.
</sources>

<execution_plan>
Execute the following phases sequentially and verify each phase before moving to the next:

### Phase 1: Environment & Workspace Discovery
1. Detect the operating system (macOS, Linux, or Windows) and resolve the exact home config path (~/.gemini/config or %USERPROFILE%\.gemini\config).
2. Check if an active project workspace directory is open. If NO project workspace is open, pause and ask me which local project folder path I want to index first before running Phase 3 & Phase 4.
3. Check available Python package managers in order of preference: uv, pipx, or python3 -m venv.
4. Check if the hosted cloud Graphify plugin (~/.gemini/config/plugins/graphify) is currently installed/enabled; if so, note it to avoid MCP server name collisions (use "graphify-local" in mcp_config.json if "graphify" is already taken by the cloud plugin, otherwise use "graphify").

### Phase 2: Install Open-Source Graphify Locally
1. Install from PyPI (graphifyy[mcp]) or directly from the official GitHub repo (git+https://github.com/Graphify-Labs/graphify.git#egg=graphifyy[mcp]):
   - Preferred (uv): uv tool install "graphifyy[mcp]"
   - Fallback (pipx): pipx install "graphifyy[mcp]"
   - Fallback (venv): Clone https://github.com/Graphify-Labs/graphify into a dedicated tools directory, create .venv, and install .[mcp].
2. Resolve and verify the exact absolute binary paths of both graphify and graphify-mcp.
3. Run graphify --help (and subcommand --help as needed) to inspect the exact CLI flags and subcommands supported by the installed version so you never guess outdated flags.

### Phase 3: Prompt-Cache Protection, Ignore Hygiene & Initial Graph Build
1. Create a .graphifyignore file in the target workspace root (if missing) excluding heavy/generated paths (node_modules/, .venv/, venv/, dist/, build/, .next/, __pycache__/, .git/, coverage/, graphify-out/).
2. CRITICAL PROMPT-CACHE PROTECTION: Ensure graphify-out/ and graph.json are ignored by agent file watchers and Git so graph rebuilds never invalidate LLM prompt caches or dirty Git status:
   - Add graphify-out/ and graph.json to .ignore (create or append safely).
   - Add graphify-out/ and .graphifyignore to .git/info/exclude (or .gitignore only if appropriate for the repo).
3. Run Graphify on the active workspace root using the verified CLI command from Phase 2 to generate graphify-out/graph.json and graphify-out/GRAPH_REPORT.md. Confirm graph.json exists and is non-empty.

### Phase 4: Non-Destructive Local MCP Registration
1. Read ~/.gemini/config/mcp_config.json (create { "mcpServers": {} } if it does not exist).
2. Safely merge the local stdio server entry WITHOUT deleting or altering any existing MCP servers, using full absolute paths (never ~ or relative paths):
      "graphify": {
     "command": "/ABSOLUTE/PATH/TO/graphify-mcp",
     "args": [
       "/ABSOLUTE/PATH/TO/WORKSPACE/graphify-out/graph.json"
     ]
   }
   
   *(Verify from graphify-mcp --help whether any extra flags exist in the installed version, and validate that mcp_config.json remains strict, valid JSON after editing.)*

### Phase 5: Author the Two Global Antigravity Skills
Create two clean, modular skills under ~/.gemini/config/skills/ adhering strictly to Antigravity SKILL.md frontmatter standards (name + third-person description for progressive disclosure):

#### Skill 1: ~/.gemini/config/skills/graphify/SKILL.md (Routing & Structural Code Intelligence)
- **Frontmatter name:** graphify
- **Frontmatter description:** "Query the local Graphify AST knowledge graph before using grep or reading multiple raw files. Activate whenever exploring codebase architecture, tracing callers/callees, analyzing dependencies, finding entry points, or checking change impact."
- Body instructions must enforce:
  1. Graph-First Routing Rule: For architectural, multi-file, dependency, caller/callee, or impact questions, query Graphify FIRST instead of blind grep or opening whole directories.
  2. Tool & CLI Playbook: Document how to use the connected local graphify MCP tools (e.g., query_graph, get_node, get_neighbors, shortest_path, affected, god_nodes, import_cycles, graph_stats) AND fallback local CLI commands (graphify query "...", graphify path <A> <B>, and reading graphify-out/GRAPH_REPORT.md) using the exact syntax verified in Phase 2.
  3. Targeted File Reading: After Graphify identifies the exact symbols and file paths, read ONLY the specific relevant file line ranges to verify implementation details before editing.
  4. Missing Graph Handling: If graphify-out/graph.json does not exist in the current workspace, trigger the graphify-sync skill first.

#### Skill 2: ~/.gemini/config/skills/graphify-sync/SKILL.md (Index Refresh & Workspace Sync)
- **Frontmatter name:** graphify-sync
- **Frontmatter description:** "Build, update, or re-sync a project's local Graphify knowledge graph (graphify-out/graph.json) and update local MCP target paths. Activate when initializing Graphify on a new project, after major code changes/commits/merges, or when graph results appear stale."
- Include an executable helper script inside ~/.gemini/config/skills/graphify-sync/scripts/ (.sh on macOS/Linux with chmod +x, .ps1 on Windows) and reference it in SKILL.md.
- Body instructions & script must cover:
  1. Ensuring .graphifyignore, .ignore, and .git/info/exclude contain graphify-out/ before indexing (preserving prompt cache warmth).
  2. Running incremental update (graphify update or full rebuild if graphify-out/graph.json is missing, using exact verified CLI syntax from Phase 2).
  3. Workspace Switching Support: Instructions to update the graph.json path argument inside ~/.gemini/config/mcp_config.json when the user switches to a different project repository.
  4. In-Memory MCP Snapshot Caveat: Explicitly note that graphify-mcp loads graph.json at process startup—so immediately after running graphify-sync mid-session, either reload MCP servers in Antigravity (Additional Options (...) > MCP Servers) or query the freshly updated graphify-out/graph.json directly via the graphify CLI for instant up-to-date results.
  5. Optional lightweight .git/hooks/post-commit / post-merge background sync snippet (only install git hooks if the user explicitly asks).

### Phase 6: End-to-End Verification & Summary
1. Verify graphify binary, graphify-mcp binary, graphify-out/graph.json, valid mcp_config.json, and both SKILL.md files (graphify and graphify-sync).
2. Run one real test query against the freshly generated local graph.json and show the output.
3. Present a concise summary of everything installed, where each file lives, and 3 example prompts I can use right away.
</execution_plan>
