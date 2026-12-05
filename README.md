# Flete Call Bot

Python desktop prototype for automating freight-service voice notifications through a SIM800 GSM module. It combines a graphical interface, Spanish text-to-speech and serial hardware communication to explore how logistics teams can communicate freight opportunities to authorized contacts.

## Features

- Standard freight messages generated from cargo, weight, pickup and delivery locations, and scheduling information.
- Custom message composition in Spanish.
- Contact selection by truck category through a Qt desktop interface.
- Speech generation with gTTS and MP3 playback with Pygame.
- GSM initialization, outgoing voice calls and call-status handling using AT commands.
- Experimental DTMF response handling for confirmation, cancellation and callback requests. This workflow needs further testing; the current code hangs up before reading the responses.

## Technical stack

| Component | Technology |
| --- | --- |
| Language | Python 3 (the source uses f-strings) |
| Desktop UI | PyQt5 / Qt Designer |
| Serial communication | PySerial |
| Cellular hardware | SIM800 GSM module |
| Speech generation | gTTS |
| Audio playback | Pygame; playsound in the standalone speech example |

## Project structure

| File | Responsibility |
| --- | --- |
| `inicio.py` | Main GUI, message composition, speech generation and call-control workflow. |
| `mainWindow.ui` | Qt Designer layout for the desktop application. |
| `contactos.py` | Contact and truck-category data used by the application. |
| `llamada.py` | Standalone GSM communication experiment. |
| `text2speech.py` | Standalone text-to-speech experiment. |
| `p1.mp3` | Audio file used by the playback workflow; the main program can overwrite it. |

## Getting started

The following describes the existing prototype, not a fully tested deployment procedure.

1. Clone the repository and create an isolated Python environment on a Linux system with serial access to a compatible modem.

   ```bash
   git clone https://github.com/adhrox97/flete-callbot.git
   cd flete-callbot
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install pyserial PyQt5 pygame gTTS playsound
   ```

2. Verify the modem, SIM card, power supply, UART connection, and local 2G voice-service availability. The existing source opens `/dev/ttyAMA0` at 9600 baud; adapt the device path and permissions to your setup. Internet access is needed to generate speech with gTTS.
3. Verify the audio path between the host and the modem. Playing an MP3 on the host does not by itself guarantee that audio reaches the remote caller.
4. Before launching, review `contactos.py` locally and use only authorized test contacts. Do not publish real contact information or credentials.
5. From the repository root, run `python inicio.py`. Use the GUI with your authorized test setup.

## Current status and limitations

This is a hardware-dependent experimental project, not a production dialing service. Compatibility with current Python and dependency versions has not been validated. Call handling is synchronous, and the DTMF logic and audio routing require verification on real hardware. Use only with informed, authorized recipients and comply with applicable telecommunications and privacy requirements.

## Roadmap

- Extract serial, audio and UI responsibilities into independent modules.
- Make device settings configurable and add mock-modem tests.
- Review call-state transitions, timeouts, and DTMF response handling.
- Replace embedded contact data with a private, configurable source.
- Add reproducible dependency versions and a hardware setup guide.

## About

This project explores the intersection of telecommunications, electronics, Python development and practical logistics automation. Bug reports and suggestions can be shared through GitHub Issues. No explicit repository license is currently provided; public visibility alone does not grant reuse or redistribution rights.
