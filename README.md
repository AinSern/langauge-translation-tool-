# langauge-translation-tool-
Python-based language translation tool that translates text across dozens of languages using the Google Translate API, with built-in retry handling for rate limits
 # Language Translation Tool

A simple web app that translates text between languages. Enter your text, choose the source and target languages, and get the translation instantly.

## Features

- Text input box for the content you want to translate
- Source and target language selection (with auto-detect for the source)
- Translation through the Google Translate API
- Clear display of the translated output
- Copy-to-clipboard button
- Text-to-speech playback of the translation (optional)
- Error handling and retries for rate limits

## Tech Stack

- Python 3.9+
- Streamlit (user interface)
- deep-translator (Google Translate)
- gTTS (text-to-speech, optional)

## Project Structure
translation-tool/
├── app.py # Streamlit UI
├── translator.py # Translation logic and API calls
├── requirements.txt
└── README.md

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/translation-tool.git
   cd translation-tool
   ```
2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate    # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

`requirements.txt`:
<img width="1600" height="617" alt="en - hi" src="https://github.com/user-attachments/assets/a119ede3-b9a2-4ac6-8064-b1c5963d4a23" />
<img width="1600" height="591" alt="en - ch" src="https://github.com/user-attachments/assets/1df4bd7b-14b8-4737-aa9e-512965311fac" />
<img width="1600" height="623" alt="en - gr " src="https://github.com/user-attachments/assets/8c7260b4-8bae-48ed-b717-9814c4321a64" />
