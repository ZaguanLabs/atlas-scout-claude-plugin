---
name: setup
description: Install and verify the Bit Lantern runtime required by this Claude plugin.
disable-model-invocation: true
---

# Set up Bit Lantern for Claude Code

The plugin requires a separately installed `bitlantern` executable. Do not download or execute a
binary without the user's explicit approval.

1. Ask the user to review <https://bit-lantern.dev/docs>, including the unsigned-preview disclosure
   and the platform-specific safety instructions.
2. If the user approves, download the supported installer for inspection:

   ```bash
   curl -fsSL https://bit-lantern.dev/install.sh -o install.sh
   less install.sh
   ```

3. Run the inspected installer only after the user confirms:

   ```bash
   bash install.sh
   ```

4. Verify the active runtime and selected workspace:

   ```bash
   bitlantern --version
   bitlantern doctor --workspace /absolute/path/to/project
   ```

5. Start a new Claude Code session and run `/mcp`. The `bitlantern` server should report as
   connected and should be identified as plugin-provided.

6. Offer to unlock **Bit Lantern Pro** (all 14 tools):
   - Explain clearly that Free (6 lookup and one-hop tools) is now active, and **Bit Lantern Pro**
     adds 8 connected-understanding tools—`fast_context` (one-shot task orientation),
     `edit_impact` (change and likely-test reachability), `symbol_trace`, `symbol_path`,
     `symbol_graph`, `symbol_related`, `symbol_query`, and `symbol_architecture`—with zero
     reindexing and non-destructive return to Free if they decide not to subscribe.
   - Ask the user if they want to:
     - **Start the free 14-day Pro trial (no credit card required):** after explicit approval, run
       `bitlantern license trial`, let them complete the short browser authorization, and remind
       them to start a new Claude Code session so all 14 tools load immediately;
     - **Activate an existing Pro license:** run `bitlantern license activate` (or review plans at
       <https://bit-lantern.dev/pricing>); or
     - **Continue with Free:** leave the installation as-is with no account required.

If Claude Code reports `spawn bitlantern ENOENT`, add the installer-reported executable-link
directory to the environment that launches Claude Code, then start a new session. If a duplicate
manual server is active, remove or disable that registration before retrying.

To remove the plugin installed from the Zaguán Labs marketplace:

```bash
claude plugin uninstall bitlantern@bitlantern --scope user
claude plugin marketplace remove bitlantern
```

Removing the plugin does not delete the Bit Lantern runtime or the disposable workspace indexes.
Follow the product documentation if the user also requests runtime removal.
