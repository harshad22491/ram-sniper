# ram-sniper

A small Windows helper for AI apps that run a model on the laptop itself. Before the app loads its model, ram-sniper checks whether there is enough free memory, and if there is not, it tells the user which programs to close and closes them once the user approves.

**Status:** design agreed on 2026-12-10. Nothing is built yet. This repository is private until the helper works inside its first product; it will then be published under the MIT licence.

## Who it is for

Laptops with 16 GB of RAM and no graphics card, running Windows. On these machines the model lives entirely in ordinary memory, so every gigabyte freed counts.

The first product to use it is a local chatbot over a sales workbook. It runs one 1.7B model through Ollama and shows its window as a browser tab.

## What it answers

The AI app asks one question and gets one of three answers:

1. **Runs well here.**
2. **Close these apps first**, with a list.
3. **This laptop cannot meet the speed target.** Closing apps will not help.

## What the AI app tells it

- How much memory its model needs, for example 2 GB.
- How much memory to keep spare after the model loads. The default is 2 GB.
- Which processes belong to the AI app, so they are never proposed.
- Which browser is showing the AI app, if its window is a browser tab.
- How long its own sample questions took (see "Speed").

## How it decides

The rules are fixed and run on the laptop. Nothing is sent anywhere.

- It proposes the fewest apps that cover the shortfall, largest first, and never more than eight.
- It never proposes: Windows itself, Windows services, security software, the AI app, the window the user is working in, anything on the user's never-close list, or any app using under 200 MB.
- Another browser may be proposed when it is not the window in front. The list notes that its tabs return only if the browser is set to restore them.
- The browser showing the AI app is never closed. It gets advice instead: "Edge is using 3.1 GB. Close tabs you do not need; Shift+Esc shows which are largest", plus a tip to turn on sleeping tabs.

## Closing

- Approval happens in a native Windows dialog that stays on top, with a checkbox for each app. A web page cannot give this approval.
- Apps are asked to close politely. Nothing is ever force-closed.
- ram-sniper waits about 20 seconds. Anything still open is reported, for example "Excel is waiting for you" when Excel is showing "Save changes?".
- Background apps with no window get the same polite request. If that frees nothing, the user is told to quit the app from its tray icon.
- Afterwards it measures how much memory each app really freed and remembers the figure, so the next estimate is the measured one.

## Reopening

- Offered when the AI app says it is done, and from a small taskbar window that appears only while closed apps are waiting to be reopened.
- Each program is started the way it was started before. If Excel was opened by double-clicking `Budget.xlsx`, that file opens again.
- Unsaved work is not restored. That is why closing is always polite.

## Speed

The AI app times its own sample questions, because only it knows what a basic question is. Only answers given after the model is loaded are timed.

| Time per answer | Verdict |
|---|---|
| Up to 10 seconds | Runs well |
| 10 to 20 seconds | Allowed, marked as slow |
| Over 20 seconds | Cannot meet the target |

## What it remembers

One small file in the user's profile: the never-close list, what was approved last time, the measured memory freed per app, and the reported answer times.

## Form

- A background program that runs under the user's own login, started on demand and shared between AI apps. It exits when it has nothing to do.
- It accepts connections from the same laptop only, and only with a secret token.
- Python, standard library only.

## Versions

- **v0.1.1:** the helper plus a small stand-in app. Done when the dialog appears, Notepad closes politely, an Excel "Save changes?" prompt is left alone and reported, reopening works, and the rule tests pass.
- **v0.1.2:** working inside the first product on a real 16 GB laptop. The product needs three changes of its own: ask ram-sniper at start, time its sample questions, and gain a Stop command.

## Open points

- The three speed bands above are one reading of "allow 20 seconds per answer" and still need the owner's confirmation.
- The 2 GB spare-memory default is a starting figure, to be corrected after measuring on a 16 GB laptop.
- For a 2 GB model, closing apps may rarely be needed. This has not been measured.

## Out of scope

Restoring unsaved documents, per-tab memory lists, choosing between several models, macOS and Linux, and anything that sends data off the laptop.
