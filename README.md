```text
 _    _
| | _| |__   __ _ _ __
| |/ / '_ \ / _` | '_ \
|   <| | | | (_| | | | |
|_|\_\_| |_|\__,_|_| |_|

$ kubectl describe khan
Name:        khan
Namespace:   devsecops
Labels:      cloud=aws,azure  iac=terraform
Status:      Running
Conditions:
  Ready             True
  StillLearning     True
  KnowsEverything   False
Events:
  Normal    Scheduled   swapped gears for clusters
  Normal    Pulled      AI models, onto a laptop
  Warning   BackOff     fell over, got back up
```

Hey, thanks for stopping by 👋

I studied mechanical engineering and then found my way into DevSecOps. By day I like boring, reliable infrastructure: Kubernetes, AWS, Terraform, and pipelines that catch problems before people do. For fun, I build apps that run AI on my own Mac, with no cloud and no monthly bill.

<br>

```text
  __  _        _      _                _
 / _|(_)  ___ | |  __| | _ __    ___  | |_   ___  ___
| |_ | | / _ \| | / _` || '_ \  / _ \ | __| / _ \/ __|
|  _|| ||  __/| || (_| || | | || (_) || |_ |  __/\__ \
|_|  |_| \___||_| \__,_||_| |_| \___/  \__| \___||___/

  "where is that one sunset video?"  ->  found it
```

### 🎞️ [Fieldnotes](https://github.com/khanflictz/fieldnotes-ai): find the video you know you took

You know the feeling. There are thousands of videos on your phone, you remember the *exact* moment, and you still scroll for twenty minutes.

Fieldnotes watches your photos and videos for you, on your own Mac, and lets you search them the way you'd describe them to a friend.

<img src="images/search.png" alt="Searching for sunset over the hills in Fieldnotes" width="100%">

**What you can do with it**

- 🔎 **Search in plain words:** "sunset over the hills", "city at night", "waves".
- 💬 **Find what somebody said**, and jump to that second of the clip.
- 🎵 **Give it a song and get a rough cut.** It listens for the beat and the big moments, picks clips, and lines up the cuts.
- 🎬 **Finish it in DaVinci Resolve.** It hands over a real timeline you can keep editing.
- 🤖 **Let an AI assistant help you pick clips**, through a small local server.

**Why I like it:** the AI runs on your Mac, so your family videos don't have to be uploaded for a computer to understand them. And when it isn't sure what was said, it tells you instead of making something up with a straight face.

<img src="images/music-video.png" alt="A song split into sections, with video clips matched to it" width="100%">

<sub>These screenshots use computer-drawn demo clips.</sub>

<br>

```text
                  _  _
 ___   ___  _ __ (_)| |__    ___
/ __| / __|| '__|| || '_ \  / _ \
\__ \| (__ | |   | || |_) ||  __/
|___/ \___||_|   |_||_.__/  \___|

  [ voice note ] ->  ||.|:||.:||  -> [ words ]
```

### 🎙️ [Local Audio Transcriber](https://github.com/khanflictz/local-audio-transcriber): for the seven-minute voice note

Somebody sends you a long voice note. You're in a meeting, or it's half in another language, or you just need that one address they said at the end.

Drop the file in and you get the words, plus an English translation right next to them.

<img src="images/transcriber.png" alt="A French recording with its English translation beside it" width="100%">

**What makes it different from a typical online transcriber**

| The usual problem | What this does |
|---|---|
| You upload a private conversation | It stays on your Mac |
| You pay by the minute or hit a limit | Free, with no minute limit |
| Wrong words look just as sure as right ones | It marks the lines you should double-check |
| You get a translation and lose the original | Both, side by side |
| You can never find that one recording again | Search every transcript you've made |

It opens most audio and video files, and saves to PDF, Word, text or subtitles.

<sub>The recording in the picture is a computer voice.</sub>

<br>

```text
           _  _    _           _
  ___ __ _| || |  | |__    ___| | _ __    ___  _ __
 / __/ _` | || |  | '_ \  / _ \ || '_ \  / _ \| '__|
| (_| (_| | || |  | | | ||  __/ || |_) ||  __/| |
 \___\__,_|_||_|  |_| |_| \___|_|| .__/  \___||_|
                                 |_|

  "um... let me check"  ->  a line you can use
```

### 📞 [Call Helper](https://github.com/khanflictz/realtime-conversation-ai): for when it's suddenly your turn to talk

You're on a support call. You're listening, typing, and looking something up, and then it goes quiet, because everyone is waiting for you.

Call Helper writes down both sides while people talk, and shows one short line you could say next.

<img src="images/call.png" alt="A demo call with captions on the left and a suggested line on the right" width="100%">

**What it does**

- 👂 **Live captions**, while people are still talking.
- 🗣️ **Knows who's talking:** you, them, or an honest "not sure".
- ⚡ **Quick ideas.** In my demo call, the first word showed up about 0.6 seconds after the other person stopped (the middle result).
- 📝 **A summary and to-dos** when the call ends.
- 🧹 **Forgets the call.** No sound and no words are saved.

**The fun part to build:** it starts writing at the first tiny pause, and throws the draft away if the person keeps going. It still mishears spoken numbers, so please don't let it order your pizza.

<sub>Both voices in the demo are computer voices. On a real call, ask everyone first.</sub>

<br>

```text
 _                    _           _            _
| |  ___    ___  __ _| |     ___ | |__    __ _| |_
| | / _ \  / __|/ _` | |    / __|| '_ \  / _` | __|
| || (_) || (__| (_| | |   | (__ | | | || (_| | |_
|_| \___/  \___|\__,_|_|    \___||_| |_| \__,_|\__|

  you -> your Mac -> you        (nobody else in the loop)
```

### 💬 [Local Chat](https://github.com/khanflictz/local-chat-ai): for questions you'd rather not send to a stranger's server

A contract. A letter from the doctor. A half-finished idea you're a little shy about. You want help with it, but you don't want to upload it.

Local Chat is a small Mac app that talks to an AI on your own computer.

<img src="images/local-chat.png" alt="A chat about load balancers, answered by a model on the Mac" width="100%">

**What it does**

- 💻 **Runs on your Mac.** No account and no monthly bill.
- 📎 **Reads your files:** pictures, PDFs, Word, Excel and text.
- 🖥️ **Can borrow your PC.** If you own one with a strong graphics card, it can use a bigger model there, over a private Tailscale network.
- 🔎 **Keeps your chats searchable**, in one folder on your Mac.

**The part I like:** the model starts for your question and stops right after. You wait about two seconds more, and your laptop gets its memory back.

<sub>The chats in the picture are made up. The answers are real.</sub>

<br>

🌱 **Coming next:** a small iOS workout app.

🤖 **Brought an AI helper?** Every project has an `AGENTS.md`, a one-page guide that tells it how to set up, run and test the code.

None of these are perfect, so each project has an honest list of what it can't do yet.

<br>

```text
 _                  _  _
| |_   ___    ___  | || |__    ___  __  __
| __| / _ \  / _ \ | || '_ \  / _ \ \ \/ /
| |_ | (_) || (_) || || |_) || (_) | >  <
 \__| \___/  \___/ |_||_.__/  \___/ /_/\_\

  code -> build -> scan -> test -> ship -> sleep
```

### 🧰 What I use

| | |
|---|---|
| ☁️ **Cloud** | AWS (EKS, ECS, Fargate, EC2, VPC, IAM, KMS) · Azure |
| ☸️ **Containers** | Kubernetes · Docker · Helm |
| 🏗️ **Infrastructure as code** | Terraform · CloudFormation · AWS CDK · Ansible |
| 🚀 **CI/CD and GitOps** | GitHub Actions · Jenkins · Argo CD · Harness · TeamCity · Nexus |
| 🔐 **Security** | Trivy · SonarQube · GuardDuty · AWS Config · HashiCorp Vault · Gitleaks · CodeQL |
| 📈 **Monitoring** | Prometheus · Grafana · OpenTelemetry · CloudWatch · ELK · Splunk |
| 🐍 **Code** | Python · Bash · Swift |
| 🧠 **Local AI** | llama.cpp · whisper.cpp · Ollama · Core ML · MCP · SQLite search |

### 🎓 Papers on the wall

- Certified Kubernetes Administrator (**CKA**)
- Certified Kubernetes Application Developer (**CKAD**)
- AWS Certified Solutions Architect – Associate
- HashiCorp Certified: Terraform Associate (003)
- Bachelor of Engineering in Mechanical Engineering

### 💬 Say hi

Found a bug, or know a better way to do something? Please open an issue. I'd really like to hear it.

```text
$ kubectl logs khan --tail=1
thanks for reading this far :)
```
