# Installation & Setup Guide

Step-by-step instructions to get momo-kioku running on your Mac.

## Prerequisites

- macOS 13.0 or later
- Xcode Command Line Tools (for git and compiling FastFindApp)
- OpenClaw with Total Recall skill installed

### Verify Prerequisites

```bash
# Check macOS version
sw_vers

# Check git
git --version

# Check OpenClaw
openclaw gateway status
```

---

## Installation Steps

### 1. Clone the Repository

```bash
cd ~/Projects
git clone https://github.com/rdreilly58/momo-kioku.git
cd momo-kioku
```

### 2. Install FastFindApp

#### Option A: Pre-Built Binary (Recommended)

```bash
# Copy the pre-built app to Applications
cp -r FastFindApp/build/Build/Products/Release/FastFindApp.app ~/Applications/

# Launch it
open ~/Applications/FastFindApp.app
```

The menu bar icon should appear immediately.

#### Option B: Build from Source

```bash
cd FastFindApp

# Install XcodeGen (if not already installed)
brew install xcodegen

# Generate Xcode project
xcodegen generate

# Build the app
xcodebuild -scheme FastFindApp -configuration Release build

# Install
cp -r build/Build/Products/Release/FastFindApp.app ~/Applications/

# Launch
open ~/Applications/FastFindApp.app
```

### 3. Set Up CLI Tools

```bash
# Copy fast-find.sh to your scripts directory
cp scripts/fast-find.sh ~/.openclaw/workspace/scripts/
chmod +x ~/.openclaw/workspace/scripts/fast-find.sh

# Copy Python indexer
cp scripts/index_files_for_memory.py ~/.openclaw/workspace/scripts/
chmod +x ~/.openclaw/workspace/scripts/index_files_for_memory.py

# Verify installation
bash ~/.openclaw/workspace/scripts/fast-find.sh "test" 5
```

### 4. Configure Total Recall (Observer & Reflector)

The cron jobs should already be set up in your OpenClaw environment. Verify:

```bash
# Check if cron jobs exist
crontab -l | grep "observer-agent\|reflector-agent"

# If not, add them manually
crontab -e

# Add these lines:
*/15 * * * * OPENCLAW_WORKSPACE=/Users/rreilly/.openclaw/workspace bash /Users/rreilly/.openclaw/workspace/skills/total-recall/scripts/observer-agent.sh >> /Users/rreilly/.openclaw/workspace/logs/observer.log 2>&1
0 * * * * OPENCLAW_WORKSPACE=/Users/rreilly/.openclaw/workspace bash /Users/rreilly/.openclaw/workspace/skills/total-recall/scripts/reflector-agent.sh >> /Users/rreilly/.openclaw/workspace/logs/reflector.log 2>&1
```

### 5. Configure Memory Backend

Update `~/.openclaw/config.json` to enable hybrid memory search:

```bash
# Edit the config
nano ~/.openclaw/config.json

# Add or update the memorySearch section under agents.defaults:
"memorySearch": {
  "enabled": true,
  "provider": "local",
  "model": "sentence-transformers/all-MiniLM-L6-v2",
  "local": {
    "modelPath": "sentence-transformers/all-MiniLM-L6-v2",
    "modelCacheDir": "~/.openclaw/workspace/venv/lib/python3.11/site-packages"
  },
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
```

### 6. Verify Installation

```bash
# Check FastFindApp is running
ps aux | grep FastFindApp

# Check Observer logs
tail ~/.openclaw/workspace/logs/observer.log

# Check memory/observations
tail ~/.openclaw/workspace/memory/observations.md

# Test fast-find.sh
bash ~/.openclaw/workspace/scripts/fast-find.sh "Documents" 10

# Test memory search
memory_search "What files did I work on recently?"
```

---

## Post-Installation

### Launch FastFindApp on Startup

FastFindApp should auto-launch at login via LaunchAgent. To verify or manage:

```bash
# Check LaunchAgent
ls ~/Library/LaunchAgents/ | grep -i fastfind

# If needed, create one:
# Edit ~/Library/LaunchAgents/com.yourname.FastFindApp.plist
```

### Grant Accessibility Permission (if needed)

If FastFindApp prompts for Accessibility permission:

1. Go to **System Settings → Privacy & Security → Accessibility**
2. Find "FastFindApp" and toggle **ON**
3. This allows the global hotkey (⌘⇧F) to work system-wide

### Configure Indexed Directories

Edit `scripts/index_files_for_memory.py` and update `target_directories`:

```python
target_directories = [
    os.path.expanduser("~/Documents"),
    os.path.expanduser("~/Projects"),
    os.path.expanduser("~/notes"),
    # Add more as needed:
    os.path.expanduser("~/Research"),
    os.path.expanduser("~/Archive"),
]
```

Then restart the Observer:

```bash
bash ~/.openclaw/workspace/skills/total-recall/scripts/observer-agent.sh
```

---

## Troubleshooting Installation

### FastFindApp Won't Launch

```bash
# Check for errors
open ~/Applications/FastFindApp.app
# Look for error messages in the menu bar

# Try launching from Terminal for error output
~/Applications/FastFindApp.app/Contents/MacOS/FastFindApp

# Verify code signing
codesign -v ~/Applications/FastFindApp.app
```

### Cron Jobs Not Running

```bash
# Check if cron has permissions
ls -la /var/db/launchd.d/ | grep cron

# On macOS 10.15+, grant Terminal Full Disk Access:
# System Settings → Privacy & Security → Full Disk Access → Add Terminal

# Verify environment variables
env | grep OPENCLAW_WORKSPACE

# Manually trigger observer to test
OPENCLAW_WORKSPACE=/Users/rreilly/.openclaw/workspace bash /Users/rreilly/.openclaw/workspace/skills/total-recall/scripts/observer-agent.sh
```

### Memory Search Not Working

```bash
# Check config.json syntax
jq . ~/.openclaw/config.json

# Verify memory backend is enabled
grep -A 10 "memorySearch" ~/.openclaw/config.json

# Restart OpenClaw gateway
openclaw gateway restart

# Test with a simple query
memory_search "test"
```

### Files Not Indexed

```bash
# Manually trigger indexer
python3 ~/.openclaw/workspace/scripts/index_files_for_memory.py | head -20

# Check observer logs
tail -50 ~/.openclaw/workspace/logs/observer.log

# Verify target directories exist and are readable
ls -la ~/Documents ~/Projects ~/notes

# Check file permissions
find ~/Documents -type f -exec ls -l {} \; | head -10
```

---

## Uninstall

To remove momo-kioku:

```bash
# Remove the app
rm -rf ~/Applications/FastFindApp.app

# Remove cron jobs
crontab -e
# Delete the observer-agent and reflector-agent lines

# Remove scripts (optional)
rm ~/.openclaw/workspace/scripts/fast-find.sh
rm ~/.openclaw/workspace/scripts/index_files_for_memory.py

# Remove repository
rm -rf ~/Projects/momo-kioku
```

---

## Support

For issues or questions during setup:

1. Check the [Troubleshooting section in README.md](README.md#-troubleshooting)
2. Review logs in `~/.openclaw/workspace/logs/`
3. Open a GitHub issue with:
   - macOS version (`sw_vers`)
   - Error messages
   - Steps to reproduce

Happy indexing! 🍑
