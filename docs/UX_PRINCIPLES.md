# Kasat UX principles

Kasat is used by girls and women who may be scared, in a hurry, on a cheap phone, with weak signal, or with someone nearby. Every screen must be easy for her in that moment. These 15 laws guide every design and code change in the survivor app and Kasat Desk.

| # | Law | In one line | What it means for Kasat |
|---|-----|-------------|-------------------------|
| 1 | Jakob's law | Make our app work like other apps. | Use patterns she already knows from WhatsApp, Telegram and phone settings: bottom tabs, back arrow top left, switches for settings. No surprises. |
| 2 | Aesthetic-usability effect | Pretty designs feel easier to use. | A calm, clean, finished look builds trust. A messy screen makes her doubt her report is safe. |
| 3 | Cognitive load | Every extra thing on screen costs brain power. | One main job per screen. Remove anything that does not help her report, stay safe or follow her case. |
| 4 | Hick's law | More choices, slower decisions. | Home shows only the few actions that matter: Report, My case, Get help. Keep report categories short. |
| 5 | Fitts's law | Bigger, closer buttons are faster to hit. | I'M IN DANGER, Quick exit and Cancel are large and easy to reach with a thumb. Minimum touch target 48px. |
| 6 | Miller's law | We hold only a few things in mind at once, so chunk it. | Break the report into short steps. Show case codes in small groups (KST 4RT7Q style). |
| 7 | Doherty threshold | Respond in under 400 milliseconds or it feels slow. | Every tap gives instant feedback (pressed state, spinner, "Sending"). Save drafts locally first, sync after. |
| 8 | Von Restorff effect | The thing that is different gets remembered. | Only the danger action uses red. Do not use red anywhere else, so she always finds it. |
| 9 | Serial position effect | People remember the first and last item. | Put the most important action first (Report) and the safety action last (Get help / Hotlines) in lists and tabs. |
| 10 | Peak-end rule | People judge an experience by its best moment and its ending. | The moment after sending must feel safe and kind: a clear "Your report arrived" plus the supportive reply. End every flow calmly. |
| 11 | Goal-gradient effect | People speed up as they near the finish. | Show progress in multi-step forms ("Step 2 of 3") and on the case timeline (Sent, Under review, Resolved). |
| 12 | Zeigarnik effect | Unfinished tasks stick in our head. | Gently remind her of a saved draft or an unread officer reply, but never with a loud or revealing notification. |
| 13 | Tesler's law | Complexity cannot be deleted, only moved. | The hard parts (encryption, location rules, routing to the right station) live in the system, not on her screen. |
| 14 | Postel's law | Accept messy input, give back clean output. | Accept case codes with or without dashes, spaces, lower case. Accept Amharic or English text, typos, short reports. Show tidy results. |
| 15 | Law of proximity | Things close together look related. | Group each label with its field, each message with its sender and time. Keep unrelated items clearly apart. |

## Safety comes first

When a UX law conflicts with her safety, safety wins. Examples: no attention grabbing notifications, Quick exit always one tap away, silent options for emergency features, nothing on screen that reveals what Kasat is to someone looking over her shoulder.

## How to use this

Before changing any screen, check it against this list. When reviewing a change, name the law it follows or breaks.
