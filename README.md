<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,100:00ff9c&height=170&section=header&text=LAXMAN%20GAIDHANKAR&fontSize=40&fontColor=00ff9c&animation=fadeIn&fontAlignY=38&desc=the%20server%20should%20never%20see%20your%20data&descSize=15&descAlignY=60&descColor=c9d1d9" width="100%"/>

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=18&pause=1200&color=00FF9C&center=true&vCenter=true&width=700&lines=Backend+%2F+Full-Stack+Developer;Security+%26+Distributed+Systems;Building+Zero-Knowledge+%26+E2EE+Products;B.Tech+ENTC+%40+PICT+Pune+%7C+Hackathon+Track+Winner)](https://git.io/typing-svg)

<a href="https://laxmangaidhankar.me"><img src="https://img.shields.io/badge/PORTFOLIO-00ff9c?style=for-the-badge&logo=vercel&logoColor=black"/></a>
<a href="https://linkedin.com/in/laxmangaidhankar"><img src="https://img.shields.io/badge/LINKEDIN-0d1117?style=for-the-badge&logo=linkedin&logoColor=00ff9c&labelColor=0d1117"/></a>
<a href="mailto:laxmangaidhankar44@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0d1117?style=for-the-badge&logo=gmail&logoColor=00ff9c&labelColor=0d1117"/></a>

</div>

---

### `~/whoami`

```bash
$ cat laxman.json
{
  "role"       : "Backend / Full-Stack Developer",
  "focus"      : ["End-to-End Encryption", "Real-Time Systems", "Distributed Systems"],
  "education"  : "B.Tech ENTC @ PICT Pune (2028)",
  "previously" : "Diploma in Computer Engineering | 93.83% | Institute Rank 1",
  "community"  : "Google Student Ambassador (PING Network)",
  "currently"  : "building WhisperShare, an E2EE file-sharing platform",
  "open_to"    : ["Backend internships", "Full-stack roles", "Security-focused engineering"]
}
```

---

### `~/projects`

```text
┌─ ENCRYPTED IN BROWSER ── DECRYPTED ONLY BY YOU ──────────────────────┐
```

<table>
<tr>
<td width="50%" valign="top">

#### 📁 WhisperShare `[in development]`
**E2EE room-based file sharing**

Account-less, multi-file sharing through Room IDs and Access Keys. Files are encrypted with **AES-256-GCM** in the browser before upload, so plaintext and keys never reach the backend.

`React` `Node.js` `Express` `PostgreSQL` `Redis` `AWS S3` `Web Crypto API`

[Repository](https://github.com/laxmangaidhankar/WhisperShare)

</td>
<td width="50%" valign="top">

#### 🔐 SafeHouse
**Zero-knowledge secret sharing**

Ephemeral rooms for sharing `.env` secrets and private chat. **ECDH (P-256)** key agreement, client-side AES-256-GCM with unique 96-bit IVs, and a 24-hour Redis TTL so secrets destroy themselves.

`React` `Node.js` `Express` `MongoDB` `Redis` `Socket.IO` `JWT`

[Repository](https://github.com/laxmangaidhankar/ciphervault) · [Live Demo](https://safehouse-sigma.vercel.app/)

</td>
</tr>
</table>

```text
└──────────────────────────────────────────────────────────────────────┘
```

---

### `~/security-model`

```mermaid
flowchart LR
    subgraph CLIENT["🖥️ Browser (trusted)"]
        direction TB
        A[User creates or joins room] --> B[Enter Room ID + Access Key]
        B --> C[Generate ECDH P-256 key pair]
        C --> D[Derive shared secret]
        D --> E[Encrypt with AES-256-GCM<br/>unique 96-bit IV]
    end

    subgraph SERVER["⚙️ Backend (zero knowledge)"]
        direction TB
        F[Verify access key<br/>bcrypt, cost 12] --> G[Issue JWT session cookie]
        G --> H[Rate limiting by IP]
        H --> I[Socket.IO real-time relay]
    end

    subgraph STORAGE["🗄️ Storage (ciphertext only)"]
        direction TB
        J[(Redis<br/>encrypted payloads<br/>24h TTL auto-expiry)]
        K[(MongoDB / PostgreSQL<br/>room metadata)]
        L[(AWS S3<br/>encrypted files)]
    end

    B -->|credentials| F
    E -->|ciphertext only| I
    I --> J
    I --> K
    I -.->|WhisperShare| L
    J -.->|expires automatically| M[🗑️ Secrets destroyed]

    classDef client fill:#0d1117,stroke:#00ff9c,color:#00ff9c;
    classDef server fill:#0d1117,stroke:#58a6ff,color:#c9d1d9;
    classDef store fill:#0d1117,stroke:#f0883e,color:#c9d1d9;
    class A,B,C,D,E client;
    class F,G,H,I server;
    class J,K,L,M store;
```

The pattern behind my projects: **encrypt on the client, store only ciphertext, expire by default.** The server never holds a key that can read user data.

---

### `~/tech-stack`

| Layer | Tools |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=00ff9c) ![Java](https://img.shields.io/badge/Java-0d1117?style=flat-square&logo=openjdk&logoColor=00ff9c) ![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=00ff9c) ![C++](https://img.shields.io/badge/C++-0d1117?style=flat-square&logo=cplusplus&logoColor=00ff9c) ![SQL](https://img.shields.io/badge/SQL-0d1117?style=flat-square&logo=databricks&logoColor=00ff9c) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-0d1117?style=flat-square&logo=nodedotjs&logoColor=00ff9c) ![Express](https://img.shields.io/badge/Express-0d1117?style=flat-square&logo=express&logoColor=00ff9c) ![Socket.IO](https://img.shields.io/badge/Socket.IO-0d1117?style=flat-square&logo=socketdotio&logoColor=00ff9c) ![JWT](https://img.shields.io/badge/JWT-0d1117?style=flat-square&logo=jsonwebtokens&logoColor=00ff9c) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=00ff9c) ![MongoDB](https://img.shields.io/badge/MongoDB-0d1117?style=flat-square&logo=mongodb&logoColor=00ff9c) ![Redis](https://img.shields.io/badge/Redis-0d1117?style=flat-square&logo=redis&logoColor=00ff9c) ![MySQL](https://img.shields.io/badge/MySQL-0d1117?style=flat-square&logo=mysql&logoColor=00ff9c) |
| **Frontend** | ![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=00ff9c) ![Tailwind](https://img.shields.io/badge/Tailwind-0d1117?style=flat-square&logo=tailwindcss&logoColor=00ff9c) ![HTML5](https://img.shields.io/badge/HTML5-0d1117?style=flat-square&logo=html5&logoColor=00ff9c) ![CSS3](https://img.shields.io/badge/CSS3-0d1117?style=flat-square&logo=css3&logoColor=00ff9c) |
| **Security** | `ECDH` `AES-GCM` `Web Crypto API` `bcrypt` `JWT sessions` `Rate limiting` |
| **Cloud & Tools** | ![AWS](https://img.shields.io/badge/AWS_S3-0d1117?style=flat-square&logo=amazonwebservices&logoColor=00ff9c) ![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=00ff9c) ![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=00ff9c) ![Postman](https://img.shields.io/badge/Postman-0d1117?style=flat-square&logo=postman&logoColor=00ff9c) |
| **Core CS** | `DSA` `OOP` `Operating Systems` `Computer Networks` `DBMS` `Distributed Systems` `Real-Time Systems` |

---

### `~/achievements`

```diff
+ Track Winner        | Build for Billions National Hackathon (NITK), TrashMate
+ Top 12 of 163+      | Startup Smackdown Hackathon
+ Top 100 of 900+     | AWS IIT Bombay ImpactX Challenge
+ Institute Rank 1    | Diploma in Computer Engineering (93.83%) + Academic Excellence Award
+ 500+ DSA problems   | LeetCode 150+, GeeksforGeeks, CodeChef (peak rating 1400)
+ GFG Rank #310       | Institute level
```

<div align="center">

[![LeetCode](https://img.shields.io/badge/LeetCode-150%2B_solved-0d1117?style=for-the-badge&logo=leetcode&logoColor=FFA116)](https://leetcode.com/u/LaxmanGaidhankar/)
[![GeeksforGeeks](https://img.shields.io/badge/GeeksforGeeks-Rank_%23310_Institute-0d1117?style=for-the-badge&logo=geeksforgeeks&logoColor=2F8D46)](https://www.geeksforgeeks.org/profile/laxmangaidhankar?tab=activity)
[![CodeChef](https://img.shields.io/badge/CodeChef-Peak_1400-0d1117?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/users/dev_laxman?rating=dsa-monday)

</div>

---


### `~/github-stats`

<div align="center">

  <img src="https://github-stats-extended.vercel.app/api?username=laxmangaidhankar&show_icons=true&theme=github_dark&bg_color=0d1117&title_color=00ff9c&icon_color=00ff9c&text_color=c9d1d9&hide_border=true" height="165" />

  <img src="https://streak-stats.demolab.com?user=laxmangaidhankar&background=0d1117&ring=00ff9c&fire=00ff9c&currStreakLabel=00ff9c&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e&hide_border=true" height="165" />

</div>

---

<div align="center">

```text
$ echo "let's build something the server can't read"
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9c,100:0d1117&height=100&section=footer" width="100%"/>

</div>
