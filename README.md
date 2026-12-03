<div align="center">

# Hi, I'm Kadu 👋

**Backend developer** · Java & Spring Boot · Python & Django

Information Systems student at AMF · Rio Grande do Sul, Brazil 🇧🇷

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kadugaviao-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kadugaviao/)
[![Email](https://img.shields.io/badge/Email-kadubgaviao%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:kadubgaviao@gmail.com)

</div>

I like backend work that holds up outside the demo: APIs with clear boundaries, data handled with care,
and technical decisions backed by measurements instead of opinions. Lately that has meant computer vision
pipelines, augmented reality on the web, and tooling for AI coding agents.

## 📌 Right now

- Building a scheduling system for a padel club (freelance)
- Building the website for the AWS Student Builder Group I'm working to start at AMF: a pre-rendered React site
  in Portuguese and English on S3 + CloudFront, and a Spring Boot API on AWS Lambda with SnapStart
  (cold start down from ~2.7 s to ~0.9 s), API Gateway and DynamoDB
- Improving my Claude Code skills and agents with every new project
- Open to internship and junior roles in backend or software development, remote or on-site

## 🛠️ What I'm building

**[claude-prompt-skill](https://github.com/kadugaviao/claude-prompt-skill)**
A `/prompt` skill for Claude Code that turns a rushed request into a structured prompt (goal, context, scope,
constraints, done criteria, autonomy, response format) tailored to 9 task types, and runs nothing until you approve it.
Each version is gated by an eval suite: isolated `claude -p` runs and blind double grading against a baseline.
I use it in all my current projects.
`Claude Code` `Prompt Engineering` `Python`

**[claude-spring-agents](https://github.com/kadugaviao/claude-spring-agents)**
Claude Code customization for Spring Boot projects: a skill, four subagents (test writer, reviewer,
migrations, build runner) and Python hooks, with their own test suite, that lock down what each agent is allowed to edit and run.
`Claude Code` `Python` `Bash`

**[Art Identifier · OntoArte](https://github.com/kadugaviao/art_identifier_amf)**
A prototype for the AMF museum: point your phone at a painting by Antonio Meneghetti and the site recognizes it,
shows the title in AR and Toninho, the mascot, tells its story with narrated audio. It all runs from the browser,
no app to install. One `docker compose up` brings up everything, including a public HTTPS tunnel and a QR code.
Tested end to end with a fake camera, with CI on every pull request.
`Spring Boot` `React` `TypeScript` `MindAR` `A-Frame` `Piper TTS` `PostgreSQL` `Docker`

**[Computer Vision Presence](https://github.com/kadugaviao/computer_vision_class_presence)**
Face-recognition attendance: the classroom camera recognizes enrolled students and marks them present live
on the teacher's panel. A from-scratch rewrite of CAMAMF, the attendance system I worked on that ran in
production at my university. Every runtime choice is benchmarked (ONNX Runtime vs OpenVINO, CPU vs Intel iGPU,
FP32/FP16/INT8), and privacy follows LGPD: consent, encrypted embeddings, real deletion.
`Java 21` `Spring Boot` `React` `Python` `OpenVINO` `Redis Streams` `PostgreSQL` `Docker`

**[Owlbear Rodeo Handouts](https://github.com/kadugaviao/handouts_owlbear_extension)**
Extension for the Owlbear Rodeo virtual tabletop: the game master opens an illustration, keeps private notes on it,
and reveals it to the players in a floating window with one click. Players install nothing, and it is live for anyone to add.
`React` `TypeScript` `Owlbear SDK` `Vitest`

**[Shuffle](https://github.com/kadugaviao/shuffle)**
Register the songs you already know how to play and let Shuffle pick the next one. A three-person
Software Engineering project, built spec-driven with OpenSpec.
`Python` `Flask` `SQLite` `OpenSpec`

<details>
<summary>Earlier projects</summary>

- [Animal Rescue & Adoption System](https://github.com/kadugaviao/animal_rescue_adopt_system): full stack app for rescues and adoptions, with JWT login and an admin area (React, Express, Prisma, PostgreSQL)
- [Help Desk System](https://github.com/kadugaviao/help_desk_system): support tickets with comments, status history and role-based access (React, Express, PostgreSQL)
- [Sorting Algorithms Benchmark](https://github.com/kadugaviao/classificacao_e_pesquisa_trabalho_02): execution times of 17 sorting algorithms, basic and optimized versions (Python)
- [GIF Maker CLI](https://github.com/kadugaviao/gif_maker_cli): command-line tool that turns a set of images into an animated GIF (Python)
- [Appointment Scheduler](https://github.com/kadugaviao/agendador-horarios-java): appointment scheduling API (Java, Spring Boot)

</details>

## 🧰 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,python,django,fastapi,ts,react,php,laravel&perline=9" alt="Languages and frameworks" />
  <br />
  <img src="https://skillicons.dev/icons?i=postgres,mysql,redis,docker,linux,git,figma,postman,arduino&perline=9" alt="Databases and tools" />
</p>

Also: SQL Server, OpenVINO, n8n, Proxmox, REST APIs, Server-Sent Events.

## 🌱 Where I've been

- 🎓 **BSc in Information Systems** @ Antonio Meneghetti Faculdade (AMF), 2024 – 2028
- 🧑‍💻 **Freelance software developer**, since Sep 2026
- 💻 **Software developer (internship)** @ TecnoAMF, the university's software studio
- 👨‍🏫 **Technology instructor** @ Jovem e Tecnologia project
- 🧑‍🏫 **Teaching assistant**, Computer Organization & Architecture

Outside of class I keep a Proxmox home lab running, tinker with ESP32 boards, and build tools for my tabletop RPG group.
