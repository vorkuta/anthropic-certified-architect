# Claude API course environment

A disposable Python 3.14 dev container for the "Building with the Claude API" notebooks.

## First-time setup

1. Start Docker Desktop.
2. Copy `.env.example` to `.env`. In PowerShell, from this folder:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Open `.env` in an editor and put your API key after the `=`, with no quotes or spaces. Do this before step 4, because the container cannot be created without the file.
4. Open this folder in VS Code, press `Ctrl+Shift+P` and run **Dev Containers: Reopen in Container**. The first build downloads the image, so it takes a while.
5. Wait for the package install to finish in the terminal.

## Start a notebook

1. Create a file ending in `.ipynb`, or copy a course notebook into this folder.
2. Click **Select Kernel** (top right), then **Python Environments**, and pick Python 3.14.
3. Run this cell. It does not call the API and does not print your key.

   ```python
   import os
   import anthropic

   print("anthropic", anthropic.__version__)
   print("ANTHROPIC_API_KEY set:", bool(os.environ.get("ANTHROPIC_API_KEY")))
   ```

   Expected output:

   ```
   anthropic 2.21.0
   ANTHROPIC_API_KEY set: True
   ```

## Changes

- **Changed `.env`?** Run **Dev Containers: Rebuild Container**. Restarting is not enough.
- **A notebook needs another package?** Add it to `requirements.txt`, then run this in the container's terminal:

  ```bash
  pip install --user -r requirements.txt
  ```

## Clean up

Close the VS Code window, then delete the container and the `mcr.microsoft.com/devcontainers/python` image in Docker Desktop.
