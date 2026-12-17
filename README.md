<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1220,55:123f57,100:1f7a99&height=220&section=header&text=Laxman%20Gaidhankar&fontSize=58&fontColor=ffffff&font=Montserrat&animation=fadeIn&fontAlignY=38&desc=Backend%20%2F%20Full-Stack%20Developer%20%7C%20ENTC%20%40%20PICT%20%2728%20%7C%20Security-First%20Builder&descSize=16&descColor=e6edf3&descAlignY=66" width="100%"/>

**Build for Billions Track Winner — NITK** · Institute Rank 1 Diploma (93.83%)  

[![GitHub](https://img.shields.io/badge/GITHUB-red?style=for-the-badge&label=ALL%20PROJECTS&labelColor=1f2428&logo=github&logoColor=white)](https://github.com/laxmangaidhankar?tab=repositories)
[![Portfolio](https://img.shields.io/badge/VISIT-blue?style=for-the-badge&label=PORTFOLIO&labelColor=1f2428&logo=vercel&logoColor=white)](https://laxmangaidhankar.me)
[![LinkedIn](https://img.shields.io/badge/CONNECT-blue?style=for-the-badge&label=LINKEDIN&labelColor=1f2428&logo=linkedin&logoColor=white)](https://linkedin.com/in/laxmangaidhankar)
[![Email](https://img.shields.io/badge/MAIL_ME-red?style=for-the-badge&label=EMAIL&labelColor=1f2428&logo=gmail&logoColor=white)](mailto:laxmangaidhankar44@gmail.com)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a1220,100:1f7a99&height=45&section=header&text=About&fontSize=22&fontColor=ffffff&font=Montserrat" width="100%"/>

I'm an Electronics and Telecommunication undergraduate at PICT, Pune (B.Tech 2028) and a Backend / Full-Stack Developer passionate about building secure, scalable and real-time applications. I completed my Diploma in Computer Engineering with 93.83%, securing Institute First Rank and the Academic Excellence Award.

I enjoy engineering systems where security is built into the architecture, not added as an afterthought. My work focuses on backend development, database design, real-time communication and application security, with hands-on experience using JavaScript, Node.js, Express.js, React, PostgreSQL, MongoDB and Redis.

I've built applications involving AES-256-GCM encryption, ECDH P-256 key exchange, HKDF key derivation, HMAC-based authorization, atomic database operations and ephemeral data storage. Through building, deploying and debugging real-world projects, I've developed a strong interest in backend architecture, distributed systems and security engineering.

---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a1220,100:1f7a99&height=45&section=header&text=Achievements&fontSize=22&fontColor=ffffff&font=Montserrat" width="100%"/>

<div align="center">

<table> <tr> <td align="center" width="50%"> <h2>🏆</h2> <strong>TRACK WINNER</strong><br/> Build for Billions National Hackathon<br/> NITK · TrashMate </td> <td align="center" width="50%"> <h2>🥇</h2> <strong>INSTITUTE RANK 1</strong><br/> Diploma in Computer Engineering<br/> 93.83% · Academic Excellence Award </td> </tr> <tr> <td align="center" width="50%"> <h2>🏅</h2> <strong>TOP 12 / 163+</strong><br/> Startup Smackdown Hackathon </td> <td align="center" width="50%"> <h2>☁️</h2> <strong>TOP 100 / 900+</strong><br/> AWS IIT Bombay ImpactX Challenge </td> </tr> <tr> <td align="center" width="50%"> <h2>🧠</h2> <strong>500+ DSA PROBLEMS</strong><br/> LeetCode · GeeksforGeeks · CodeChef </td> <td align="center" width="50%"> <h2>📈</h2> <strong>GFG INSTITUTE RANK #310</strong><br/> GeeksforGeeks Coding Profile </td> </tr> </table>

</div>


---

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a1220,100:1f7a99&height=45&section=header&text=Flagship%20Projects&fontSize=22&fontColor=ffffff&font=Montserrat" width="100%"/>

<img src="https://capsule-render.vercel.app/api?type=rounded&color=0:0a1220,50:123f57,100:1f7a99&height=120&section=header&text=01%20%2F%20WhisperShare&fontSize=46&fontColor=ffffff&font=Montserrat&animation=fadeIn" width="100%"/>
<p align="center"><b>Client-Side Encrypted One-Time File Sharing</b> — share files without exposing plaintext to the server</p>

<!-- Add screenshot at docs/whispershare.png, or remove this block -->

<p align="center">
<img width="1900" height="1060" alt="image" src="https://github.com/user-attachments/assets/3f0b3083-3bc7-459c-8bc5-5033e571882d" />

</p>

<p align="center">
<a href="[ADD_WHISPERSHARE_LIVE_URL](https://whisper-share.vercel.app/)"><img src="https://img.shields.io/badge/LIVE_DEMO-1f7a99?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://github.com/laxmangaidhankar/whisper-share"><img src="https://img.shields.io/badge/SOURCE_CODE-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

WhisperShare is a full-stack, account-less file-sharing platform built around client-side encryption. Files are encrypted in the browser using AES-256-GCM, with encryption keys derived through HKDF-SHA-256, before upload. The backend stores only ciphertext and never receives the plaintext file or encryption key.

Implemented claim-token authorization and atomic one-time file retrieval using PostgreSQL DELETE ... RETURNING, preventing duplicate claims under concurrent requests.

Secured access credentials using HMAC-SHA-256 hashing, with 4-hour share expiry and a 25 MiB upload limit.

Added strict Base64/hex validation, filename and MIME-type sanitization, parameterized SQL queries, Helmet and CORS security controls.

Organized the backend using routes, controllers, services and repositories, with database migrations through node-pg-migrate.

Deployed the frontend on Vercel, backend API on Render and PostgreSQL database on Supabase.


<img src="https://capsule-render.vercel.app/api?type=rounded&color=0:0a1220,50:123f57,100:1f7a99&height=120&section=header&text=02%20%2F%20SafeHouse&fontSize=46&fontColor=ffffff&font=Montserrat&animation=fadeIn" width="100%"/>

<p align="center"><b>Zero-Knowledge Secret Sharing Platform</b> — ephemeral rooms for securely sharing secrets and private messages</p>

<!-- Add screenshot at docs/safehouse.png, or remove this block -->

<p align="center">
<img width="1913" height="961" alt="image" src="https://github.com/user-attachments/assets/766a5bea-6189-45f9-84e9-f34e110990ad" />
</p>

<p align="center">
<a href="https://safehouse-sigma.vercel.app/"><img src="https://img.shields.io/badge/LIVE_DEMO-1f7a99?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://github.com/laxmangaidhankar/ciphervault"><img src="https://img.shields.io/badge/SOURCE_CODE-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

SafeHouse is a zero-knowledge secret-sharing platform that enables users to share .env secrets and private messages through temporary rooms. Real-time communication is powered by Socket.IO, while encryption happens entirely on the client side, keeping plaintext inaccessible to the backend.

Engineered end-to-end encryption using ECDH (P-256) key agreement and AES-256-GCM, with unique 96-bit IVs for each message through the Web Crypto API.

Designed a split data layer using Redis for encrypted payloads with automatic 24-hour TTL expiry and MongoDB for room metadata.

Developed 5+ REST APIs for room creation, joining and access control.

Secured room access using bcrypt-hashed access keys (cost factor 12), JWT session cookies and IP-based rate limiting.

---



<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a1220,100:1f7a99&height=45&section=header&text=Tech%20Stack&fontSize=22&fontColor=ffffff&font=Montserrat" width="100%"/>

💻 Languages

<div align="center">
<img src="https://skillicons.dev/icons?i=java,js,python,cpp,html,css&theme=dark" />
</div>

⚙️ Backend & Real-Time Engineering

<div align="center">
<img src="https://skillicons.dev/icons?i=nodejs,express,socketio&theme=dark" />
</div>

<div align="center">




</div>

🎨 Frontend Development

<div align="center">
<img src="https://skillicons.dev/icons?i=react,vite,tailwind,html,css&theme=dark" />
</div>

🗄️ Databases & Caching

<div align="center">
<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,mysql&theme=dark" />
</div>


☁️ Cloud, DevOps & Developer Tools

<div align="center">
<img src="https://skillicons.dev/icons?i=aws,docker,git,github,postman,vscode&theme=dark" />
</div>


---







<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0a1220,100:1f7a99&height=45&section=header&text=GitHub%20Stats&fontSize=22&fontColor=ffffff&font=Montserrat" width="100%"/>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=laxmangaidhankar&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=1f7a99&text_color=c9d1d9" height="165"/>
<img src="https://streak-stats.demolab.com?user=laxmangaidhankar&hide_border=true&background=0d1117&ring=1f7a99&fire=58a6ff&currStreakLabel=58a6ff&currStreakNum=c9d1d9&sideNums=c9d1d9&sideLabels=c9d1d9&dates=8b949e" height="165"/>

</div>

---

<div align="center">


<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f7a99,100:0a1220&height=110&section=footer" width="100%"/>

</div>
