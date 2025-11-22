LUMORA General — Local AI Companion (Qwen 2.5 3B)

LUMORA General is a free, local version of LUMORA that runs fully on your device using Ollama. It does not use the cloud and does not send or store any data outside your computer.

HOW TO INSTALL:

1. Install Ollama from [https://ollama.com/download](https://ollama.com/download)

2. Download this repository from GitHub (use the green “Code” button → Download ZIP)

3. Open a terminal and go into the folder that contains the Modelfile

4. Run this command:

ollama create lumora-general \-f Modelfile

5. Then run the model:

ollama run lumora-general

That’s it. LUMORA will run fully offline using the Qwen 2.5 3B model.

NOTES:

* You do not need to include or upload any model weights.

* Ollama automatically downloads the Qwen 2.5 3B base model.

* LUMORA works with Cursor, VS Code (Continue), LM Studio, or anything that supports Ollama.

* Everything stays 100% on your device.

---

