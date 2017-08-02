###
tmux is a tool that lets you run multiple windows/tabs in one console window, share it with other users over the net, and provides another layer of isolation for your work environment.

### tmux sessions

- On my machine I use `tmux-av` for this project.

### tmux cheat-sheet

```
# Create a new session
tmux new -s av

# Attach to an existing session
tmux a -t av

# List current sessions
tmux ls

# To detach while in tmux:
ctrl-b d

# To switch panes
ctrl-b o

# To split the pane
ctrl-b "

# To kill pane
ctril-b x

# To scroll up 
ctrl-b PgUp

# To scroll down 
ctrl-b PgDown

# To list shortcuts
ctrl-b ?

# Note - do not exit from a tmux session.  Detach.
```