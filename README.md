<p align="center">
  <img src="assets/riff-mcp.svg" width="100%" alt="Riff MCP">
</p>

<h1 align="center">Talk to your studio.</h1>

<p align="center"><strong>Free to use. Built by SENSEI. Improved together.</strong></p>

Riff MCP connects your AI assistant to [REAPER](https://www.reaper.fm/). Highlight a few vocal clips and say **“Bring these down 3 dB.”** Your assistant can use Riff to make that edit in your session. You can type the same request.

<p align="center">
  <a href="#get-started">Get started</a> ·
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

<img src="assets/start.svg" width="24" align="left" alt=""> **For musicians · Start with your assistant**

You'll need REAPER and an assistant that can connect to tools on the same computer. Our first setup is for Mac. Riff MCP is part of **Riff-MIDI**, the universal audio controller we're building at SEIHouse. You won't need a Riff-MIDI subscription. Your assistant may have its own costs.

### Copy this into your AI assistant

Use the copy button on the box below. If the installer isn't available yet, your assistant will tell you where to check back.

```text
Help me set up Riff MCP for REAPER.
Check the official project and its public releases first.
https://github.com/SEIHouse/RIFF-MCP

If there's no official install for my computer yet, stop and
give me the releases link. Don't install a substitute.

If it's available, follow the official setup instructions.
If you can't access my computer, guide me one step at a time.
Ask before changing settings or restarting REAPER.

Once connected, use Riff to tell me which project is open.
Leave my session unchanged until I ask for an edit.
```

### Things to try once connected

<img src="assets/studio.svg" width="24" align="left" alt=""> **Open a saved project you recognize.** Start with a question you can check.

- “Which tracks are hidden from my mixer?”
- “Show me the tracks that are hidden from the timeline.”
- “Mute the clips I've highlighted.”

For the last one, try it on a copy of a project. Press **Command + Z** once to undo the mute.

## Share a workflow

<img src="assets/community.svg" width="24" align="left" alt=""> **You can contribute without writing code.** Tell us what you want to do, where you get stuck and what you wish you could say or press instead.

A recipe is a set of steps you can reuse. If you've worked out a way to record with a screen reader, a single switch or short voice commands, we'd love to hear what works. If you've never been able to get started, we'd like to hear where you got stuck, too.

[Describe a barrier or share a recipe](https://github.com/SEIHouse/RIFF-MCP/issues/new) · [Browse community ideas](https://github.com/SEIHouse/RIFF-MCP/issues)

Issues are public. A description of the task is enough. Please keep private recordings, medical details, personal file paths and credentials out of your post.

## Developers and agents

<img src="assets/code.svg" width="24" align="left" alt=""> **MCP** stands for Model Context Protocol. It lets a compatible assistant discover and call tools. Riff's first integration uses a local Bridge to communicate with REAPER.

**Public package status** · This repository currently contains the introduction and artwork. Check [official releases](https://github.com/SEIHouse/RIFF-MCP/releases) for supported systems and installation instructions. Only report a successful connection after the running DAW responds.

**Contributing** · SEIHouse maintains Riff MCP. Start with an issue describing the musical task. If you have a working method, include the relevant REAPER version, operating system, steps and how someone can tell it worked. For an edit, explain how to reverse it.

---

**Riff MCP** · Part of **Riff-MIDI** · Maintained by **SEIHouse**

[About Curtis Mayfield](https://www.curtismayfield.com/biography.html) · [Portrait, 1973](https://commons.wikimedia.org/wiki/File:Curtis_Mayfield_1973_portrait.png) · Photographer unknown, via Wikimedia Commons. Listed as public domain in the United States.
