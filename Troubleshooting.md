Errors a missing or wrong prerequisite gives, and their fixes. For errors from `vw.py` itself, see [Errors and edge cases](Errors-And-Edge-Cases).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`identity checks need numpy and onnxruntime: pip install numpy onnxruntime`.** Run that line as `python -m pip install numpy onnxruntime`, with the same `python` the agent uses, then `python vw.py setup` ([details](Install-Python#add-numpy-onnxruntime-and-the-speaker-model)).
- **`--transcribe needs faster-whisper`.** Only for transcribing takes: `python -m pip install faster-whisper`, then `python vw.py setup --asr`.

## ffmpeg

- **`finish needs ffmpeg`**, or **`... is not 16-bit mono WAV and ffmpeg is missing`.** See [Install ffmpeg](Install-Ffmpeg), or convert the take to 16-bit mono WAV first. If you just installed it, open a new terminal or restart the agent.
