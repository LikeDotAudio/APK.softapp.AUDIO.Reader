# Manual — Read.like.audio

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
The reader speaks your text with the voice of your browser. It shows each sentence as a prompter line.

![Prompter view with chapters on the left](../%F0%9F%93%B8Shots/prompter.png)

*Prompter view with a short sample text. The first line is active.*

![Empty reader](../%F0%9F%93%B8Shots/empty.png)

*The start view. Paste text into the box.*

## Before you start
* Use a browser with voices. Chrome, Edge and Safari have them.
* On Linux, install `speech-dispatcher` and an `espeak` voice.
* No network is necessary. Some voices with "Google" in the name need the network.

## Start
1. Open the Launch Pad.
2. Select **Read**.

As an alternative, open `src/index.html` directly in a browser.

## Screen
The top bar has **Play**, **Pause**, **Format Text**, **Clear Text** and **Notes**. It also has the voice list, **Change voice every chapter**, **Speed** and **Text Size**. The main area has the text box. After Play, it shows the prompter and the chapter list.

## Operation
1. Paste your text into the box. The reader formats it at once.
2. Add `#` or `##` before a line to make a chapter.
3. Select a voice.
4. Move **Speed** from 0.5 to 2.0. The default is 1.3.
5. Select **Play**.
6. Select **Pause** to hold, then **Play** to continue.
7. Select a chapter or a line to read from there.
8. Tick the box of a line to keep it in **Notes**.
9. Open **Notes**, then select **Copy to Clipboard**.

**CAUTION:** After Play, the text box stays hidden. To enter new text, reload the page.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| "The browser blocked access" | The browser allows speech only after a click | Select **Play** yourself. |
| No sound | The output is busy or missing | Connect an output, then select Retry. |
| No voices in the list | No speech engine | Use another browser, or install voices. |
| The chosen voice does not work | The voice is not available | Choose another voice. |
| "Storage is full" | The browser quota is used | Copy your text to a safe place. |
| Clear Text does not bring back the box | This is a defect in the page | Reload the page. |

## Limits
* One spoken piece has at most 150 characters.
* The reader removes numbers of 1,000,000 or more from the text.
* The reader keeps data in this browser only.
* The reader uses no broker.
