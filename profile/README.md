# HTTPrint

**HTTPrint** is an open-source system for printing documents from a range of devices without installing printer drivers or configuring a printer. Users upload a file, receive a **numeric code**, and enter it at a print station to retrieve and print the document.

It is designed for hackerspaces, libraries, schools, community spaces, coworking spaces, and other places with a shared printer.

## How it works

```text
 Submission channels             Server                   Print station
┌──────────────────┐        ┌─────────────┐          ┌──────────────────────┐
│ Web interface    │        │  httprint   │          │ console / keypad /   │
│ Bots (Telegram,  │ upload │  (API +     │ download │ gui  →  CUPS /       │
│ Matrix, XMPP,    │ ─────▶ │  file queue)│ ───────▶ │ SumatraPDF → printer │
│ Delta Chat, mail)│        │             │          │                      │
│ Virtual printer  │        └─────────────┘          └──────────────────────┘
└──────────────────┘
```

1. The user submits a file through an available channel (web, chat, email, or virtual printer), optionally specifying print settings where supported.
2. The server stores the document in a queue and returns a random code, with configurable length and excluded digits.
3. At the print station, the user enters the code. The client downloads the file from the server and sends it to the printer.
4. Temporary documents are automatically deleted after a configurable retention period.

## Repositories

### Server

| Repository | Description |
|------------|-------------|
| [httprint](https://github.com/httprint/httprint) | The central server, with a web interface for uploading and printing files. It exposes APIs, manages the queue, generates codes, applies upload and download limits, and authorizes clients using tokens. It runs with Docker and can use PPD files for server-side spooling. |

### Bots (submission channels)

These services receive files through messaging platforms or email and forward them to the HTTPrint server.

| Repository | Channel |
|------------|---------|
| [httprint_xmpp_bot](https://github.com/httprint/httprint_xmpp_bot) | XMPP|
| [httprint_deltachat_bot](https://github.com/httprint/httprint_deltachat_bot) | Delta Chat |
| [httprint_matrix_bot](https://github.com/httprint/httprint_matrix_bot) | Matrix |
| [httprint_telegram_bot](https://github.com/httprint/httprint_telegram_bot) | Telegram |
| [httprint_mail_bot](https://github.com/httprint/httprint_mail_bot) | Email (IMAP/SMTP) |

### Print-station clients

These programs run on the computer connected to the printer. They retrieve a file using its code and send it to the printer.

| Repository | Description |
|------------|-------------|
| [httprint_gui](https://github.com/httprint/httprint_gui) | A graphical client built with Pygame, with a touch keypad, fullscreen mode, and sounds. |
| [httprint_console](https://github.com/httprint/httprint_console) | A simple, lightweight command-line client. |
| [httprint_keypad](https://github.com/httprint/httprint_keypad) | A client for inexpensive hardware such as a Raspberry Pi, with a 16x2 LCD, a 4x4 keypad, and speakers. |

### Virtual printer

| Repository | Description |
|------------|-------------|
| [httprint_virtualprinter](https://github.com/httprint/httprint_virtualprinter) | A CUPS backend that provides a virtual printer: printing from an application uploads the document to the HTTPrint server and reports the result through desktop notifications. |

## Key features

- No account or registration required.
- Submit documents through the web, chat, email, or a virtual printer.
- Retrieve documents at a print station using a temporary code.
- Use multiple print stations with a single server.
- Make permanent print content available, such as fanzines and generative art.
- Configure print options such as duplex printing, paper size, color, and copies where supported.
- Automatically remove temporary files after the retention period.
- Configure upload and download limits, client tokens, and a page limit.
- Use hardware ranging from a PC to a Raspberry Pi with a keypad and display.
- Deploy the server and supported services with Docker.

## License

Apache License 2.0. The project is derived from [alberanid/httprint](https://github.com/alberanid/httprint).
