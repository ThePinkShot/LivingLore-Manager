# Living Lore AI Companions

A companion who travels with you, reacts to the world, remembers your adventures and can share a hug or a kiss. Give them a personality, a voice and a place in your story.

**Alpha 34 - Windows Manager for Conan Exiles Enhanced.** The mod and its updates are free. Your chosen AI, voice and transcription services may charge for usage.

## Download and start

- Open [Releases](https://github.com/ThePinkShot/LivingLore-Manager/releases) and download **Living_Lore_AI_Companions_Alpha34_Portable.zip**. GitHub's automatic **Source code** downloads are not the Manager.
- Extract the entire ZIP into a new folder and open **Start_Living_Lore.bat**. Python is included. Keep the Manager running while you play.
- Install the matching Alpha 34 [game mod from Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3836458119). The Manager ZIP does not contain the game mod.
- In the Manager, open **Quick start**, choose your starting profile and enter your own AI connection. You can also use a supported local model. Test the connection, save your choices and check your player and companion cards.
- In Conan, tap **E** while looking at your own human follower or guard. Hold **E** for the command wheel, or use **Shift+F** to open companion dialogue.

The Manager opens at **http://127.0.0.1:18741/**. The ZIP contains fictional example cards for Alex and Rowan. Use your companion's exact in-game name when creating a card, or assign a personality card to the companion detected in your game.

The included English and German PDF guides walk through setup, each main menu and common problems.

## What you can do

- Discover and share characters in the **Companion Hub**, with portraits, ratings, filters and a preview before importing or submitting a card. Hub access is optional.
- Build a shared history through conversations, summaries, long-term memories, lorebooks and a searchable archive. Review and correct memories yourself.
- Let a compatible vision model look at a fresh Conan screenshot. Ask about your armour or the view, and choose whether your companion makes automatic comments.
- Speak through push-to-talk or optional open mic. Give each companion a voice with Windows voices, ElevenLabs, OpenAI Speech or experimental local PocketTTS.
- Ask for supported DD partner animations, including hugs and kisses, and change poses during a scene. Configure normal and optional intimate actions separately.
- Create named sequences from solo or partner animations, dialogue, sounds, outfits, supported ToT looks and pauses. Use them in routines and saved places.
- Set up homecomings, needs, rest habits, dates, relationship behaviour, clothing changes and comments along the way.
- Use optional ToT Chat participation, guest text replies and experimental public voice through a separately configured server Audio Relay.

Core conversations work in single-player and multiplayer. Devious Desires and ToT are optional; their extra features require those mods. **DD partner playback and the newer ToT arrival steps currently require local single-player.** Directly selecting an animation in DD still uses DD's own controls; Living Lore's action requirements are not a lock on the DD menu.

## Your data and updates

Downloads contain no personal cards, chats, memories, API keys or existing database. Fictional example cards are created on a fresh installation. Your own data is stored under **private-state** beside the starter.

- Before updating, stop the old Manager and make a separate copy of its complete **private-state** folder.
- Extract the new release into a new folder, then copy your existing **private-state** there before starting it. Keep the original backup. Saved key reuse depends on the same Windows account and computer.
- **Backup & updates** also offers a password-protected **.llbackup**, with conversations and optional saved keys. Preview the backup before restoring it; the staged restore is applied at the next Manager start.
- A normal JSON configuration export excludes credentials and raw conversation history. Back up your Conan world separately.

Online AI, image, voice and transcription services receive the data required for the features you enable. Images are sent only when image features are enabled. Hub uploads share the selected card content after your review, rather than automatically sharing your conversations. Public voice sends finished audio to the server operator's relay when enabled. Keep keys and operator settings private.

## Help test the alpha

Expect rough edges, especially with different servers, mods, furniture, outfits and animation combinations. Memories and image interpretations can be wrong, and relationship expression is still being tuned.

If something goes wrong, select the affected companion and open **Troubleshooter**. Review the report before sharing it. If the Manager will not start, run **Living_Lore_Startup_Diagnostics.cmd** from the extracted folder.

Questions, bugs and ideas are welcome on [Discord](https://discord.gg/Kk4w5FW). Tell me what you expected, what happened and which feature you were using. Your feedback helps shape the next update.

---

## Deutsch

**Alpha 34** bringt Gespräche, Erinnerungen, Stimmen und Reaktionen auf eure Abenteuer zu deinen Begleitern in Conan Exiles Enhanced. Im Companion Hub findest du Figuren aus der Community und kannst eigene teilen. Mit DD sind im lokalen Einzelspieler auch Umarmungen, Küsse und weitere freigegebene Partnerszenen möglich.

- Lade unter [Releases](https://github.com/ThePinkShot/LivingLore-Manager/releases) die **Living_Lore_AI_Companions_Alpha34_Portable.zip** herunter. Die automatischen **Source code**-Downloads enthalten den Manager nicht.
- Entpacke die ganze ZIP in einen neuen Ordner und öffne **Start_Living_Lore.bat**. Python ist bereits dabei. Installiere die passende Alpha-34-Spielmod zusätzlich über den [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3836458119).
- Öffne den **Schnellstart**, wähle dein Startprofil und trage deine KI-Verbindung ein. Prüfe die Verbindung und speichere deine Auswahl. Die fiktiven Beispielkarten Alex und Rowan kannst du anpassen oder durch eigene Karten ersetzen.
- Sprich deinen eigenen menschlichen Begleiter mit kurzem **E** an. **E halten** öffnet das Befehlsrad; **Umschalt+F** die Begleitereingabe. Lass den Manager während des Spielens laufen.

Die deutsche PDF-Anleitung im Paket erklärt die Einrichtung und die Menüs. Windows-Stimmen benötigen keinen eigenen Sprachschlüssel; andere Anbieter können Kosten verursachen. Die Mod und ihre Updates bleiben kostenlos.

Vor einem Update den alten Manager beenden und **private-state** separat sichern. Den neuen Manager in einen neuen Ordner entpacken und den bestehenden **private-state**-Ordner vor dem ersten Start dorthin kopieren. Alternativ unter **Sicherung & Update** eine verschlüsselte Vollsicherung erstellen. Ein normaler JSON-Export enthält keine Schlüssel oder rohen Gesprächsverläufe. Den Conan-Spielstand separat sichern.

DD und ToT sind optionale Erweiterungen. Partnerszenen und die neueren ToT-Ankunftsschritte sind derzeit auf lokalen Einzelspieler begrenzt; öffentliche Serverstimmen bleiben experimentell. Im DD-Menü manuell gewählte Animationen folgen weiterhin den DD-Bedienelementen. Die Beziehungsdarstellung wird weiter abgestimmt.

Feedback, Ideen und Fehlerberichte helfen beim weiteren Testen. Nutze bei Problemen den **Problemlöser**, prüfe den Bericht vor dem Teilen und komm auf [Discord](https://discord.gg/Kk4w5FW). Startet der Manager gar nicht, öffne **Living_Lore_Startup_Diagnostics.cmd**.
