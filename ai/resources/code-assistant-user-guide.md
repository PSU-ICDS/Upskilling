---
layout: default
title: ICDS AI Code Assistant and Jupyter AI
description: How to start Claude Code, OpenCode and Jupyter AI on Roar Collab with the ICDS-hosted language models, from Open OnDemand or from a terminal.
nav_order: 3
---

# ICDS AI Code Assistant and Jupyter AI

Two Open OnDemand apps provide AI assistants on Roar Collab compute nodes:

* **ICDS AI Code Assistant**: Claude Code or OpenCode in a terminal window. The same assistant is also available from an SSH (Secure Shell) terminal, without Open OnDemand.
* **ICDS Jupyter AI**: JupyterLab with an AI chat panel and the `%%ai` notebook command.

Both are connected to the large language models (LLMs) hosted by ICDS at `https://ai.hpc.psu.edu:4000`.

## Contents

- [Before you start](#before-you-start)
- [Code Assistant in Open OnDemand](#code-assistant-in-open-ondemand)
- [Code Assistant from a terminal](#code-assistant-from-a-terminal)
- [Jupyter AI](#jupyter-ai)
- [Files, folders and the API key](#files-folders-and-the-api-key)

## Before you start

* An ICDS AI application programming interface (API) key is required. The key looks like `sk-...`. To request one, email [icds@psu.edu](mailto:icds@psu.edu).
* During the pilot, only Level 1 data should be used. See [Data privacy and storage](api-user-guide.md#data-privacy-and-storage) in the AI API Access guide.

## Code Assistant in Open OnDemand

1. Log in to the [Open OnDemand portal](https://portal.hpc.psu.edu/).
2. Open the [My Interactive Sessions page](https://portal.hpc.psu.edu/pun/sys/dashboard/batch_connect/sessions) and select **ICDS AI Code Assistant** under **Shared Apps** in the left sidebar.
3. Fill out the form:
   * **Code assistant**: Claude Code, OpenCode, or a terminal with both tools configured.
   * **Model**: the ICDS model to use. Another model name can be entered in **Other model name**.
   * **ICDS AI API key**: the key. If the field is left blank, a saved key is used. If no key is saved, the key is requested in the terminal.
   * **Remember this key**: saves the key for later sessions.
   * **Working folders**: the folders available to the assistant, separated by `;`, for example `~/project; /storage/group/abc/default/data`. The first folder is used as the starting folder. Folders that are not listed are not visible to the assistant. A whole home, `/storage/work` or `/scratch` folder cannot be listed, but a folder inside them can. If the field is left blank, a private folder, `~/icds-ai/home`, is used.
   * **Account**, **Partition**, **Number of hours**, **Number of cores**, **Memory**: as for other Roar apps. Jobs in the `interactive` partition are usually started soonest (limit: one job per user).

   ![Launch form of the ICDS AI Code Assistant app, with the Code assistant, Model, API key and Working folders fields](../../assets/icds-ai-apps/code-assistant-form.png)

4. Click **Launch**. When the status changes to **Running**, click **Open Code Assistant Terminal**.

   ![Session card in My Interactive Sessions with the Open Code Assistant Terminal button](../../assets/icds-ai-apps/code-assistant-session.png)

5. The key is checked and the assistant is started. If Claude Code asks whether to trust the folder or to use the detected API key, choose **Yes**.
6. Type a request at the prompt and press Enter. New files, file changes and commands are shown for approval before they are applied.

   ![Claude Code in the browser terminal after writing and testing a Python script](../../assets/icds-ai-apps/code-assistant-claude.png)

7. Closing the browser tab does not end the session. To return, click **Open Code Assistant Terminal** again. To end the session, click **Cancel** on the session card. Credits are charged until the session is ended or its time is used up.

## Code Assistant from a terminal

The same assistant can be started from a login node, without a web browser.

1. Connect to Roar Collab with SSH, for example `ssh <userid>@submit.hpc.psu.edu`, or with PuTTY on Windows.
2. Enter `icds-code-assistant`. A menu of sessions is shown.

   ![Sessions menu of icds-code-assistant with New, Refresh, Help and Quit](../../assets/icds-ai-apps/terminal-menu.png)

3. Select **New**. The form has the same settings as the Open OnDemand form. Select a setting to change it, then select **Launch**. If **API key** is left blank, a saved key is used, or the key is requested when the session starts.

   ![New session form of icds-code-assistant with the same settings as the web form](../../assets/icds-ai-apps/terminal-form.png)

4. Once the job has started, the terminal is connected to Claude Code or OpenCode.

Keys and commands:

* In the menus, the arrow keys are used to move, Enter to select and Tab to reach the buttons. Menus are not closed with Esc; select **Back** or **Quit** instead.
* With **F12**, the terminal is disconnected and the session is kept. Closing the terminal window has the same effect.
* `icds-code-assistant attach` reconnects the terminal to a session.
* `exit`, typed in the shell shown after the assistant is closed, ends the session and its job.
* `icds-code-assistant list` shows your sessions, `icds-code-assistant stop <job ID>` ends one, and `icds-code-assistant help` lists all options.

## Jupyter AI

1. On the [My Interactive Sessions page](https://portal.hpc.psu.edu/pun/sys/dashboard/batch_connect/sessions), select **ICDS Jupyter AI** under **Shared Apps**.
2. Fill out the form:
   * **Python environment**: a temporary conda environment (packages added during the session are discarded at the end), a persistent environment kept in the folder given below it, or one of the read-only RISE environments with PyTorch, TensorFlow or data science packages.
   * **Default AI model**, **ICDS AI API key**, **Remember this key**: as for the Code Assistant. The key field may be left blank only when a key is saved.
   * **Notebook folders**: as **Working folders** above.
   * **GPU**: select the `standard` partition, check **Enable advanced Slurm options**, and add `--gres=gpu:a100:1` (or `a40`, `v100`, `p100`).

   ![Launch form of the ICDS Jupyter AI app with the Python environment and Default AI model fields](../../assets/icds-ai-apps/jupyter-ai-form.png)

   The advanced options box is pre-filled with `--time=48:00:00`. That value overrides **Number of hours**, and a job is not started if its whole time limit costs more than the credits left. Change it to the hours needed, for example `--time=4:00:00`, or leave the advanced options unchecked when no GPU is needed.

3. Click **Launch**, then **Connect to Jupyter AI** when the session is running.
4. To chat, click the chat icon in the left sidebar, then **+ New chat**. Below the message box, choose who answers: **Jupyternaut**, **Claude** (Claude Code) or **OpenCode**.

   ![Chat persona menu with Claude, OpenCode, Jupyternaut and No one](../../assets/icds-ai-apps/jupyter-ai-personas.png)

   Jupyternaut can add cells to an open notebook and execute them:

   ![Jupyternaut chat beside a notebook, with a cell it added and the scatter plot the cell produced](../../assets/icds-ai-apps/jupyter-ai-chat.png)

5. In a notebook, a cell that starts with `%%ai` is sent to the default model, and the answer is shown below the cell. A different model can be named on the first line, for example `%%ai gpt-oss-20b`.

   ![Notebook cell with the %%ai command and the model's answer](../../assets/icds-ai-apps/jupyter-ai-magic.png)

6. To end the session, select **File > Shut Down**, or click **Cancel** on the session card.

## Files, folders and the API key

* The apps can see only the folders listed on the form, plus the private folder `~/icds-ai/home`. That folder is shared by all sessions of both apps and the terminal command, so chats, notebooks and settings are kept between sessions.
* A key saved with **Remember this key** is stored in `~/.config/icds-ai/api_key`, readable only by you. To replace it, enter a new key on the form and check **Remember this key**. To remove it, delete that file.
* Do not paste the API key into a chat or a prompt.
