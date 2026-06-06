# Discord Character Accountability Agent

A Claude Code agent that posts daily accountability check-ins to Discord, each delivered in-character as a custom persona. Every character owns one health or productivity metric and reacts to the day's data in their own voice.

## Characters

| Character       | Series         | Metric          |
| --------------- | -------------- | --------------- |
| Nagi Seishiro   | Blue Lock      | Sleep           |
| Mob             | Mob Psycho 100 | Movement        |
| Miko Iino       | Kaguya-sama    | Tasks           |
| Isagi Yoichi    | Blue Lock      | Creative Output |
| Makunouchi Ippo | Hajime no Ippo | Nutrition       |

## How it works

The agent reads today's entry from the Obsidian Daily Brief (see [obsidian-daily-brief](https://github.com/gwilliamleung/obsidian-daily-brief)) and extracts each character's relevant data. It generates an in-character reaction and POSTs to each character's dedicated Discord webhook in sequence.

Each character's behavior is defined directly in `CLAUDE.md` — personality, speech patterns, how they respond to high vs low performance, and the exact one-liner format for their metric. A reusable template is included for adding new characters.

## Example output

**Discord posts**

![Nagi — Sleep](nagi.JPG)
![Mob — Movement](mob.JPG)
![Miko Iino — Tasks](miko%20iino.JPG)

**Data sources the agent reads from**

| Oura Sleep | Oura Activity | Google Calendar |
|:---:|:---:|:---:|
| ![Oura Sleep](oura%20sleep.png) | ![Oura Activity](oura%20activity.png) | ![Calendar](calendar.JPG) |

## How to run

Make sure [Claude Code](https://claude.ai/code) is installed, then open your Obsidian vault as the working directory.

**Desktop app** — Open Claude Code, click the folder icon to set your project, and navigate to your Obsidian vault. Then tell it:

```
Run the Discord character accountability agent
```

**macOS terminal**

```bash
cd ~/path/to/your/vault
claude
```

**Windows terminal**

```cmd
cd C:\path\to\your\vault
claude
```

> This agent depends on the [Obsidian Daily Brief](https://github.com/gwilliamleung/obsidian-daily-brief) having already run today — it reads from the same daily brief note.

## Stack

- Claude Code (agent runtime)
- Discord Webhooks (delivery)
- Obsidian Daily Brief (data source)
