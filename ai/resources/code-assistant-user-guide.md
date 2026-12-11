---
layout: default
title: ICDS AI Code Assistant
description: How to start Claude Code and OpenCode on Roar Collab with the ICDS-hosted language models, from Open OnDemand or from a terminal.
nav_order: 3
---

# ICDS AI Code Assistant

The **ICDS AI Code Assistant** is an Open OnDemand app that runs Claude Code or OpenCode in a terminal window on Roar Collab compute nodes. The same assistant is also available from an SSH (Secure Shell) terminal, without Open OnDemand. It is connected to the large language models (LLMs) hosted by ICDS at `https://ai.hpc.psu.edu:4000`.

To work in JupyterLab notebooks with an AI chat panel instead, see [ICDS Jupyter AI](jupyter-ai-user-guide.md).

For questions that apply to all ICDS AI services, such as which models to choose, privacy, and how to give feedback, see the [ICDS AI Services FAQ](faq.md).

## Contents

- [Before you start](#before-you-start)
- [Code Assistant in Open OnDemand](#code-assistant-in-open-ondemand)
- [Code Assistant from a terminal](#code-assistant-from-a-terminal)
- [Files, folders and the API key](#files-folders-and-the-api-key)
- [ICDS AI Services FAQ](faq.md) (shared across all ICDS AI services)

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

## Files, folders and the API key

* The app can see only the folders listed on the form, plus the private folder `~/icds-ai/home`. That folder is shared by all sessions of this app, the terminal command and [ICDS Jupyter AI](jupyter-ai-user-guide.md), so chats, notebooks and settings are kept between sessions.
* A key saved with **Remember this key** is stored in `~/.config/icds-ai/api_key`, readable only by you. To replace it, enter a new key on the form and check **Remember this key**. To remove it, delete that file.
* Do not paste the API key into a chat or a prompt.
