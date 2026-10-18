# Cerebro: A Smart Pen That Reads Words and Shows Their Meaning

Cerebro is a pen-sized device built around an **ESP32-CAM**. Point it at a printed or handwritten word and long-press its button. The device takes a photo and sends it over Wi-Fi to a PC. The PC runs OCR, spell correction and a dictionary lookup, and the word's meaning appears on the pen's small TFT screen.

This was a group project (**Group 17**). This repository holds the project report: [`docs/Cerebro_Smart_Pen_Project_Report.pdf`](docs/Cerebro_Smart_Pen_Project_Report.pdf). The firmware and the PC client are in the team's code repository, [sameer22437/Smart_Pen](https://github.com/sameer22437/Smart_Pen).

---

## The problem

When you meet an unfamiliar word in a book or in handwritten notes, looking it up usually means stopping, picking up a phone and typing the word. Cerebro shortens this to one button press. The camera sits on the pen, so the word is captured where you are already looking, and the answer appears on the pen itself.

---

## How it works

One push button controls the pen:

- **Double-click** switches between modes:
  - **Settings**: shows the device's IP address and other details.
  - **Meaning**: displays the meaning of a scanned word. This is the mode that was finished.
  - **Calculator**: in progress at the time of the report.
  - **Graphing**: in progress at the time of the report.
- **Long-press** takes a photo of the word.

```mermaid
flowchart LR
    B[Push button<br/>long-press] --> C[ESP32-CAM<br/>takes photo, saves to SPIFFS]
    C --> W[(Web server<br/>on the ESP32)]
    W -- polled for new image --> P[PC client<br/>OCR + spell check + WordNet]
    P -- word + meaning --> W
    W --> T[TFT display<br/>shows result]
```

1. The ESP32 saves the photo to SPIFFS. Its built-in web server serves the photo and the current pen mode.
2. A Python client on the PC polls the server. When a new image is available, the client downloads and rotates it, then:
   - runs OCR on it (**EasyOCR**, with **PyTesseract** also tried);
   - corrects the recognised word with **autocorrect**;
   - looks up its meaning in **WordNet** through NLTK.
3. The client posts the recognised word, the corrected word and the meaning back to the ESP32. The ESP32 draws them on the TFT over **SPI**.

---

## Hardware

| Component | Role |
|---|---|
| Push button | Long-press to capture a photo; double-click to switch modes |
| ESP32-CAM (AI-Thinker board, OV2640 camera) | Reads the button, captures the photo, runs the web server, drives the display |
| TFT display (ST7735, SPI) | Shows the current mode and the result |
| 3.7 V battery | Powers the TFT and the voltage converter |
| 3.7 V → 5 V converter | Supplies 5 V to the ESP32 |
| PC | Runs the OCR and dictionary pipeline, and is used to program the ESP32 |

## Software

- **ESP32 firmware** (Arduino IDE, C++):
  - Libraries: `esp_camera`, `ESPAsyncWebServer`, `SPIFFS`, Adafruit GFX and ST7735.
  - Setup initialises the camera, the display, SPIFFS and Wi-Fi.
  - The main loop detects short and long presses, captures photos and redraws the screen for the current mode.
  - Web routes serve the control page and the latest photo and mode, report status, and receive the result text from the PC.
- **PC client** (Python):
  - Libraries: `requests`, `easyocr`, `pytesseract`, `autocorrect`, `Pillow`, `nltk` (WordNet).
  - A loop checks the device status and, when a new image is available, runs the OCR, spell-correction and lookup pipeline.

The team followed a waterfall process: requirements, hardware and software selection, system design, implementation, and testing.

---

## Results

The team tested the pen on capital-letter words, cursive handwriting and deliberately misspelled words. The report gives qualitative results only:

- **Capital-letter words** were recognised reliably.
- **Cursive** mostly worked, but some letters were misread, which led to wrong lookups.
- **Misspelled words** were tested to check that autocorrect fixes them before the lookup.
- **Multiple words in one photo** were merged into a single string and then looked up as one word. Only single-word lookup is supported.

## Future work (from the report)

- Translation, so the pen can explain words from other languages.
- Graph plotting with a maths engine, and sending the graphs to a larger screen over Bluetooth.
- Audio output to Bluetooth headphones, so visually impaired users can listen to text.
- Domain-specific models, for example to retrieve related cases for legal text or related papers for research text.
- Scanning whole sentences instead of single words.

---

## Team (Group 17)

- Sameer Alam
- Yash Sinha
- Advik Sharma
- Parth Yadav

The full write-up, with the workflow and block diagrams and code walkthroughs, is in [`docs/Cerebro_Smart_Pen_Project_Report.pdf`](docs/Cerebro_Smart_Pen_Project_Report.pdf).
