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

## 🛠️ What I'm building

**[Computer Vision Presence](https://github.com/kadugaviao/computer_vision_class_presence)**
Face-recognition attendance: the classroom camera recognizes enrolled students and marks them present live
on the teacher's panel. A from-scratch rewrite of CAMAMF, the attendance system I worked on that runs in
production at my university. Every runtime choice is benchmarked (ONNX Runtime vs OpenVINO, CPU vs Intel iGPU,
FP32/FP16/INT8), and privacy follows LGPD: consent, encrypted embeddings, real deletion.
`Java 21` `Spring Boot` `React` `Python` `OpenVINO` `Redis Streams` `PostgreSQL` `Docker`

**[Art Identifier](https://github.com/kadugaviao/art_identifier_amf)**
A prototype for the AMF museum: point your phone at an artwork and it recognizes the piece in AR and tells
its story with narrated audio. Runs with a single `docker compose up`, including a public HTTPS tunnel and QR code.
`Spring Boot` `PostgreSQL` `A-Frame` `MindAR` `Piper TTS` `Docker`

**[Claude Prompt Skill](https://github.com/kadugaviao/claude-prompt-skill)**
A `/prompt` skill for Claude Code that turns a rushed request into a structured prompt (goal, context, scope,
constraints, done criteria, autonomy, response format) tailored to 9 task types, and runs nothing until you approve it.
Each version is gated by an eval suite: isolated `claude -p` runs and blind double grading against a baseline.
`Claude Code` `Prompt Engineering` `Python`

**[Spring Claude Kit](https://github.com/kadugaviao/claude-spring-agents)**
Claude Code customization for Spring Boot projects: a skill, four subagents (test writer, reviewer,
migrations, build runner) and Python hooks that lock down what each agent is allowed to edit and run.
`Claude Code` `Python` `Bash`

**[Owlbear Rodeo Handouts](https://github.com/kadugaviao/handouts_owlbear_extension)**
Extension for the Owlbear Rodeo virtual tabletop that syncs images and notes to players in real time.
`React` `TypeScript` `Vitest`

<details>
<summary>Earlier projects</summary>

- [Animal Rescue & Adoption System](https://github.com/kadugaviao/animal_rescue_adopt_system): management system for animal rescues and adoptions
- [Help Desk System](https://github.com/kadugaviao/help_desk_system): support tickets and service requests
- [Appointment Scheduler](https://github.com/kadugaviao/agendador-horarios-java): appointment scheduling in Java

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
- 💻 **Backend developer (internship)** @ TecnoAMF, the university's software studio
- 👨‍🏫 **Technology instructor** @ Jovem e Tecnologia project
- 🧑‍🏫 **Teaching assistant**, Computer Organization & Architecture

Outside of class I keep a Proxmox home lab running, tinker with ESP32 boards, and build tools for my tabletop RPG group.

## 📊 Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=kadugaviao&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kadugaviao&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>
