---
layout: default
title: ICDS Jupyter AI
description: How to start JupyterLab with an AI chat panel and the %%ai notebook command on Roar Collab, connected to the ICDS-hosted language models or another AI service.
nav_order: 4
---

# ICDS Jupyter AI

**ICDS Jupyter AI** is an Open OnDemand app that starts JupyterLab on Roar Collab compute nodes with an AI chat panel and the `%%ai` notebook command. It is connected to the large language models (LLMs) hosted by ICDS at `https://ai.hpc.psu.edu:4000`, or to another AI service chosen on the launch form, such as Penn State AI Studio.

To work with Claude Code or OpenCode in a terminal instead, see the [ICDS AI Code Assistant](code-assistant-user-guide.md).

For questions that apply to all ICDS AI services, such as which models to choose, privacy, and how to give feedback, see the [ICDS AI Services FAQ](faq.md).

## Contents

- [Before you start](#before-you-start)
- [Starting Jupyter AI](#starting-jupyter-ai)
- [Files, folders and the API key](#files-folders-and-the-api-key)
- [ICDS AI Services FAQ](faq.md) (shared across all ICDS AI services)

## Before you start

* An application programming interface (API) key for the chosen AI service is required. An ICDS key looks like `sk-...`. To request one, email [icds@psu.edu](mailto:icds@psu.edu).
* During the pilot, only Level 1 data should be used. See [Data privacy and storage](api-user-guide.md#data-privacy-and-storage) in the AI API Access guide.

## Starting Jupyter AI

1. On the [My Interactive Sessions page](https://portal.hpc.psu.edu/pun/sys/dashboard/batch_connect/sessions), select **ICDS Jupyter AI** under **Shared Apps**.
2. Fill out the form:
   * **Python environment**: a temporary conda environment (packages added during the session are discarded at the end), a persistent environment kept in the folder given below it, or one of the read-only RISE environments with PyTorch, TensorFlow or data science packages.
   * **AI service**, **Default AI model**, **API key**, **Remember this key**: as for the [ICDS AI Code Assistant](code-assistant-user-guide.md#code-assistant-in-open-ondemand). The key field may be left blank only when a key is saved for the chosen service.
   * **Notebook folders**: as **Working folders** in the [ICDS AI Code Assistant form](code-assistant-user-guide.md#code-assistant-in-open-ondemand).
   * **GPU**: select the `standard` partition, check **Enable advanced Slurm options**, and add `--gres=gpu:a100:1` (or `a40`, `v100`, `p100`).

   ![Launch form of the ICDS Jupyter AI app with the Python environment, AI service and Default AI model fields](../../assets/icds-ai-apps/jupyter-ai-form.png)

   The advanced options box is pre-filled with `--time=48:00:00`. That value overrides **Number of hours**, and a job is not started if its whole time limit costs more than the credits left. Change it to the hours needed, for example `--time=4:00:00`, or leave the advanced options unchecked when no GPU is needed.

3. Click **Launch**, then **Connect to Jupyter AI** when the session is running.
4. To chat, click the chat icon in the left sidebar, then **+ New chat**. Below the message box, choose who answers: **Jupyternaut**, **Claude** (Claude Code) or **OpenCode**. With AI Studio, **Claude** can use only Claude models: if another model was entered on the form, `claude-haiku-5-5` is used.

   ![Chat persona menu with Claude, OpenCode, Jupyternaut and No one](../../assets/icds-ai-apps/jupyter-ai-personas.png)

   Jupyternaut can add cells to an open notebook and execute them:

   ![Jupyternaut chat beside a notebook, with a cell it added and the scatter plot the cell produced](../../assets/icds-ai-apps/jupyter-ai-chat.png)

5. In a notebook, a cell that starts with `%%ai` is sent to the default model, and the answer is shown below the cell. A different model can be named on the first line, for example `%%ai gpt-oss-20b`.

   ![Notebook cell with the %%ai command and the model's answer](../../assets/icds-ai-apps/jupyter-ai-magic.png)

6. To end the session, select **File > Shut Down**, or click **Cancel** on the session card.

## Files, folders and the API key

* The app can see only the folders listed on the form, plus the private folder `~/icds-ai/home`. That folder is shared by all sessions of this app and the [ICDS AI Code Assistant](code-assistant-user-guide.md), so chats, notebooks and settings are kept between sessions.
* A key saved with **Remember this key** is stored in the folder `~/.config/icds-ai`, readable only by you. The file is `api_key` for the ICDS server and `api_key.<address>` for any other service, for example `api_key.api.anthropic.com`. To replace it, enter a new key on the form and check **Remember this key**. To remove it, delete that file. Keys for other services that were saved before **AI service** was added to the form must be saved again.
* Do not paste the API key into a chat or a prompt.
