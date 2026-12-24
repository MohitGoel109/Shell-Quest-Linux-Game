# 🐚 ShellQuest 🕵️

🎮 A story-based browser game that teaches Linux commands.

> 🚧 **Status:** In development (college major project)

## ❓ Problem

Linux commands are essential for developers, DevOps and cloud roles, but many students find the terminal boring or intimidating, and command lists are hard to remember. Practising on a real server can also be risky for beginners.

## 💡 Solution

In ShellQuest you play a **hacker detective** searching a fake computer for clues. Each level is solved with real Linux commands, typed into a simulated terminal. No commands run on a real server, so nothing can be damaged.

## ✨ Planned features

- [ ] 💻 Terminal in the browser
- [ ] 🌳 Simulated file system built as a tree
- [ ] 🔧 Command parser with support for 20+ commands, including pipes
- [ ] 🔓 At least 15 levels that unlock one after another
- [ ] 🧩 Hint system
- [ ] 💾 Progress saving
- [ ] 🏆 Leaderboard
- [ ] 📄 Level design document and project report

## ⌨️ Commands you will learn

| Command | Use in the game |
|---|---|
| `ls`, `cd` | Explore folders |
| `cat` | Read files |
| `grep` | Find hidden passwords |
| `chmod` | Unlock files |
| `\|` (pipe) | Combine commands |

## 🛠️ Tech stack

- **Frontend:** React.js, xterm.js
- **Backend:** Node.js
- **Game engine:** Simulated file system in JavaScript

## ⚙️ How it works

1. The player types a command into the terminal.
2. The parser splits it into command names, options and arguments.
3. The command runs against the simulated file system.
4. The output is shown, and the game checks whether the level goal is met.

## 🗺️ Roadmap

1. Terminal setup and basic file system
2. Core commands (`ls`, `cd`, `cat`, `pwd`)
3. Level system and story
4. `grep`, `chmod` and pipes
5. Hints, progress saving and leaderboard
6. Testing and documentation

## 🤝 Contributing

1. Fork or clone the repository.
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request.

## 👥 Team ByteCraft

B.Tech CSE (AI & ML), Section B, Fourth Year

| Name | Role |
|---|---|
| Mohit Goel | 👑 Team Leader |
| Vansh Dhaka | 💻 Member |
| Kunal Rai | 💻 Member |
| Ankit Kumar | 💻 Member |
| Shashikant Bharti | 💻 Member |