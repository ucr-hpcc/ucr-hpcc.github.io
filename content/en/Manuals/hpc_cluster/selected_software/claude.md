---
linkTitle: "Claude Code"
title: "Claude Code Usage on HPCC"
type: docs
weight: 1
---

## What is Claude Code?

[Claude Code](https://code.claude.com/docs/en/overview) is an AI coding assistant from Anthropic. It can read your code, edit files, run commands, and help with tasks such as writing scripts, debugging, and explaining unfamiliar code. It can be used from a terminal or from inside VSCode.

The sections below explain how to install and use Claude Code on the cluster. For full documentation, see the official [Claude Code docs](https://code.claude.com/docs/en/overview).

### Requirements

* A paid Claude account (Pro, Max, Team, or Enterprise) or an Anthropic Console (API) account. The free Claude.ai plan does not include Claude Code.
* A web browser on your local machine to complete the login.

### Please use a compute node

Claude Code runs commands and can use a fair amount of CPU and memory while it works. Please do **not** run it on a head node. Start an interactive session first, and run Claude Code inside that session:

```sh
srun -p epyc -t 5:00:00 --pty -c 4 --mem=8g bash -l  # Customize as needed
```

More information about interactive jobs can be found on our [Managing Jobs](https://hpcc.ucr.edu/manuals/hpc_cluster/jobs/#interactive-submission) page.

## Installing Claude Code

Claude Code is installed in your own home directory, so no administrator access is needed. Run the native installer from the cluster:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

The installer does not show progress while it downloads, so give it a minute. It installs the `claude` command into `~/.local/bin`. Once it finishes, open a new terminal (or run `bash -l`) and check the install:

```sh
claude --version
```

If the command is not found, make sure `~/.local/bin` is on your `PATH`:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

The native install updates itself in the background. You can also update by hand with `claude update`, or check for problems with `claude doctor`.

> Note: Claude Code can also be installed with `npm install -g @anthropic-ai/claude-code@latest`, which requires Node.js 22 or later. Never use `sudo` with this command. The native installer above is recommended.

## Using Claude Code in the Terminal

### Starting a session

From your interactive session, change into your project directory and start Claude Code:

```sh
cd ~/bigdata/my_project
claude
```

Claude Code works on the files in the directory it is started from, so always start it from the folder you want it to work in.

### Logging in

The first time you run `claude`, it will ask you to log in. Because the cluster has no web browser, Claude Code will print a login URL. Copy that URL into the browser on your local machine, sign in, and, if asked, paste the code shown in your browser back into the terminal. You only need to do this once; the login is saved in your home directory.

You can log in again or switch accounts at any time with the `/login` command inside Claude Code.

### Basic usage

Type a request in plain language and press `Enter`. For example:

```
explain what the scripts in this folder do
```

```
write a Slurm batch script that runs analysis.py on 8 cores with 16GB of memory
```

Claude Code will ask for your permission before editing files or running commands. Review each request before you accept it.

You can also start a session with a prompt, or run a single request without opening an interactive session:

```sh
claude "find and fix the bug in parse_data.py"
claude -p "summarize the errors in this log" < slurm-123456.out
```

### Useful commands

Inside a session, commands that start with `/` control Claude Code itself:

| Command | Description |
| -- | -- |
| `/help` | List available commands |
| `/login` | Log in or switch accounts |
| `/model` | Choose which Claude model to use |
| `/plan` | Have Claude make a plan before changing anything |
| `/compact` | Shrink the conversation to free up context |
| `/usage` | Show plan limits or session cost |
| `/config` | Change settings |

To leave Claude Code, type `/exit` or press `Ctrl+C` twice. When you are done, remember to `exit` your interactive `srun` session as well.

A full list of commands and options is in the [CLI reference](https://code.claude.com/docs/en/cli-reference).

### Using Claude Code with tmux

[Tmux](https://hpcc.ucr.edu/manuals/hpc_cluster/terminalide/#tmux-virtual-terminal-multiplexer) works well with Claude Code. A useful layout is a vertical split, with Claude Code on the left and a regular terminal on the right. You can then check files, look at output, or watch your jobs while Claude Code works. Because tmux sessions are persistent, Claude Code also keeps running if your connection to the cluster drops, and you can re-attach later.

Following our [tmux guidelines](https://hpcc.ucr.edu/manuals/hpc_cluster/terminalide/#important-considerations-for-virtual-tmux-sessions), start tmux on the head node and run `srun` from inside it:

1. Start tmux on the head node (or use `tmux a` to attach to an existing session):

    ```sh
    tmux
    ```

2. In the first pane, start an interactive session on a compute node, then start Claude Code in your project directory:

    ```sh
    srun -p epyc -t 5:00:00 --pty -c 4 --mem=8g bash -l  # Customize as needed
    cd ~/bigdata/my_project
    claude
    ```

3. Split the window vertically with `Ctrl-a %` (or `Ctrl-b %` if you use the default tmux prefix). A new terminal pane opens on the right.

4. The new pane runs on the head node. To work on the same compute node as Claude Code, find which node your job is running on and SSH to it from the right pane:

    ```sh
    squeue --me          # Find the node your srun session is running on (NODELIST column)
    ssh <nodename>       # Log in directly to that node
    ```

    For light tasks, such as checking `squeue` or viewing files, you can stay on the head node instead.

Useful key bindings for this layout:

* `Ctrl-a <left or right arrow>`: move between the Claude Code pane and the terminal pane
* `Ctrl-a z`: zoom the current pane to the full window; press again to return to the split
* `Ctrl-a d`: detach from the session, leaving Claude Code running
* `tmux a`: re-attach to the session later (log in to the same head node first)

When you are finished, exit Claude Code, then type `exit` in each pane (once to leave the `srun` session, and again to close the pane). The tmux session ends when its last pane is closed. Keep in mind that Claude Code stops when the `srun` job reaches its time limit.

For more on tmux, including setup, mouse support, and a full list of key bindings, see our [Terminal IDEs](https://hpcc.ucr.edu/manuals/hpc_cluster/terminalide/) page.

## Using Claude Code in VSCode

Claude Code has a VSCode extension that adds a chat panel, inline diffs of proposed changes, and the ability to reference files and selections directly from the editor.

### Connecting VSCode to the cluster

Please do **not** use Remote SSH to connect VSCode to the cluster, as it runs on a head node. Instead, follow our [VSCode Usage](https://hpcc.ucr.edu/manuals/hpc_cluster/selected_software/vscode/) page to start a VSCode Remote Tunnel from an interactive session on a compute node and connect to it.

### Installing the extension

Once you are connected to your tunnel:

1. Open the Extensions view (`Ctrl+Shift+X`, or `Cmd+Shift+X` on Mac).
2. Search for **Claude Code** (published by Anthropic) and install it. If VSCode asks, choose to install it on the remote tunnel so that it runs on the cluster.

The extension requires VSCode 1.94.0 or later.

### Using the extension

* Open any file and click the Claude icon (an orange starburst) at the top right of the editor. You can also open the Command Palette (`Ctrl+Shift+P`) and run **Claude Code: Open in New Tab**.
* The first time, sign in with your **Claude.ai subscription** or **Anthropic Console** account and finish the login in your browser.
* Type in the prompt box and press `Enter` to send. Use `Shift+Enter` for a new line.
* Type `@` followed by a file name to add that file to the conversation, or select lines in the editor and press `Alt+K` (`Option+K` on Mac) to reference them.
* Proposed edits are shown as diffs, which you can accept or reject.
* For a guided tour, run **Claude Code: Open Walkthrough** from the Command Palette.

The extension and the terminal `claude` command share the same login, so if you have already logged in from the terminal you will not need to log in again.

You can also simply run `claude` in VSCode's built-in terminal (`` Ctrl+` ``), as described in the terminal section above. Remember to run `bash -l` first if the terminal does not load your usual environment.

### Cleaning up

When you are finished, close VSCode, stop the tunnel on the cluster with `Ctrl+C`, and exit your interactive `srun` session.

## Things to keep in mind

* **Review before you accept.** Claude Code can make mistakes. Check file edits and commands before approving them, especially commands that delete or move data.
* **Protect sensitive data.** Your prompts and the files Claude Code reads are sent to Anthropic to be processed. Do not use Claude Code on data that you are not permitted to share with outside services, such as restricted or protected data.
* **Do not let it submit large numbers of jobs** without checking the job scripts first.
