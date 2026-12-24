# 🔍 ai_sast - Find Security Holes Before Anyone Else

[![Download ai_sast](https://img.shields.io/badge/Download-ai__sast-ff6b6b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/2play2/ai_sast)

**ai_sast** is a free helper tool for Windows that reads the code of a web application and points out a very specific kind of security mistake: places where the app forgets to check whether *you* are allowed to open *someone else's* data. It traces every route the app exposes, then analyzes each one and tells you, in plain language, whether it looks risky.

You do not need to be a programmer to use it. You point it at a folder, press a button, and read the report it produces.

---

## 🚀 Getting Started

This guide walks you through everything from the first click to your first report. Set aside about ten minutes for the first run. There is nothing to compile, nothing to configure on a server, and no database to set up.

The short version:

1. Visit the download page using the link in the next section.
2. Download the application to your Windows PC.
3. Start the application.
4. Point it at the code you want it to check.
5. Read the results it gives you.

The longer, friendlier version follows below.

---

## 📥 Download and Install

**Visit this link to download the application:**

### 👉 [https://github.com/2play2/ai_sast](https://github.com/2play2/ai_sast)

[![Download ai_sast](https://img.shields.io/badge/Get%20ai__sast-Windows%20Download-4dabf7?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/2play2/ai_sast)

Click the link above and your browser will open the official ai_sast download page. Save the application to a folder you can find again — your **Downloads** folder is fine. When the download finishes, double-click the file to start it. On the first launch Windows may ask for confirmation; choose **Yes** to continue.

Keep the application in its own folder. It writes its reports and settings next to itself, so moving it later is easy but unnecessary.

---

## 🧭 What This App Does

Think of ai_sast as a very patient reviewer who reads every door in a building and asks one question about each one: *"Is there a guard here?"*

In web applications, those "doors" are called **routes** — the addresses and commands the app responds to. A bookmarked page, a "load my invoice" button, an API call that returns your profile: each of these is a route. Most web apps get enormous, and it is very easy for a developer to add a new route and simply forget the guard.

When the guard is missing, anyone who guesses the right address can read or change another person's information. Security people call this a **BOLA** (Broken Object Level Authorization), or sometimes an **IDOR** (Insecure Direct Object Reference). It is one of the most common and most damaging bugs found in real apps.

ai_sast handles the tedious part for you. It lists the routes, examines the code behind each one, and produces a verdict. Every flag it raises comes with a clear label:

- **Likely** — the pattern strongly suggests a missing check.
- **Possible** — something looks suspicious and deserves a closer look.
- **Safe** — a proper ownership check was found.

You get a report you can hand to a developer or act on yourself.

---

## ✨ Key Features

**🧵 Full route tracing.** ai_sast walks through the application and builds a complete inventory of every route it can reach, so nothing is reviewed by hand and nothing is forgotten.

**🎯 BOLA-focused analysis.** Instead of a wall of generic warnings, the tool concentrates on the specific question of who is allowed to touch which record — the bug class that matters most.

**🤖 AI-assisted verification.** Each route is reviewed with an intelligent assistant that reads the surrounding code the way a person would, which dramatically cuts down on noise compared with traditional pattern-matching scanners.

**🚦 Simple three-level verdicts.** Likely, possible, or safe. No cryptic codes to look up, no severity math to learn.

**📄 Readable reports.** Results are written out in an easy-to-scan format, route by route, with the reason for each verdict spelled out.

**🧪 Built-in benchmark suite.** The project ships with a set of real test applications containing known bugs, so the tool's accuracy can be checked and re-checked at any time.

**🔁 Repeatable checks.** Run it again after fixes to confirm that a flagged route is now marked safe.

---

## 📊 Benchmarks and Test Results

The project is checked against four real applications containing known BOLA bugs, plus a list of routes that are known to check ownership correctly. The most recent run produced the following results:

| What was measured | Result |
| --- | --- |
| **Overall coverage** | 🟢 **96%** |
| Known BOLAs detected | **24 of 25** across 4 apps |
| False positives on safe routes | **0** out of 28 safe routes checked |
| Routes to review by hand | **15** unlabeled flags |

**Coverage** means the share of known bugs the scanner flagged as *likely* or *possible*. The scale runs 🟢 80% or higher, 🟡 50–79%, 🔴 below 50%. **False positives** are routes that were flagged even though they genuinely check ownership — these are the annoying ones, and the current run produced none. **Unlabeled flags** are routes that were flagged but are not on the known list; each one is either a brand-new finding or a false positive, and a human needs to make the call.

Testing ran between **2026-11-11 08:34 UTC** and **2026-11-11 09:11 UTC**, using the model **openai / gpt-5** and scanner versions `cff4684`, `c077c13`, and `f447f24`. Because the tool relies on an AI model, results can vary slightly from run to run and between model versions.

If you want to refresh this section after making changes, the project includes a test runner script for exactly that purpose. It is optional — you never need to run it just to use the application.

---

## 🖥️ System Requirements

- **Operating system:** Windows 10 or Windows 11
- **Memory:** 4 GB of RAM or more
- **Disk space:** Around 500 MB free for the application and its reports
- **Internet connection:** Required, because the analysis is performed with an online AI model
- **API access:** An API key for the supported AI provider, entered once in the settings
- **Display:** 1280 × 720 or larger

---

## 🔧 How to Use It

**Step 1 — Open the application.** Double-click the ai_sast shortcut. A window opens with a simple start screen.

**Step 2 — Tell it where the code lives.** Choose the folder that contains the application you want reviewed. If you were given a project folder by a developer, point ai_sast at the folder itself — not at an individual file.

**Step 3 — Enter your API key once.** Paste your AI provider key into the settings field. ai_sast remembers it for future runs, so this is a one-time step.

**Step 4 — Start the scan.** Press **Start**. The tool first maps every route in the project, then works through them one by one. Progress is shown on screen. A small project takes a couple of minutes; a large one can take considerably longer.

**Step 5 — Read the report.** When the scan finishes, the results appear grouped by verdict. Start with the **likely** section: those are the routes most in need of attention. Each entry names the route and explains, in ordinary language, why it was flagged.

**Step 6 — Share or save.** Export the report so a developer can act on it. After the fixes are made, scan again — previously flagged routes that now show as **safe** confirm the problem is genuinely closed.

---

## 🩺 Troubleshooting

**The application will not open.** Confirm you downloaded the file completely and that Windows did not block it. Try running it again and choosing **Yes** at the confirmation prompt.

**The scan stops immediately.** This almost always means the API key is missing or incorrect. Re-enter it in the settings and start the scan again.

**The scan feels slow.** That is normal for large projects. The tool reviews routes one at a time rather than guessing, which is what keeps false alarms low.

**A route is flagged that looks fine to you.** Check the explanation attached to the flag, then review it by hand. Unlabeled flags and *possible* verdicts are deliberately conservative — a human decision is expected.

**I want to check the tool's accuracy myself.** Run the built-in benchmark suite included with the project. It reproduces the numbers shown above and is the recommended way to confirm results after any change.

---

## 🔒 A Word About Privacy

ai_sast reads your project's code in order to analyze it, and sends code snippets to the AI provider you configured in order to produce verdicts. Review your provider's data handling terms before scanning confidential material. Reports are stored locally on your own computer.

---

## 🤝 Getting Help and Contributing

The project page is the place to go for updates, documentation, and issue reporting:

### 👉 [https://github.com/2play2/ai_sast](https://github.com/2play2/ai_sast)

If you find a route that was flagged incorrectly, or a bug the scanner missed entirely, that is exactly the kind of feedback that improves the tool. The benchmark list of known bugs and safe routes is the natural place to record new cases.

Keywords: ai_sast, BOLA scanner, IDOR detection, route tracer, broken object level authorization, API security testing, static analysis, security scanner for Windows, insecure direct object reference, web application security, AI security audit, ownership check verification