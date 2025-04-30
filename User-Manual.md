# Police Transcriber User Manual

Welcome to Police Transcriber, a standalone, offline tool for transcribing .mp3 audio files and detecting sensitive or illicit language using AI-powered Whisper model transcription. This manual provides step-by-step instructions for using the application’s features.

## Getting Started

1. **Launch the Application**:
   - After installing dependencies (see [README](https://github.com/andreipa/police-transcriber#installation)), run:
     ```bash
     python main.py
     ```
   - The splash screen appears while the Whisper model loads.

2. **Main Window**:
   - The main window displays options to select an .mp3 file, manage the transcription queue, and initiate transcription.

## Transcribing Audio Files

1. **Select an MP3 File**:
   - Click **Select File** (“Selecionar Arquivo”) or go to **File > Select File...** (“Arquivo > Selecionar Arquivo...”).
   - Choose an .mp3 file from your computer.
   - The file is added to the transcription queue in the list widget.

2. **Start Transcription**:
   - Ensure the queue has at least one file and the model is available (check the status bar for “Modelo carregado: [model]”).
   - Click **Start Transcription** (“Iniciar Transcrição”).
   - Monitor progress via the progress bar and elapsed time display.
   - Cancel transcription by clicking **Stop** (“Parar”) if needed.

3. **View Transcription Results**:
   - Transcriptions are saved in the `output/` folder as text files (e.g., `filename-DD-MM-YYYY.txt`).
   - A summary dialog appears, showing the number of sensitive words detected per file.
   - Click **Open** (“Abrir”) in the summary to view the transcription file in your default text editor.

## Editing Sensitive Words

1. **Open the Word Editor**:
   - Go to **Edit > Edit Sensitive Words...** (“Editar > Editar Palavras Sensíveis...”).
   - The dialog lists current sensitive words stored in `data/sensible_words.txt`.

2. **Manage Sensitive Words**:
   - **Add**: Click **Add** (“Adicionar”), enter a word, and confirm.
   - **Edit**: Select a word, click **Edit** (“Editar”), update it, and confirm.
   - **Remove**: Select a word, click **Remove** (“Remover”).
   - Click **Save** (“Salvar”) to save changes or **Cancel** (“Cancelar”) to discard.

## Configuring Settings

1. **Open Settings Dialog**:
   - Go to **Tools > Options...** (“Ferramentas > Opções...”).
   - Configure options like the Whisper model (e.g., base, small, medium, large-v2), logging level, output folder, and update checks.

2. **Save Settings**:
   - Click **Save** (“Salvar”) to apply changes.
   - Model changes may require restarting the application (a prompt will appear).

## Additional Features

- **Backup Transcriptions**:
   - Go to **Tools > Create Transcription Backup...** (“Ferramentas > Fazer Backup das Transcrições...”).
   - Save a ZIP file of all transcription files in `output/`, which are then deleted from the folder.

- **View Logs**:
   - Access **Open Log** (“Abrir Log”) or **Open Debug Log** (“Abrir Debug Log”) under **Tools** to view `logs/app.log` or `logs/debug.log` for troubleshooting.

- **Check for Updates**:
   - Enable in the settings dialog to receive notifications about new versions (e.g., via the status bar).

## Troubleshooting

- **Model Not Loaded**:
   - Ensure the selected model (e.g., large-v2) is downloaded to `models/[model]/`. Run the app to trigger the download if needed.
- **Transcription Fails**:
   - Check `logs/app.log` or `logs/debug.log` for error details.
   - Verify the .mp3 file is valid and the model files exist.
- **Settings Not Saving**:
   - Ensure `config.json` is writable in the project directory.
- **Need Help?**:
   - Use the **Help > Online Help...** (“Ajuda > Ajuda Online...”) menu or visit [GitHub Discussions](https://github.com/andreipa/police-transcriber/discussions).

---

*Last updated for version v1.0.0-beta*