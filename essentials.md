# Tmux Essential Commands

## Prefix Key
The default prefix is `Ctrl + b` — press it before every command below.

---

## Sessions

```
tmux new -s name        # New session with a name
tmux ls                 # List all sessions
tmux attach -t name     # Attach to a session
tmux kill-session -t name  # Kill a session

prefix + d              # Detach from current session
prefix + s              # Switch between sessions (interactive)
prefix + $              # Rename current session
```

---

## Windows (like tabs)

```
prefix + c              # Create a new window
prefix + n              # Next window
prefix + p              # Previous window
prefix + 0-9            # Switch to window by number
prefix + ,              # Rename current window
prefix + w              # List all windows (interactive)
prefix + &              # Kill current window
```

---

## Panes (splits)

```
prefix + %              # Split pane vertically (left/right)
prefix + "              # Split pane horizontally (top/bottom)
prefix + Arrow keys     # Move between panes
prefix + z              # Zoom/unzoom current pane (fullscreen toggle)
prefix + x              # Kill current pane
prefix + q              # Show pane numbers (press number to switch)
prefix + {              # Swap pane with the previous one
prefix + }              # Swap pane with the next one
prefix + Space          # Toggle between pane layouts
```

---

## Resize Panes

```
prefix + Ctrl + Arrow   # Resize pane in arrow direction (hold Ctrl)
```

---

## Copy Mode (scroll)

```
prefix + [              # Enter copy mode (use arrow keys / PgUp to scroll)
q                       # Exit copy mode
Space                   # Start selection (in copy mode)
Enter                   # Copy selection (in copy mode)
prefix + ]              # Paste copied text
```

---

## Misc

```
prefix + ?              # Show all key bindings
prefix + :              # Open tmux command prompt
prefix + t              # Show a clock
```
