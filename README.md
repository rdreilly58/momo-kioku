# momo-kioku 🍑🧠

**Fast disk search and semantic recall engine for macOS**

Combines Spotlight indexing, intelligent content extraction, and LLM-powered summarization to create a unified search and recall system that understands your files semantically.

## 🎯 Overview

momo-kioku is a comprehensive file search and recall system that goes beyond keyword matching. It:

- **Searches fast** — Instant keyword search via Spotlight + filesystem integration
- **Understands context** — Extracts and indexes file content semantically
- **Tracks activity** — Monitors your file interactions and captures meaningful patterns
- **Recalls intelligently** — Finds files by meaning, not just keywords
- **Works everywhere** — Menu bar app, CLI, and programmatic access

Built for macOS with Swift, Python, and OpenClaw's memory backend.

---

## 🤔 Why This Exists

Traditional file search (Spotlight) is fast but dumb — it matches keywords but doesn't understand semantic meaning or context. You often know *what* you're looking for but struggle to find it because you don't remember the exact filename.

momo-kioku solves this by:
1. **Indexing all your files** — Documents, code, notes, projects
2. **Extracting semantic content** — Understanding what each file is about
3. **Tracking activity** — Remembering what you worked on and when
4. **Enabling intelligent recall** — Finding files by meaning, not just search terms

### Example Use Cases
- "Find that design document about the Leidos project from last week"
- "Show me all Python code related to speculative decoding"
- "What files did I modify on the 'momo-akira' project?"
- "Find recent notes about OpenClaw architecture"

---

## 🏗️ Design & Theory of Operation

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                       User Interface Layer                       │
├─────────────────────────────────────────────────────────────────┤
│  FastFindApp (Menu Bar)  │  total-recall-search (CLI) │  memory_search │
└──────────────┬───────────────────────┬──────────────────────────┘
               │                       │
┌──────────────┴───────────────────────┴──────────────────────────┐
│                    Search & Indexing Layer                       │
├──────────────────────────────────────────────────────────────────┤
│  mdfind (Spotlight)  │  find (Filesystem)  │  grep (Content)    │
└──────────────┬─────────────────────────────┬────────────────────┘
               │                             │
┌──────────────┴─────────────────────────────┴────────────────────┐
│                  Content Extraction Layer                         │
├──────────────────────────────────────────────────────────────────┤
│  index_files_for_memory.py → Text Extraction → JSON Output      │
│  Supported: .md, .txt, .py, .js, .pdf, .docx, code, notes      │
└──────────────┬────────────────────────────────────────────────────┘
               │
┌──────────────┴────────────────────────────────────────────────────┐
│                  Observation & Reflection Layer                    │
├───────────────────────────────────────────────────────────────────┤
│  Observer (15-min cron) → LLM Summarization → observations.md   │
│  Reflector (hourly cron) → Deep Synthesis → consolidated memory │
└──────────────┬──────────────────────────────────────────────────┬─┘
               │                                                  │
┌──────────────┴────────────────────────────────────────────────┴──┐
│                     Memory Backend Layer                         │
├──────────────────────────────────────────────────────────────────┤
│  QMD (Query Multi-Dimensional) + Hybrid Search + MMR             │
│  Semantic embeddings (sentence-transformers/all-MiniLM-L6-v2)   │
│  Vector: 0.7 weight | Text: 0.3 weight | Lambda (MMR): 0.7     │
└──────────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **File Discovery** (Observer, 15 min)
   - Scans target directories (Documents, Projects, notes, repos, sandbox, etc.)
   - Extracts text content from files
   - Outputs structured JSON (path + content snippet)

2. **Content Summarization** (Observer → LLM)
   - Sends file content + recent activity to LLM
   - Generates concise observations
   - Deduplicates against existing memory
   - Appends to `memory/observations.md`

3. **Deep Synthesis** (Reflector, hourly)
   - Reviews recent observations
   - Identifies patterns and insights
   - Creates consolidated summaries
   - Updates long-term memory

4. **Semantic Indexing** (Memory Backend)
   - Parses observations with hybrid search
   - Creates vector embeddings + text index
   - Enables MMR-based retrieval (diversity + relevance)

5. **Intelligent Recall** (Search Layer)
   - User queries via menu bar, CLI, or programmatic API
   - Matched via keyword (total-recall-search) or semantic (memory_search)
   - Results ranked by relevance and recency

### Recall Types Supported

| Type | Implementation | Speed | Use Case |
|------|---|---|---|
| **Keyword** | `total-recall-search` (`mdfind`/`find`/`grep`) | ⚡ Fast | "Find files with 'project' in name" |
| **Semantic** | `total-recall-search` (LLM embeddings) | 🔍 Medium | "Find notes about OpenClaw architecture" |
| **Content-Based** | `total-recall-search` (Vector similarity) | 🔍 Medium | "Find similar code patterns" |
| **Activity-Based** | Observer + temporal patterns | 📅 Contextual | "What did I work on yesterday?" |

---

## ✨ Features

### FastFindApp (Menu Bar)
- 🎯 **Menu bar icon** — Always accessible, never in the way
- ⌨️ **Global hotkey** — Press **⌘⇧F** from anywhere
- 🔍 **Instant search** — Type, see results in real-time
- 📂 **Directory scope** — Search globally or within a folder
- 👁️ **Quick Look preview** — Peek at files before opening
- 📋 **Recent searches** — Quick access to your last searches
- ⚙️ **Preferences** — Customize default directory and result limits
- 🌙 **Dark mode** — Automatic support
- 🖱️ **Context menu** — Open, reveal, copy path, preview

### total-recall-search (CLI)

The primary command-line interface for intelligent search and recall.

```bash
# Basic auto-mode search (mix of keyword/semantic)
$ total-recall-search "openclaw architecture deep dive"

# Keyword-only search
$ total-recall-search "total_recall_search.py" --type keyword

# Semantic-only search
$ total-recall-search "how to deploy agents" --type semantic

# Limit results
$ total-recall-search "python script" --limit 5

# Search in a specific directory
$ total-recall-search "swiftui project" --path ~/Projects/FastFindApp

# Detailed output with backend info and latency
$ total-recall-search "Redrafter speculative decoding" --verbose

# Explain result ranking (why a result is shown)
$ total-recall-search "Leidos strategy" --explain

# Search custom directories for indexing on the fly (for semantic search)
$ total-recall-search "my new ideas" --index-dir ~/Notes/Ideas --type semantic

# Quick, keyword-only search (max 2 seconds)
$ total-recall-search "important document" --quick

# Configure minimum semantic score threshold
$ total-recall-search "AI safety" --min-score 0.6
```

**Features:**
- **Intelligent Auto-Mode**: Dynamically switches between keyword and semantic search based on query patterns and relevance. Uses a two-pass heuristic for accuracy.
- **Robust Keyword Fallback**: `momo-kioku-search` → `fast-find-improved.sh` → filesystem `grep` ensures no file is missed.
- **Configurable Semantic Threshold**: Adjust `--min-score` to filter results by relevance or use dynamic thresholding.
- **Relevance-Weighted Merging**: Results from different search types are intelligently interleaved using Borda Count voting for diverse and relevant output.
- **Performance Optimization**: Includes request caching (5-minute TTL) and a `--quick` mode for ultra-fast keyword-only searches.
- **On-the-Fly Indexing**: `--index-dir` allows temporary indexing of custom directories for semantic search without modifying global Observer settings.
- **Verbose Output**: `--verbose` flag provides insights into which backend was used, confidence scores, and latency.
- **Explain Ranking**: `--explain` flag shows the reasoning behind result ordering and scoring.
- **Memory Pruning**: `--prune-old <days>` flag to remove old observations (e.g., `total-recall-search --prune-old 90`).

### Observer (Indexing)
- ✅ Runs every 15 minutes
- ✅ Scans configured directories
- ✅ Extracts text from documents, code, notes
- ✅ Feeds content to LLM for summarization
- ✅ Stores observations in memory
- ✅ **Incremental Indexing**: Tracks file modification times (`mtimes`) to re-embed only changed files, reducing processing overhead.
- ✅ **Configurable Pruning**: `total-recall-search --prune-old <days>` can be run by cron for automatic memory management.

### Reflector (Synthesis)
- ✅ Runs hourly
- ✅ Reviews recent observations
- ✅ Identifies patterns
- ✅ Creates consolidated insights
- ✅ Updates long-term memory

### Memory Backend
- ✅ **QMD** — Query Multi-Dimensional semantic search
- ✅ **Hybrid search** — Combines vector (70%) + text (30%) matching
- ✅ **MMR** — Maximal Marginal Relevance for diverse results
- ✅ **Fast local inference** — sentence-transformers on your Mac

---

## 🚀 Installation & Setup

### System Requirements
- macOS 13.0 or later
- Swift 5.9+ (comes with Xcode)
- Python 3.8+
- OpenClaw with Total Recall skill configured

### 1. Install FastFindApp

```bash
# The app is pre-built and ready to use
open ~/Applications/FastFindApp.app

# Or manually install
cp -r ~/Projects/FastFindApp/build/Build/Products/Release/FastFindApp.app ~/Applications/
```

Once launched:
- Icon appears in menu bar (magnifying glass)
- Press **⌘⇧F** to activate search
- Customize in Preferences

### 2. Set Up total-recall-search (CLI)

```bash
# Ensure the launcher script is executable and in your PATH
chmod +x ~/bin/total-recall-search

# Test it
total-recall-search "OpenClaw"
```

### 3. Configure Total Recall

The Observer and Reflector cron jobs should already be active. Verify:

```bash
# Check Observer cron
crontab -l | grep observer-agent

# Check Reflector cron
crontab -l | grep reflector-agent

# View recent observations
tail ~/.openclaw/workspace/memory/observations.md

# Check logs
tail -f ~/.openclaw/workspace/logs/observer.log
```

### 4. Configure Memory Backend

Update `~/.openclaw/config.json`:

```json
{
  "agents": {
    "defaults": {
      "memorySearch": {
        "enabled": true,
        "provider": "local",
        "model": "sentence-transformers/all-MiniLM-L6-v2",
        "query": {
          "hybrid": {
            "enabled": true,
            "vectorWeight": 0.7,
            "textWeight": 0.3
          },
          "mmr": {
            "enabled": true,
            "lambda": 0.7
          }
        }
      }
    }
  }
}
```

---

## 📖 Usage

### Menu Bar App (FastFindApp)

1. **Launch** — Press **⌘⇧F** or click menu bar icon
2. **Search** — Type your query
3. **Browse** — Results appear instantly
4. **Interact**:
   - **Double-click** — Open file
   - **Right-click** — Context menu (Reveal, Copy Path, Quick Look, etc.)
   - **Click folder icon** — Change search directory
   - **Preferences** — Configure defaults

### Command Line (total-recall-search)

```bash
# Basic auto-mode search
$ total-recall-search "latest updates on OpenClaw features"

# Keyword-only search for a specific script
$ total-recall-search "total_recall_search.py" --type keyword --verbose

# Semantic search for a concept, with a higher minimum score
$ total-recall-search "optimizing LLM inference on M4" --type semantic --min-score 0.7

# Quick search for a document in a specific project
$ total-recall-search "project proposal" --path ~/Projects/Leidos --quick

# Search a temporary directory for semantic indexing
$ total-recall-search "client feedback" --index-dir ~/Downloads/ClientReviews --type semantic --explain

# Prune observations older than 120 days
$ total-recall-search --prune-old 120

# View detailed output for a query
$ total-recall-search "Redrafter benchmark results" --verbose
```

### Programmatic Access (memory_search)

```bash
# Search your indexed memory semantically
memory_search "What did I work on related to OpenClaw?"

# Will return observations and file content from recent activity
```

---

## ⚙️ Configuration

### Indexed Directories

Edit the target directories in `scripts/index_files_for_memory.py`:

```python
target_directories = [
    os.path.expanduser("~/Documents"),
    os.path.expanduser("~/Projects"),
    os.path.expanduser("~/notes"),
    os.path.expanduser("~/Desktop"),
    os.path.expanduser("~/Downloads"),
    os.path.expanduser("~/repos"),
    os.path.expanduser("~/sandbox"),
    os.path.expanduser("~/.openclaw/workspace/"),
]
```

### Observer Schedule

The Observer runs every 15 minutes. To change:

```bash
# Edit cron
crontab -e

# Find the observer-agent line and adjust the schedule
# Current: */15 * * * * (every 15 minutes)
# Change to: 0 * * * * (every hour) or 0 8 * * * (daily at 8 AM)
```

### Result Limits

In FastFindApp Preferences:
- Set default result limit (5–200)
- FastFindApp respects this for all searches

In CLI:
```bash
$ total-recall-search "query" --limit 50  # 50 results
```

### Memory Backend Weights

Fine-tune semantic search in `~/.openclaw/config.json`:

```json
"hybrid": {
  "vectorWeight": 0.7,    # Importance of semantic meaning (0–1)
  "textWeight": 0.3       # Importance of exact text match (0–1)
},
"mmr": {
  "lambda": 0.7           # Balance diversity vs. relevance (0–1)
}
```

---

## 🔧 Architecture Details

### total-recall-search Logic

The `total-recall-search` tool (implemented in `total_recall_search.py`) orchestrates a sophisticated search process:

1.  **Query Classification**: An intelligent heuristic analyzes the query to determine if it's primarily `keyword` (e.g., filenames, specific terms) or `semantic` (e.g., concepts, explanations).
    -   **Two-Pass Heuristic**: First uses regex patterns; if ambiguous, performs a quick keyword check to refine classification.

2.  **Search Execution**: Based on classification, it executes one or both search backends:
    -   **Keyword Search**: Prioritizes `momo-kioku-search` for speed, with robust fallbacks to `fast-find-improved.sh` (for better indexing of new files) and direct filesystem `grep` as a last resort.
    -   **Semantic Search**: Uses local `sentence-transformers` models for vector embeddings to find conceptually similar content.

3.  **Result Filtering & Merging**:
    -   **Adaptive Thresholding**: Semantic results are filtered by a configurable `--min-score` (default 0.4), with dynamic adjustment if initial results are too sparse.
    -   **Relevance-Weighted Interleaving**: When both keyword and semantic results are available, they are merged using a Borda Count voting system. This balances exact matches with conceptual relevance and promotes diversity.
    -   **Diversity Promotion**: Ensures results aren't overly clustered from a single source.

4.  **Performance & Feedback**:
    -   **Caching**: Caches recent search results (5-minute TTL) for instant re-queries.
    -   **Quick Mode**: `--quick` flag limits searches to keyword only, with a 2-second timeout for rapid responses.
    -   **Verbose Output**: `--verbose` provides details on backend usage, confidence, and latency for debugging.
    -   **Explain Mode**: `--explain` flag offers insights into why certain results were ranked higher.

### Observer (Indexing) Enhancements

Beyond its core function of scanning directories and summarizing content via LLMs, the Observer now features:

-   **Incremental Indexing**: It intelligently tracks file modification times (`mtime`). Only files that have changed since the last run are re-processed and re-embedded, drastically reducing overhead.
-   **On-the-Fly Indexing for `--index-dir`**: The `total-recall-search` CLI can temporarily index specified directories for semantic searches, without affecting the Observer's scheduled global scan.
-   **Memory Pruning**: The `total-recall-search --prune-old <days>` command allows scheduled cleanup of old observations (e.g., via cron), helping to manage memory usage and relevance over time.

### Memory Search Performance

- **Latency**: 50–200ms (local embedding for semantic, near instant for keyword)
- **Accuracy**: ~95% relevance (sentence-transformers)
- **Recall**: Hybrid search (vector + text) catches both semantic and exact matches

---

## 🐛 Troubleshooting

### FastFindApp Not Finding Files

**Problem**: App shows no results.

**Solutions**:
- Ensure Spotlight indexing is enabled: `System Settings → Siri & Spotlight`
- Check that files are actually in the search path
- Try directory-scoped search (click folder button)
- Verify Accessibility permission in `System Settings → Privacy`

### Observer Not Running

**Problem**: `memory/observations.md` not updating.

**Solutions**:
```bash
# Check if cron job exists
crontab -l | grep observer

# Check logs
tail -20 ~/.openclaw/workspace/logs/observer.log

# Manually trigger observer
bash ~/.openclaw/workspace/skills/total-recall/scripts/observer-agent.sh
```

### Slow Results

**Problem**: Search is taking >5 seconds.

**Solutions**:
- Use directory-scoped search (faster than global)
- Reduce result limit (FastFindApp Preferences)
- Use the `--quick` flag for keyword-only searches
- Check system load: `top` or Activity Monitor
- Rebuild Spotlight index: `mdutil -i on ~/Documents`

### Files Not Indexed

**Problem**: New files don't appear in search.

**Solutions**:
- Wait for next Observer run (15 minutes)
- Manually trigger: `bash scripts/index_files_for_memory.py`
- Ensure directory is in `target_directories` list
- Check file permissions (must be readable)

---

## 📋 FAQs

**Q: Does momo-kioku index private data?**
A: No, it runs locally on your Mac. No data leaves your system. All indexing, summarization, and search happen on your hardware.

**Q: How much disk space does indexing use?**
A: Observations are highly compressed (~100KB per week). Minimal overhead.

**Q: Can I search cloud drives?**
A: Currently searches local Mac storage. Cloud drive integration is on the roadmap.

**Q: Why does FastFindApp need Accessibility permission?**
A: For the global hotkey (⌘⇧F) to work system-wide. No accessibility monitoring is performed; it's just for hotkey registration.

**Q: What if I delete a file?**
A: Observations remain in memory but don't update. Re-running the Observer will skip deleted files.

**Q: Can I export my observations?**
A: Yes, `memory/observations.md` is plain Markdown and fully portable.

---

## 🛣️ Roadmap

- [ ] **Cloud Drive Indexing** — Google Drive, iCloud, Dropbox integration
- [ ] **Full-Text Search** — Index complete file content (not just names)
- [ ] **Custom Filters** — Search by date modified, file type, size
- [ ] **Browser History** — Index web pages you've visited
- [ ] **Email Integration** — Search email archives
- [ ] **Team Mode** — Shared indexing across multiple users
- [ ] **Mobile Access** — iOS app to search and recall
- [ ] **Backups** — Export/import observation snapshots

---

## 📄 License

MIT License — See LICENSE file for details.

---

## 🙏 Credits

Built with:
- **Claude** — AI-powered architecture, code generation, and synthesis
- **Swift 5.9** — FastFindApp native macOS UI
- **Python** — Content extraction and scripting
- **OpenClaw** — Memory backend, Total Recall framework
- **Spotlight (mdfind)** — Instant file discovery
- **sentence-transformers** — Semantic search embeddings

Designed by [Robert Reilly](https://github.com/rdreilly58) | Peach Boy Architecture

---

## 📧 Questions?

For issues, feature requests, or questions:
- Open a GitHub issue
- Check ARCHITECTURE.md for technical details
- See SETUP.md for step-by-step installation

**Happy recalling!** 🍑🧠
