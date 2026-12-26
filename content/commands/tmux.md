# Tmux

## Sessions

```bash
# Start new session
tmux

# Start new session with name
tmux new -s <session-name>

# List sessions
tmux ls

# Attach to session
tmux attach -t <session-name>

# Kill session
tmux kill-session -t <session-name>
```

## Windows

```bash
# Create new window: Ctrl+b c
# Next window: Ctrl+b n
# Previous window: Ctrl+b p
# List windows: Ctrl+b w
# Rename window: Ctrl+b ,
# Kill window: Ctrl+b &
```

## Panes

```bash
# Split horizontal: Ctrl+b "
# Split vertical: Ctrl+b %
# Switch panes: Ctrl+b arrow-key
# Kill pane: Ctrl+b x
# Resize pane: Ctrl+b then arrow keys (hold Ctrl+b)
```

## Common Workflows

Add your own common workflows here...