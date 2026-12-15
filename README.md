<p align="center">
  <img src="assets/riff-mcp.svg" width="100%" alt="Riff MCP">
</p>

<h1 align="center">Talk to your studio.</h1>

<p align="center"><strong>Free to use. Built by SENSEI. Improved together.</strong></p>

Riff MCP connects an AI app on your computer to <a href="https://www.reaper.fm/"><img src="assets/reaper-badge.svg" alt="REAPER" width="94" height="22" align="absmiddle"></a>, the software you use to record and mix music.

Select a few vocal clips in REAPER. In your AI app, type **“Bring these down 3 dB.”** If the app supports voice input, you can say it out loud. The app figures out what you mean and uses Riff MCP to turn down just those clips.

<p align="center">
  <a href="#get-started">Get started</a> ·
  <a href="#use-your-language">Use your language</a> ·
  <a href="#the-curtis-mayfield-test">The Curtis Mayfield Test</a> ·
  <a href="#share-a-workflow">Share a workflow</a> ·
  <a href="#developers-and-agents">Developers and agents</a>
</p>

> **Public release in progress.** The standalone installer is coming. You can [follow releases](https://github.com/SEIHouse/RIFF-MCP/releases) or [tell us what you need](https://github.com/SEIHouse/RIFF-MCP/issues/new) today.

## The Curtis Mayfield Test

<a href="https://www.curtismayfield.com/biography.html"><img align="right" width="114" src="assets/curtis-mayfield-1973.png" alt="Curtis Mayfield singing into a microphone in 1973"></a>

Curtis Mayfield is one of my favorite artists.

After an accident left him paralyzed, he recorded his last album, *New World Order*, lying on his back, singing one line at a time. I think about that a lot.

**My goal for Riff MCP is to pass what I call the Curtis Mayfield Test.**

If Curtis were here today, in those same circumstances, could he use Riff to record that album?

Could he listen back, keep the first half of a take, redo one word, or ask to hear the harmonies by themselves? Could he take a break and pick up right where he left off? And if he had just enough breath for the next line, how much of it would he have to spend telling the studio what to do?

I want him to be able to make every creative decision himself.

There are things I can build on my own. There are things I can figure out with AI. Then there are things I wouldn't even think to build because I haven't lived the experience that makes them necessary.

Those are the contributions I'm most interested in.

**— SENSEI**

## Get started

<img src="assets/start.svg" width="24" align="left" alt=""> **For musicians**

Our first setup is for Mac. You’ll need REAPER and an AI app that can use tools on your Mac. Riff MCP is part of **Riff-MIDI**, the universal audio controller we’re building at SEIHouse. You won’t need a Riff-MIDI subscription. Your AI app may have its own costs.

### Where to paste the setup request

1. On the Mac you use for recording, open an AI app such as **Codex** and start a new chat.
2. Copy the text in the box below and paste it where you normally type a message to the AI. Send it there. You don’t need to type anything into REAPER or Terminal.
3. The AI will check whether there’s a release for your Mac. If it only gives you instructions, you can ask it to walk you through one step at a time. To control REAPER after setup, the app needs to be able to run Riff MCP on your Mac.

```text
Help me set up Riff MCP for REAPER on this Mac.
Use my preferred language. If you’re unsure, ask which one.

Check https://github.com/SEIHouse/RIFF-MCP/releases first.
If you can’t check, say so. If there’s no official release
for my Mac, give me the link and stop. Don’t install a substitute.

Follow the official setup instructions. Tell me what you need
to install or change and ask before you do it. Ask before
restarting REAPER. If I need to do a step myself, give me
one step at a time and wait for me to finish it.

Ask me to open a saved project. Use Riff MCP to read its name
and tempo from REAPER. Tell me both without changing anything.
If you can’t read them, explain what’s missing. Don’t guess.
```

**How you’ll know it worked** — The AI tells you the name of the project you opened and its tempo in beats per minute. If it can only explain where to find those details, you haven’t confirmed the connection yet.

### Use your language

You can ask in a language your AI app understands, even if REAPER’s menus are in English. For example, these are three ways to ask the same question.

- **English** — “Which tracks are muted?”
- **Español** — “¿Qué pistas están silenciadas?”
- **العربية** — <span dir="rtl" lang="ar">ما المسارات المكتومة؟</span>

Your AI app interprets the question, asks Riff MCP to read the track settings, and can answer in your language. REAPER’s menus stay as they are. For spoken requests, your app or device also needs to recognize speech in that language. You can always type the request instead.

### Things to try once connected

<img src="assets/studio.svg" width="24" align="left" alt=""> **Start by listening or reading.** These questions leave your project unchanged.

- “Which tracks are hidden from my mixer? Tell me their names.”
- “How many clips do I have selected?”

To try an edit, open a **copy** of a project, select a few clips and ask “Mute just the selected clips.” Play that section to hear the change. In REAPER, choose **Edit → Undo** or press **Command + Z** to reverse it.

## Share a workflow

<img src="assets/community.svg" width="24" align="left" alt=""> **You can contribute without writing code.** Tell us about one moment in a recording session when you wanted to do something and got stuck. You can write in your own language.

> “I record one line at a time. After each take, I want to hear the last line and the beat leading into it. I’d like to say ‘play that back’ without reaching for the mouse.”

That’s enough to start. If you already have a sequence of steps that works, we call that a **recipe**. We’d especially like to hear how you work with a screen reader, a single switch or short voice commands.

[Share a request or recipe on GitHub](https://github.com/SEIHouse/RIFF-MCP/issues/new) · [Read other people’s ideas](https://github.com/SEIHouse/RIFF-MCP/issues)

Sign in to GitHub, give your request a short title, write what you’d like to do, and submit it. **Your post will be public.** Leave out private recordings, medical details, passwords and personal file paths.

## Developers and agents

<img src="assets/code.svg" width="24" align="left" alt=""> **MCP** stands for Model Context Protocol. It lets an AI app find out which tools are available and ask them to perform a task. Riff MCP uses a small program called the Bridge to send requests to REAPER on the same computer and read back the results.

**Language handling** · Interpret requests in the user’s language. Use the tool names and arguments Riff MCP provides. When searching for a control, try its English REAPER name if a translated search finds nothing. Preserve project and track names exactly, and explain the result in the user’s language.

**Public package status** · This repository currently contains the introduction and artwork. Check [official releases](https://github.com/SEIHouse/RIFF-MCP/releases) for supported systems and installation instructions. Confirm the connection by reading the open project’s name and tempo from REAPER.

**Contributing** · SEIHouse maintains Riff MCP. Start with an issue describing the musical task. If you have a working method, include your REAPER version, operating system, steps and how someone can tell it worked. For an edit, explain how to reverse it.

---

**Riff MCP** · Part of **Riff-MIDI** · Maintained by **SEIHouse**

[About Curtis Mayfield](https://www.curtismayfield.com/biography.html) · [Portrait, 1973](https://commons.wikimedia.org/wiki/File:Curtis_Mayfield_1973_portrait.png) · Photographer unknown, via Wikimedia Commons. Listed as public domain in the United States.
