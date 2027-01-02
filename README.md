# Awesome Skydive [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source apps that use your computer while you talk to them, like Skydive in ChatGPT, compared side by side.

Every fact comes from the project's own README, releases or website, as of the day we added it (December 23, 2026 to January 1, 2027).
The speed and success numbers are the authors' own, and we haven't checked them.
Star counts update live.

## Contents

- [Apps that use your computer](#apps-that-use-your-computer)
- [Apps on your phone](#apps-on-your-phone)
- [Your Mac's agent from your phone](#your-macs-agent-from-your-phone)
- [Screenshots](#screenshots)
- [Tools for agents](#tools-for-agents)
- [Research](#research)
- [Agents from before Skydive](#agents-from-before-skydive)
- [Open models](#open-models)
- [Commercial apps](#commercial-apps)

## Apps that use your computer

These open-source apps run on your computer.
You talk, and the app clicks and types for you.
They're sorted by GitHub stars on January 1, 2027.

Who makes each app, and the model it uses:

| Project                                                                   | Stars                                                                                             | Made by            | Released   | Default model                                                                 | Author's numbers                                                         |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------ | ---------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Freefall](https://github.com/walidboulanouar/freefall)                   | ![stars](https://img.shields.io/github/stars/walidboulanouar/freefall?label=&style=flat-square)   | Walid Boulanouar   | 2026‑12‑15 | One per provider, such as gpt‑6‑luna on OpenAI                                | 23 ms for a command that needs no model, 1.7 s for a click               |
| [Opensky](https://github.com/saadkamal/opensky)                           | ![stars](https://img.shields.io/github/stars/saadkamal/opensky?label=&style=flat-square)          | Saad Kamal         | 2026‑12‑14 | Your ChatGPT plan, or Qwen3‑VL 2B on your computer                            | 266 ms for “scroll down”                                                 |
| [DeskDive](https://github.com/lymvista/DeskDive)                          | ![stars](https://img.shields.io/github/stars/lymvista/DeskDive?label=&style=flat-square)          | lymvista           | 2026‑12‑15 | You choose                                                                    | 5.74 ms to capture a 1080p screen                                        |
| [Skyfall](https://github.com/PycKamil/skyfall)                            | ![stars](https://img.shields.io/github/stars/PycKamil/skyfall?label=&style=flat-square)           | Kamil Pyć          | 2026‑12‑21 | Gemma 4 E2B on your Mac                                                       | The right first action in 10 of 11 everyday requests, a click in 1.15 s  |
| [StarDive](https://github.com/starixs/StarDive)                           | ![stars](https://img.shields.io/github/stars/starixs/StarDive?label=&style=flat-square)           | Starixs            | 2026‑12‑16 | Doubao Seed 2.2 Turbo                                                         | –                                                                        |
| [Dive Makeup](https://github.com/web-casa/divemakeup)                     | ![stars](https://img.shields.io/github/stars/web-casa/divemakeup?label=&style=flat-square)        | web.casa           | 2026‑12‑17 | You choose: Qwen Omni, Gemini Live, gpt‑realtime‑2.1, Doubao or a local model | Under 30 ms to stop when you say stop                                    |
| [Open Skydive (Valen)](https://github.com/Valen-Team/Valen-Skydive)       | ![stars](https://img.shields.io/github/stars/Valen-Team/Valen-Skydive?label=&style=flat-square)   | Valen              | 2026‑12‑15 | You choose, such as gpt‑6.1‑terra on OpenAI                                   | –                                                                        |
| [TipTour](https://github.com/milind-soni/tiptour-macos)                   | ![stars](https://img.shields.io/github/stars/milind-soni/tiptour-macos?label=&style=flat-square)  | Milind Soni        | 2026‑04‑08 | GPT‑Realtime‑2.1 or Gemini 4 Live                                             | –                                                                        |
| [LocalDive](https://github.com/EschatiaLabs/localdive)                    | ![stars](https://img.shields.io/github/stars/EschatiaLabs/localdive?label=&style=flat-square)     | Eschatia Labs      | 2026‑12‑15 | Qwen3.5 2B, 4B or 27B with Ollama, picked by memory                           | –                                                                        |
| [TerpPilot](https://github.com/OnlyTerp/TerpPilot)                        | ![stars](https://img.shields.io/github/stars/OnlyTerp/TerpPilot?label=&style=flat-square)         | OnlyTerp           | 2026‑12‑22 | You choose, best tested on Claude and ChatGPT plans                           | Presses “Go to home” 0.3 s after your last word                          |
| [iCode Dive](https://github.com/icodehq/icode-dive)                       | ![stars](https://img.shields.io/github/stars/icodehq/icode-dive?label=&style=flat-square)         | iCode              | 2026‑12‑15 | Qwen‑Omni‑Realtime or Gemini Live                                             | 44 of 48 voice tasks with Qwen‑Omni‑Realtime                             |
| [openSkydive (ThinkFlowLab)](https://github.com/ThinkFlowLab/openSkydive) | ![stars](https://img.shields.io/github/stars/ThinkFlowLab/openSkydive?label=&style=flat-square)   | ThinkFlowLab       | 2026‑12‑16 | Qwen4‑35B‑A3B on OpenRouter                                                   | 218 clicks a minute, 10 for its older agent                              |
| [Jiwa](https://github.com/AryaBandhu/jiwa)                                | ![stars](https://img.shields.io/github/stars/AryaBandhu/jiwa?label=&style=flat-square)            | Arya Bandhu        | 2026‑12‑17 | You choose: Gemini, OpenRouter or OpenAI                                      | –                                                                        |
| [Benson](https://github.com/kenveroworks/benson)                          | ![stars](https://img.shields.io/github/stars/kenveroworks/benson?label=&style=flat-square)        | Kenvero            | 2026‑12‑17 | Claude Haiku 5.5                                                              | –                                                                        |
| [VoiceDive](https://github.com/KinGao294/voicedive)                       | ![stars](https://img.shields.io/github/stars/KinGao294/voicedive?label=&style=flat-square)        | Kin Gao            | 2026‑12‑31 | You choose: OpenRouter, DeepSeek, Qwen, Kimi, OpenAI or a local model         | 17 minutes of use for $0.057 on OpenRouter                               |
| [Kalino](https://github.com/anycua/kalino)                                | ![stars](https://img.shields.io/github/stars/anycua/kalino?label=&style=flat-square)              | AnyCUA             | 2026‑12‑21 | You choose: your ChatGPT plan, Claude, DeepSeek or your own Qwen4             | First among open‑source agents on SkyBench, 3 of 3 forms in 68 s         |
| [Notchling](https://github.com/Souravdey777/notchling)                    | ![stars](https://img.shields.io/github/stars/Souravdey777/notchling?label=&style=flat-square)     | Sourav Dey         | 2026‑12‑18 | Claude Haiku 5.5 or Sonnet 5.5                                                | –                                                                        |
| [Airglide](https://github.com/castor639/airglide)                         | ![stars](https://img.shields.io/github/stars/castor639/airglide?label=&style=flat-square)         | castor639          | 2026‑12‑15 | You choose                                                                    | 10 of 10 right on the first try, Freefall 3 of 10                        |
| [Open Skydive (Steelman)](https://github.com/Steelman-Labs/open-skydive)  | ![stars](https://img.shields.io/github/stars/Steelman-Labs/open-skydive?label=&style=flat-square) | Steelman Labs      | 2026‑12‑14 | You choose, with Dexter‑1 0.8B for the mouse                                  | –                                                                        |
| [Dardo](https://github.com/manurueda/dardo)                               | ![stars](https://img.shields.io/github/stars/manurueda/dardo?label=&style=flat-square)            | Manu Rueda         | 2026‑12‑22 | Your Claude plan, through Claude Code                                         | Hears a sentence in 58 ms, clicks in 2 ms                                |
| [OpenDive (elreco)](https://github.com/elreco/opendive)                   | ![stars](https://img.shields.io/github/stars/elreco/opendive?label=&style=flat-square)            | Alexandre Le Corre | 2026‑12‑16 | You choose, with your ChatGPT plan suggested first                            | First click in 1.91 s with Gemini 4 Live                                 |
| [Versailles](https://github.com/graseeel/Versailles)                      | ![stars](https://img.shields.io/github/stars/graseeel/Versailles?label=&style=flat-square)        | Gabriel Grasel     | 2026‑12‑22 | You choose a decision model, such as Jev or Gemini, and a text model          | First action 245 ms after speech ends, median, in its own bench with Jev |
| [OpenSkydive (nafisfaysal)](https://github.com/nafisfaysal/OpenSkydive)   | ![stars](https://img.shields.io/github/stars/nafisfaysal/OpenSkydive?label=&style=flat-square)    | Nafis Faysal       | 2026‑12‑15 | You choose: Apple Intelligence, Qwen3 4B, Ollama or a cloud API               | First click in 341 ms, Freefall 605 ms                                   |
| [Hover](https://github.com/promptadvisers/hover)                          | ![stars](https://img.shields.io/github/stars/promptadvisers/hover?label=&style=flat-square)       | promptadvisers     | 2026‑12‑20 | You choose: your ChatGPT or Claude plan, an API key or Ollama                 | Five safety checks in 144 ms, median                                     |
| [OpenDive (zicojiao)](https://github.com/zicojiao/opendive)               | ![stars](https://img.shields.io/github/stars/zicojiao/opendive?label=&style=flat-square)          | Zico               | 2026‑12‑16 | Gemini Live                                                                   | –                                                                        |
| [OpenSky (Abhishek764)](https://github.com/Abhishek764/opensky)           | ![stars](https://img.shields.io/github/stars/Abhishek764/opensky?label=&style=flat-square)        | Abhishek Kumar     | 2026‑12‑15 | You choose                                                                    | 80 to 150 ms for a direct press                                          |
| [OpenDive (BOT‑HARI‑01)](https://github.com/BOT-HARI-01/opendive)         | ![stars](https://img.shields.io/github/stars/BOT-HARI-01/opendive?label=&style=flat-square)       | Hari Vinayak       | 2026‑12‑15 | Gemini Live                                                                   | 53 of 57 tasks, 1.2 s median                                             |
| [OsmoDive](https://github.com/shreyvaughn/osmodive)                       | ![stars](https://img.shields.io/github/stars/shreyvaughn/osmodive?label=&style=flat-square)       | Shrey Vaughn       | 2026‑12‑19 | Your Claude or ChatGPT plan, Claude first                                     | –                                                                        |
| [SkydiveKit](https://github.com/weishuyue/SkydiveKit)                     | ![stars](https://img.shields.io/github/stars/weishuyue/SkydiveKit?label=&style=flat-square)       | weishuyue          | 2026‑12‑15 | DeepSeek                                                                      | –                                                                        |
| [OpenSkyDrive](https://github.com/OpenSkyDrive/openskydrive)              | ![stars](https://img.shields.io/github/stars/OpenSkyDrive/openskydrive?label=&style=flat-square)  | Open Sky Drive     | 2026‑12‑19 | OpenAI Realtime                                                               | Under a second from listening to acting                                  |
| [Mikuda](https://github.com/ferdousmikdad/Mikuda)                         | ![stars](https://img.shields.io/github/stars/ferdousmikdad/Mikuda?label=&style=flat-square)       | Ferdous Mikdad     | 2026‑12‑19 | You choose: Claude, your ChatGPT plan, Gemini or a local model                | –                                                                        |
| [Kelpie](https://github.com/HenriGrimm/Kelpie)                            | ![stars](https://img.shields.io/github/stars/HenriGrimm/Kelpie?label=&style=flat-square)          | Henri Grimm        | 2026‑12‑18 | Qwen4‑35B‑A3B on your machine, Qwen3.5‑9B with 16 to 24 GB                    | –                                                                        |
| [UltraDive](https://github.com/ReallyFloppyPenguin/UltraDive)             | ![stars](https://img.shields.io/github/stars/ReallyFloppyPenguin/UltraDive?label=&style=flat-square) | ReallyFloppyPenguin | 2026‑12‑18 | You choose: your Claude plan, OpenRouter, Ollama or others                    | 8 of 8 desktop and browser tasks, 7.1 s on average                       |

Where each app runs, and what it can use:

| Project                    | Mac         | Windows | Linux | Local models | ChatGPT plan | Voice | Notes                                                                            |
| -------------------------- | ----------- | ------- | ----- | ------------ | ------------ | ----- | -------------------------------------------------------------------------------- |
| Freefall                   | Unnotarized | Beta    | Beta  | ✓            | ✓            | Both  | Has an MCP server.                                                               |
| Opensky                    | Notarized   | ✓       | ✓     | ✓            | ✓            | Both  | The Windows app is signed too.                                                   |
| DeskDive                   | Unnotarized | ✓       | ✓     | ✓            | –            | Both  | Runs on Intel Macs.                                                              |
| Skyfall                    | Notarized   | –       | –     | ✓            | –            | Local | Apple silicon and macOS 27 only. Runs entirely on your Mac. Asks before it acts. |
| StarDive                   | ?           | ✓       | Beta  | ✓            | –            | Both  | In Mandarin. Free for noncommercial use only.                                    |
| Dive Makeup                | Notarized   | ✓       | Beta  | ✓            | –            | Both  | Runs on Intel Macs. Acts without asking by default.                              |
| Open Skydive (Valen)       | Notarized   | ✓       | ✓     | ✓            | ✓            | Both  | Local Mandarin and English speech. Guide Only mode points, and you click.        |
| TipTour                    | Notarized   | –       | –     | –            | ✓            | Both  | Takes one action per turn.                                                       |
| LocalDive                  | CLI         | ✓       | ✓     | ✓            | –            | Local | Runs in 8 GB of memory.                                                          |
| TerpPilot                  | –           | ✓       | –     | ✓            | ✓            | Both  | Asks before it sends, posts, buys or deletes.                                    |
| iCode Dive                 | Unnotarized | ✓       | ✓     | –            | –            | Cloud | Hands tasks to coding agents such as Claude Code.                                |
| openSkydive (ThinkFlowLab) | Unnotarized | ✓       | ✓     | ✓            | –            | Both  | Logs passwords in plain text.                                                    |
| Jiwa                       | Unnotarized | ✓       | –     | –            | –            | ?     | Understands Hindi and Hinglish.                                                  |
| Benson                     | ?           | ✓       | ✓     | –            | –            | Local | Hides passwords in its screenshots.                                              |
| VoiceDive                  | Unnotarized | Beta    | –     | ✓            | –            | Local | Apple silicon and macOS 26 only. Made for Mandarin first. Speaks its replies. Free for noncommercial use only. |
| Kalino                     | Unnotarized | ✓       | ✓     | ✓            | ✓            | Local | Hears you while it works.                                                        |
| Notchling                  | Unnotarized | –       | –     | ✓            | –            | Local | Lives in the Mac's notch.                                                        |
| Airglide                   | Unnotarized | ✓       | –     | ✓            | –            | Local | Many tasks need no model.                                                        |
| Open Skydive (Steelman)    | Source      | –       | –     | Partly       | –            | Local | Acts while you're still talking.                                                 |
| Dardo                      | Notarized   | Beta    | Beta  | ✓            | ✓            | Local | On a Mac you talk to it; there's no place to type.                               |
| OpenDive (elreco)          | Unnotarized | ✓       | ✓     | ✓            | ✓            | Both  | Built on Opensky. Runs on Intel Macs.                                            |
| Versailles                 | Notarized   | –       | –     | ✓            | ✓            | Both  | Apple silicon only. Simple commands need no model.                               |
| OpenSkydive (nafisfaysal)  | Source      | –       | –     | ✓            | –            | Local | Asks before it clicks.                                                           |
| Hover                      | Notarized   | Beta    | Beta  | ✓            | ✓            | Cloud | Runs on Intel Macs. Voice through Gemini Live or Fish Audio, with your own key.  |
| OpenDive (zicojiao)        | Unnotarized | –       | –     | –            | –            | Cloud | Works with Gemini Live only.                                                     |
| OpenSky (Abhishek764)      | Source      | ✓       | ✓     | ✓            | –            | Local | Made for Windows first.                                                          |
| OpenDive (BOT‑HARI‑01)     | Beta        | Beta    | ✓     | ✓            | –            | Both  | Runs on GNOME Wayland and Android.                                               |
| OsmoDive                   | Source      | Beta    | –     | ✓            | ✓            | Both  | Runs on Intel Macs. Sends anonymous usage data unless you turn it off.           |
| SkydiveKit                 | DSH plugin  | Beta    | –     | –            | –            | Local | Built on Opensky. Runs inside DeepSeek Harness.                                  |
| OpenSkyDrive               | Unnotarized | –       | –     | –            | –            | Cloud | Runs on Intel Macs. Shows what each request costs.                               |
| Mikuda                     | Unnotarized | ✓       | Beta  | ✓            | ✓            | Both  | Made for Windows first. Understands Bangla.                                      |
| Kelpie                     | Notarized   | ✓       | –     | ✓            | –            | Local | Runs entirely on your machine. Needs 16 GB of memory.                            |
| UltraDive                  | Unnotarized | ✓       | ✓     | ✓            | –            | Both  | Apple silicon only on Mac. Has an MCP server. Waits before it sends or buys.     |

✓ means yes, – means no and ? means the project doesn't say.
Beta means the project calls that version a beta or a preview.
In the Mac column, Notarized means the app opens normally.
Unnotarized means that macOS asks you to allow the app first.
Source means that you build it yourself, and CLI means that it runs in Terminal.
Released is the date of the first GitHub release, or the date that the repo was created when there's no release.

## Apps on your phone

These apps run on your phone.

| Project                                                               | Stars                                                                                         | Made by        | Released   | Runs on                 | Model                                    | Install      | Author's numbers               | Notes                          |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------- | ---------- | ----------------------- | ---------------------------------------- | ------------ | ------------------------------ | ------------------------------ |
| [Joyride](https://github.com/fundotinc/joyride)                       | ![stars](https://img.shields.io/github/stars/fundotinc/joyride?label=&style=flat-square)      | Fun Inc        | 2026‑12‑16 | Android                 | Your ChatGPT Skydive                     | APK          | Screen video at up to 30 fps   | Sessions end after 10 minutes. |
| [Skyphone](https://github.com/qybaihe/skyphone)                       | ![stars](https://img.shields.io/github/stars/qybaihe/skyphone?label=&style=flat-square)       | Timo Zhang     | 2026‑12‑21 | Android                 | Your ChatGPT Skydive                     | APK          | 0.93 s median for each step    | Doesn't ask before it acts.    |
| [Freefall (colonelpanic8)](https://github.com/colonelpanic8/freefall) | ![stars](https://img.shields.io/github/stars/colonelpanic8/freefall?label=&style=flat-square) | Ivan Malison   | 2026‑12‑15 | Android, Linux, Windows | Your ChatGPT Skydive                     | APK, F‑Droid | Screen capture in about 100 ms | Has no Mac app.                |
| [Freedive](https://github.com/LarryWg/freedive)                       | ![stars](https://img.shields.io/github/stars/LarryWg/freedive?label=&style=flat-square)       | Larry Wang     | 2026‑12‑16 | Android                 | You choose, with GPT‑6.3 Astra suggested | APK          | First action in 2.7 s median   | In beta.                       |
| [skydive-ios](https://github.com/JuanQuenga/skydive-ios)              | ![stars](https://img.shields.io/github/stars/JuanQuenga/skydive-ios?label=&style=flat-square) | Juan Quenga    | 2026‑12‑18 | iPhone                  | Your ChatGPT Skydive                     | Xcode        | –                              | Can turn off other VPNs.       |
| [Mobile Dive](https://github.com/PallavAg/mobile-dive)                | ![stars](https://img.shields.io/github/stars/PallavAg/mobile-dive?label=&style=flat-square)   | Pallav Agarwal | 2026‑12‑18 | iPhone                  | Your ChatGPT Skydive                     | TestFlight   | –                              | Needs Developer Mode.          |

Your ChatGPT Skydive means that the app uses Skydive in your own ChatGPT account.
These apps connect to it in ways that OpenAI doesn't document.

## Your Mac's agent from your phone

These apps let you talk from your phone to the agent on your Mac.

| Project                                             | Made by       | Released   | On the phone | Voice to any agent | Touch control | Price                                                                               | Notes                  |
| --------------------------------------------------- | ------------- | ---------- | ------------ | ------------------ | ------------- | ----------------------------------------------------------------------------------- | ---------------------- |
| [Pocketdive](https://github.com/Samraaj/Pocketdive) | Samraaj Bath  | 2026‑12‑15 | Browser      | ✓                  | –             | Free                                                                                | GPL‑3.0. You build it. |
| [Skywire](https://skywireremote.com)                | 95 Percentile | 2026‑12‑16 | iPhone app   | ✓                  | ✓             | Free to try. $29 once for all your Macs for the first 500 buyers, then $79 per Mac. | Made by us.            |

## Screenshots

Each picture comes from the project's own README or website.

<table>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/walidboulanouar/freefall"><img src="https://raw.githubusercontent.com/walidboulanouar/freefall/5eacc6ac6225f3ae2a6d122ddeb70dbf8dff1f9d/assets/freefall-app-confirm-light.png" alt="Freefall asks to confirm a click on Search, with Cancel and Now buttons" width="260"></a><br><a href="https://github.com/walidboulanouar/freefall">Freefall</a></td>
    <td align="center" width="33%"><a href="https://github.com/saadkamal/opensky"><img src="https://raw.githubusercontent.com/saadkamal/opensky/841e939370745919cfcafa5df545ac159dd1b44d/docs/demo/opensky.gif" alt="Opensky hears “Can you pull up the reviews?” on a shopping page" width="260"></a><br><a href="https://github.com/saadkamal/opensky">Opensky</a></td>
    <td align="center" width="33%"><a href="https://github.com/lymvista/DeskDive"><img src="https://raw.githubusercontent.com/lymvista/DeskDive/d4123d035af03404ada3c10ddb33e194203e0211/assets/deskdive-demo.gif" alt="DeskDive's demo next to an Excalidraw board" width="260"></a><br><a href="https://github.com/lymvista/DeskDive">DeskDive</a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/web-casa/divemakeup"><img src="https://raw.githubusercontent.com/web-casa/divemakeup/8647d68428f798de563b984fe132c82656c07beb/docs/screenshots/en/macos-real-desktop.png" alt="Dive Makeup's model settings on a Mac" width="260"></a><br><a href="https://github.com/web-casa/divemakeup">Dive Makeup</a></td>
    <td align="center" width="33%"><a href="https://github.com/icodehq/icode-dive"><img src="https://raw.githubusercontent.com/icodehq/icode-dive/031b6c779c103e57aefb12d041a3adb7d69c72fb/docs/assets/demo/orb-agent-preview.gif" alt="iCode Dive prepares a task for a coding agent" width="260"></a><br><a href="https://github.com/icodehq/icode-dive">iCode Dive</a></td>
    <td align="center" width="33%"><a href="https://github.com/EschatiaLabs/localdive"><img src="https://raw.githubusercontent.com/EschatiaLabs/localdive/18598b3a3b1b500cc07b64560c9d619a054d445c/demo/v5/en.webp" alt="LocalDive listens below a settings page" width="260"></a><br><a href="https://github.com/EschatiaLabs/localdive">LocalDive</a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/castor639/airglide"><img src="https://getairglide.pages.dev/posters/launch.jpg" alt="Airglide opens a chart in Preview" width="260"></a><br><a href="https://github.com/castor639/airglide">Airglide</a></td>
    <td align="center" width="33%"><a href="https://github.com/ThinkFlowLab/openSkydive"><img src="https://raw.githubusercontent.com/ThinkFlowLab/openSkydive/f2e35cdc9d5f1264e6f77b58af9255ebc4da8287/assets/demo/real-hotkey-form.gif" alt="openSkydive's command bar with a form to fill in" width="260"></a><br><a href="https://github.com/ThinkFlowLab/openSkydive">openSkydive (ThinkFlowLab)</a></td>
    <td align="center" width="33%"><a href="https://github.com/nafisfaysal/OpenSkydive"><img src="https://raw.githubusercontent.com/nafisfaysal/OpenSkydive/cbc92f4fd0fa374b2f54f3bee4c431bd94816120/docs/previews/practice.gif" alt="OpenSkydive circles the Star button in its practice note" width="260"></a><br><a href="https://github.com/nafisfaysal/OpenSkydive">OpenSkydive (nafisfaysal)</a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/elreco/opendive"><img src="https://raw.githubusercontent.com/elreco/opendive/c0684e4b972274195d97d0a3f77753616ffc7b75/docs/demo/drive.gif" alt="OpenDive draws a flowchart in Excalidraw from a Google Sheet" width="260"></a><br><a href="https://github.com/elreco/opendive">OpenDive (elreco)</a></td>
    <td align="center" width="33%"><a href="https://github.com/BOT-HARI-01/opendive"><img src="https://raw.githubusercontent.com/BOT-HARI-01/opendive/83a6d0b8f60ea847ab7febfd25c73bd1b34aee1d/docs/demo/opendive-demo.jpg" alt="OpenDive plays a video on YouTube" width="260"></a><br><a href="https://github.com/BOT-HARI-01/opendive">OpenDive (BOT-HARI-01)</a></td>
    <td align="center" width="33%"><a href="https://github.com/OpenSkyDrive/openskydrive"><img src="https://raw.githubusercontent.com/OpenSkyDrive/openskydrive/f1d18ba48c877105c92631fa759da06a02d36698/assets/demo/search.gif" alt="OpenSkyDrive searches YouTube" width="260"></a><br><a href="https://github.com/OpenSkyDrive/openskydrive">OpenSkyDrive</a></td>
  </tr>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/fundotinc/joyride"><img src="https://raw.githubusercontent.com/fundotinc/joyride/a4afc71f01ec98d5f09ac5f3c7927a62e9ee77b6/docs/widget.png" alt="Joyride's Start button and Home Screen widget on Android" height="320"></a><br><a href="https://github.com/fundotinc/joyride">Joyride</a></td>
    <td align="center" width="33%"><a href="https://github.com/LarryWg/freedive"><img src="https://raw.githubusercontent.com/LarryWg/freedive/cb670de257fc8ce84e62dd7118159d6c2af85426/website/assets/beta/command.gif" alt="Freedive takes a typed task on Android" height="320"></a><br><a href="https://github.com/LarryWg/freedive">Freedive</a></td>
    <td align="center" width="33%"><a href="https://github.com/PallavAg/mobile-dive"><img src="https://raw.githubusercontent.com/PallavAg/mobile-dive/8fcd2f3e5ce1ccc02f9dd8287e25390afe6cc1d2/Website/public/listening.webp" alt="Mobile Dive listens on an iPhone" height="320"></a><br><a href="https://github.com/PallavAg/mobile-dive">Mobile Dive</a></td>
  </tr>
</table>

## Tools for agents

These tools let an agent that you already use see and control your computer.

| Project                                                             | Stars                                                                                             | Made by        | Released   | Runs on             | Model                                     | Author's numbers                                          | Notes                                              |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------- | ---------- | ------------------- | ----------------------------------------- | --------------------------------------------------------- | -------------------------------------------------- |
| [Cua](https://github.com/trycua/cua)                                | ![stars](https://img.shields.io/github/stars/trycua/cua?label=&style=flat-square)                 | Cua            | 2025‑01‑31 | Mac, Windows, Linux | Your own agent and model                  | –                                                         | Drives apps and browsers.                          |
| [skydive‑mac‑cli](https://github.com/PallavAg/skydive-mac-cli)      | ![stars](https://img.shields.io/github/stars/PallavAg/skydive-mac-cli?label=&style=flat-square)   | Pallav Agarwal | 2026‑12‑16 | Mac                 | Your ChatGPT Skydive                      | –                                                         | Lets any agent on your Mac hand a task to Skydive. |
| [OpenSkydive (Mars)](https://github.com/Mars-CRM-Agent/OpenSkydive) | ![stars](https://img.shields.io/github/stars/Mars-CRM-Agent/OpenSkydive?label=&style=flat-square) | MarsDataAI     | 2026‑12‑16 | Mac, Windows beta   | Your agent over MCP, or Qwen4 on your Mac | 10 of 10 tasks in 5.3 s median, Skydive 9 of 10 in 10.2 s | Notarized.                                         |

## Research

| Project                                                     | Stars                                                                                            | Made by                    | Released   | Model                                                                      | Author's numbers                              | What it is                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------- | ---------- | -------------------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| [MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)       | ![stars](https://img.shields.io/github/stars/MiG-NJU/MiniSkydive?label=&style=flat-square)       | Nanjing University         | 2026‑12‑16 | You choose, DeepSeek‑V4.1‑Flash in its tests                               | 47.5% on OSWorld‑Verified                     | A paper and the Skydive‑Arena benchmark.       |
| [AmphionLive](https://github.com/AmphionTeam/AmphionLive)   | ![stars](https://img.shields.io/github/stars/AmphionTeam/AmphionLive?label=&style=flat-square)   | Amphion Team               | 2026‑11‑12 | AmphionLive‑1.0, its own model                                             | A tool call in as little as 0.7 s             | Open voice models that listen while they talk. |
| [NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | ![stars](https://img.shields.io/github/stars/TianyuCodings/NanoSkydive?label=&style=flat-square) | Tianyu                     | 2026‑12‑15 | gpt‑6.1‑terra on OpenRouter                                                | First action in about 1 to 1.5 s              | The agent loop in 900 lines.                   |
| [Doppio](https://github.com/bigai-nlco/Doppio)              | ![stars](https://img.shields.io/github/stars/bigai-nlco/Doppio?label=&style=flat-square)         | BIGAI                      | 2026‑12‑17 | gpt‑6.1‑terra with Jev 1.14                                                | –                                             | An agent that you can interrupt.               |
| [FlashCUA](https://github.com/Pranjal2041/FlashCUA)         | ![stars](https://img.shields.io/github/stars/Pranjal2041/FlashCUA?label=&style=flat-square)      | Carnegie Mellon University | 2026‑12‑18 | Qwen4‑35B‑A3B, or Inkling 2 Small, DeepSeek‑V4.1‑Flash or Muse Glimmer 1.5 | 219 ms per Aim Trainer target, Skydive 504 ms | A vLLM fork for B300 GPUs and a Mac client.    |

## Agents from before Skydive

These agents also use a computer, and they came out before Skydive.

| Project                                                                           | Stars                                                                                                      | Made by                                 | Released   | Runs on             | Default model                   | Author's numbers                                             | Notes                                    |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------- | ---------- | ------------------- | ------------------------------- | ------------------------------------------------------------ | ---------------------------------------- |
| [Browser Use](https://github.com/browser-use/browser-use)                         | ![stars](https://img.shields.io/github/stars/browser-use/browser-use?label=&style=flat-square)             | Browser Use                             | 2024‑11‑06 | Browser             | bu‑4.0                          | 97.6% on Stealth Bench V2, a test of getting past bot checks | Works in the browser only.               |
| [goose](https://github.com/aaif-goose/goose)                                      | ![stars](https://img.shields.io/github/stars/aaif-goose/goose?label=&style=flat-square)                    | Agentic AI Foundation, founded by Block | 2024‑09‑10 | Mac, Windows, Linux | You choose                      | –                                                            | Works with more than 85 model providers. |
| [UI‑TARS Desktop](https://github.com/bytedance/UI-TARS-desktop)                   | ![stars](https://img.shields.io/github/stars/bytedance/UI-TARS-desktop?label=&style=flat-square)           | ByteDance                               | 2025‑01‑22 | Mac, Windows        | UI‑TARS‑1.5                     | –                                                            | Archived on November 9, 2026.            |
| [Agent S](https://github.com/simular-ai/Agent-S)                                  | ![stars](https://img.shields.io/github/stars/simular-ai/Agent-S?label=&style=flat-square)                  | Simular                                 | 2024‑11‑27 | Mac app             | gpt‑6.1‑sol with UI‑TARS‑1.5‑7B | 72.6% on OSWorld                                             | Can work in a Linux VM.                  |
| [Self‑Operating Computer](https://github.com/OthersideAI/self-operating-computer) | ![stars](https://img.shields.io/github/stars/OthersideAI/self-operating-computer?label=&style=flat-square) | OthersideAI                             | 2023‑12‑06 | Python              | gpt‑4o                          | –                                                            | Takes voice input.                       |
| [TuriX](https://github.com/TurixAI/TuriX-CUA)                                     | ![stars](https://img.shields.io/github/stars/TurixAI/TuriX-CUA?label=&style=flat-square)                   | TuriX                                   | 2025‑08‑04 | Mac                 | TuriX's own models              | 64.2% on OSWorld                                             | Free for noncommercial use only.         |

## Open models

You can download these models and run them yourself.
Released is the date that the model's Hugging Face page was created.

| Model                                                                  | Made by        | Released   | Based on       | License         | Made for     | Author's numbers          |
| ---------------------------------------------------------------------- | -------------- | ---------- | -------------- | --------------- | ------------ | ------------------------- |
| [Qwen3.8](https://huggingface.co/Qwen/Qwen3.8-27B)                     | Alibaba Qwen   | 2026‑08‑05 | –              | Apache 2.0      | General use  | 84.3 on OSWorld‑Verified  |
| [Holo4‑27B](https://huggingface.co/Hcompany/Holo4-27B)                 | H Company      | 2026‑09‑24 | Qwen3.8‑27B    | CC BY‑NC        | Computer use | 85.2% on OSWorld          |
| [Kimi K3](https://huggingface.co/moonshotai/Kimi-K3)                   | Moonshot AI    | 2026‑06‑13 | –              | Its own license | General use  | 84.8 on OSWorld‑Verified  |
| [UI‑TARS‑1.5‑7B](https://huggingface.co/ByteDance-Seed/UI-TARS-1.5-7B) | ByteDance Seed | 2025‑04‑16 | –              | Apache 2.0      | GUI agents   | 27.5 on OSWorld           |
| [OpenCUA‑72B](https://huggingface.co/xlangai/OpenCUA-72B)              | XLANG Lab      | 2025‑10‑01 | Qwen2.5‑VL‑72B | MIT             | Computer use | 45.0% on OSWorld‑Verified |
| [Fara1.5‑27B](https://huggingface.co/microsoft/Fara1.5-27B)            | Microsoft      | 2026‑07‑17 | Qwen3.5‑27B    | MIT             | Web browsers | 89.3 on WebVoyager        |

## Commercial apps

| Product                                                                               | Made by    | Released   | Model         | Runs on      | Plan                  | Author's numbers                                          | Notes                                            |
| ------------------------------------------------------------------------------------- | ---------- | ---------- | ------------- | ------------ | --------------------- | --------------------------------------------------------- | ------------------------------------------------ |
| [Skydive](https://help.openai.com/en/articles/20001745)                               | OpenAI     | 2026‑12‑14 | GPT‑6.1 Terra | Mac, Windows | Pro, Business Premium | Replies 17 times faster than ChatGPT's older computer use | Not available in the EEA, the UK or Switzerland. |
| [Claude](https://code.claude.com/docs/en/computer-use)                                | Anthropic  | 2026‑03‑23 | –             | Mac, Windows | Pro, Max, Ultra       | –                                                         | Can work in the background.                      |
| [Gemini](https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/) | Google     | 2026‑11‑19 | –             | Mac          | AI Plus, Pro, Ultra   | –                                                         | In U.S. English for now.                         |
| [Manus Studio](https://manus.im/docs/features/desktop)                                | Manus      | 2026‑09‑28 | –             | Mac, Windows | Manus account         | –                                                         | Takes voice from your phone.                     |
| [Comet](https://www.perplexity.ai/comet)                                              | Perplexity | 2025‑07‑09 | –             | Browser      | Free                  | –                                                         | Works in the browser only.                       |

## Contributing

To add a project or fix a fact, read the [contributing guide](contributing.md).

---

[95 Percentile](https://95percentile.com), the team that makes Skywire, maintains this list.
