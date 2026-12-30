<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=140&color=0:0f2027,100:2c5364&text=Nguyen%20Duc%20Vu&fontColor=00ff9c&fontSize=38&fontAlignY=42&desc=Backend%20%26%20DevOps%20%7C%20build%20-%3E%20ship%20-%3E%20monitor&descAlignY=72&descSize=16" alt="Nguyen Duc Vu - Backend & DevOps"/>
</p>

```bash
$ whoami
duczu — Sinh viên CNTT @ University of Transport and Communications (Hà Nội)

$ curl -s localhost:8080/health
{ "status": "UP", "coffee": "required", "learning": true }
```

---

## 🧾 `docker-compose.yml`

```yaml
services:
  duczu:
    image: ngduczu/backend-devops:2026
    environment:
      FULL_NAME: "Nguyen Duc Vu"
      BORN: 2006
      SCHOOL: "University of Transport and Communications"
      LOCATION: "Ha Noi | Quang Binh"
    command: ["code", "test", "deploy", "repeat"]
    depends_on:
      - curiosity
      - movies
      - comics
    restart: always

  curiosity:
    image: curiosity:latest
  movies:
    image: movies:latest
  comics:
    image: comics:latest
```

---

## 🔁 Pipeline của mình

```mermaid
flowchart LR
    A[💡 Idea] --> B[💻 Code] --> C[🧪 Test] --> D[📦 Build] --> E[🚀 Deploy] --> F[📈 Monitor]
    F -->|bug?| B
```

---

## ⚒️ Tech Stack

**Backend**

<img src="https://skillicons.dev/icons?i=go,js,c,cpp,postgres,postman" alt="Go, JavaScript, C, C++, PostgreSQL, Postman"/>

**Tools & Workflow**

<img src="https://skillicons.dev/icons?i=git,github,vscode,discord" alt="Git, GitHub, VS Code, Discord"/>

**Frontend (đủ dùng)**

<img src="https://skillicons.dev/icons?i=html,css" alt="HTML, CSS"/>

**DevOps — đang học**

<img src="https://skillicons.dev/icons?i=linux,bash,docker,nginx,redis,githubactions" alt="Linux, Bash, Docker, Nginx, Redis, GitHub Actions"/>

---

## 🗺️ Roadmap

```diff
+ REST API với Go + PostgreSQL
! Đóng gói service bằng Docker
! CI/CD với GitHub Actions
! Reverse proxy với Nginx, caching với Redis
- Deploy vào chiều thứ Sáu
```

---

## 📊 GitHub Wrapped 2026

<p align="center">
  <a href="https://git-wrapped.com/2026/Ngduczu">
    <img src="https://git-wrapped.com/api/github/wrapped-card?username=Ngduczu&theme=1" alt="@Ngduczu's GitHub Wrapped 2026"/>
  </a>
</p>

---

## 🌐 `GET /contact`

<p align="center">
  <a href="mailto:ndv120806@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?logo=gmail&logoColor=white&style=for-the-badge" alt="Gmail"/>
  </a>
  <a href="https://www.facebook.com/ndv128">
    <img src="https://img.shields.io/badge/Facebook-1877F2?logo=facebook&logoColor=white&style=for-the-badge" alt="Facebook"/>
  </a>
</p>

---

<p align="center"><code>// TODO: fix bugs</code><br/><code>// FIXME: my heart belongs to you</code></p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:0f2027,100:2c5364&section=footer&desc=Welcome%20to%20DucZu%27s%20GitHub&descAlignY=70&descSize=16&fontColor=00ff9c" alt="Welcome to DucZu's GitHub"/>
</p>
