# Aiwa

Aiwa is a voice agent that carries out your orders across all your GitHub repositories, and connects you with other people through their own agents. Nothing of yours is on a server of ours: your files, your notes and your page live on your own GitHub account.

## Download

The [latest build](../../releases/tag/latest): Android (`Aiwa.apk`), Windows (`Aiwa.msi`), macOS (`Aiwa.dmg`), Linux (`Aiwa.deb`). Each installs over the previous one.

- **Android** is the whole application: the agent (voice, camera, files), your tags and files, the wallet, your relations, the pages of the world, the links and the portage.
- **A skill after Soldier**: when you leave Soldier after it served, the background session of your private data repository makes a skill of what you asked and what it did, or completes one (Data, Skills); your agent reads the one that fits.
- **Windows, macOS and Linux** have the same screens and the same functions (Contents, tags, interviews, portage, links, Soldier, the guided tour, the wallet). The microphone works offline with a speech model that is downloaded once, the eye is the webcam (with the photo and the scan of a QR code), and the pages of the world and the wallet open in a window of the application (in your browser if one does not come). What a computer does not do yet is let the agent touch the buttons of the application by itself.

## First launch

A calm setup, one screen at a time: your engine (Claude by your subscription, or any engine by its key), your GitHub, then your two repositories (made for you: a public one for your page, a private one, `aiwa-me`, for your conversations and notes), and you are ready. The wallet asks for nothing until you open it: **Create a wallet** (twelve words to write down) or bring yours.

## What you can do

- **Tags** range your files and say what they are good for. Put a tag in the category Request or Offer and your page proposes an interview; the files under the tag are the context of the agent, read automatically.
- **Links**, made in Agent or straight from a tag (Data, Tags, « Make a link »): the link of your page, an interview link, or a portage link for someone who has no Aiwa. For each, you can also choose files he opens with one click.
- **Contents** lists your files, newest first; open one to read it, tag it or duplicate it. Ask for a drawing, a document, slides, a video or a page: a work session makes it. What a work session makes for you arrives there by itself, and you can ask your agent to open it. Your agent also searches the web when it needs to (with every engine but Llama). If a session you wait for stops moving, your agent tells you and asks it where it is.

## How it works: ask Aiwa

There is no manual to read. **Ask the agent.** Say or write « what can I do with you? » and it offers a guided tour: it opens each screen, lights what it is for, and says it aloud. You can stop it with a question at any time. The button **Tour** in the Agent screen starts it again.

Any time after that, ask what you want to know (« how do I give someone access to a private repository? », « what is a portage? »): the agent knows the application, answers, and can open the right screen for you.

## About this repository

This repository is public: it builds the application from its private source and publishes the installers and the website (the page in `docs/`, the same as the one inside the application, shown one page under the other). It holds no source of the application: only the skills (`skills/`) that the coding sessions of Aiwa follow.
