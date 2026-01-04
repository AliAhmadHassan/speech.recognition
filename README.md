# Speech Recognition (WinForms, .NET)

Experimental Windows speech recognition app built to explore the `System.Speech` stack, event-driven recognition, and basic UI wiring. The current prototype reads a WAV file, runs asynchronous recognition, and surfaces the recognized text.

## Why this project

I wanted a compact, practical way to learn the Microsoft speech APIs end-to-end: input configuration, grammar selection, recognition callbacks, and threading behavior. This repo captures that investigation in a minimal, shippable WinForms app.

## What it does

- Loads a WAV file and feeds it into `SpeechRecognitionEngine`.
- Runs recognition asynchronously and logs results on `SpeechRecognized` and `RecognizeCompleted`.
- Displays recognized text in a WinForms textbox.

## Tech stack

- Language/runtime: C#, .NET Framework 4.5
- UI: Windows Forms
- Speech engine: `System.Speech` (`SpeechRecognitionEngine`, `DictationGrammar`)
- Build: Visual Studio / MSBuild
- NuGet references (not yet wired in code): log4net, Newtonsoft.Json, IronJS, FSharpx.Core, Tropo Web API, VoiceModel

## Architecture and flow

- UI entry point: `Speech.Recognition/Program.cs`
- Main form: `Speech.Recognition/Form1.cs`
  - Button click starts recognition.
  - Event handlers capture recognized text and lifecycle events.
- Config and dependencies: `Speech.Recognition/App.config`, `Speech.Recognition/packages.config`

Recognition flow in the current prototype:

1. Initialize `SpeechRecognitionEngine`.
2. Configure input with `SetInputToWaveFile`.
3. Subscribe to `SpeechRecognized` and `RecognizeCompleted`.
4. Call `RecognizeAsync` and wait for completion.

## How to run

1. Open `Speech.Recognition.sln` in Visual Studio (2013+).
2. Update the WAV path in `Speech.Recognition/Form1.cs`:
   - Current: `c:\arquivo.wav`
3. Build and run (F5), then click the button to start recognition.

## Notes and limitations

- `System.Speech` is Windows-only and uses installed Windows speech engines.
- The WAV file path is hard-coded for now.
- Dictation grammar is present but commented; this can be expanded with custom grammars.
- Some NuGet packages are referenced for exploration but not yet used in code.

## Possible next steps

- Add an OpenFileDialog for WAV selection.
- Add microphone input (`SetInputToDefaultAudioDevice`).
- Introduce structured logging (log4net) and JSON export of results.
- Add a small test harness for grammar accuracy across sample inputs.
