# What is tmux?
"tmux is a software application that can be used to multiplex several virtual consoles, allowing a user to access multiple separate terminal sessions inside a single terminal window or remote terminal session."

### What does tmux look like?
https://www.google.co.uk/search?&q=tmux&tbm=isch

# How do I use tmux?
tmux isn't as simple for beginners as it may seem.

With these usages, I may refer to 'command'. This means the `ctrl + c` that you must do for some tmux commands.

To use this, simply press and hold down the `ctrl` key and the `c` key at the same time. Then, **LET GO** of both keys, and input your command arguments, then press enter.

Example usage: `ctrl + c, d`. That is pressing ctrl and c, then letting go, and pressing the d key. After this, press enter.

### Basic usage

Creating a new tmux session:
````
tmux
````
*Optional arguments: `-s <name>` - this gives your session a name.*

Exiting a tmux session:
````
'command' + d
````

Opening an existing tmux session:
0. `tmux ls`- this lists all the existing tmux sessions. Grab your id from here.
0. `tmux attach -t <id>` - this opens your session.

### Advanced usage

Splitting the screen vertically:
````
'command' + "
````

Splitting the screen horizontally;
`````
'command' + %
`````

Navigating between 'windows':
````
'command' + arrow key (on your keyboard, the ones for navigating up, down, left and right)
`````

Closing a 'window':
````
ctrl + a + d (don't let go this time in the middle)
````