<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1033,50:3b1f6e,100:6d28d9&height=180&section=header&text=Vaibhav%20Channalli&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20Backend%20%26%20Applied%20ML&descAlignY=60&descSize=16" width="100%"/>

<div align="center">

<a href="https://github.com/VaibhavChannalli">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=A78BFA&center=true&vCenter=true&width=650&lines=Backend+%E2%80%A2+Java+%C2%B7+Spring+Boot+%C2%B7+PostgreSQL+%C2%B7+JWT;ML+%E2%80%A2+PyTorch+%C2%B7+XGBoost+%C2%B7+FastAPI+%C2%B7+SHAP;Full-stack+%E2%80%A2+React+%C2%B7+Node.js+%C2%B7+MongoDB+%C2%B7+Socket.IO;Open+to+SDE+%26+AI%2FML+roles" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=VaibhavChannalli&style=flat-square&color=8b5cf6&label=PROFILE+VIEWS" />
<img src="https://img.shields.io/badge/Looking%20for-SDE%20%26%20AI%2FML%20Roles-8b5cf6?style=flat-square" />

</div>

---

## ᴀʙᴏᴜᴛ ᴍᴇ

```yaml
name:       Vaibhav Channalli
focus:      Backend systems · Applied machine learning · Full-stack web
building:   Correct-under-concurrency APIs and ML services that explain their predictions
available:  SDE / Backend / AI-ML roles
```
<!-- Add lines for education and location here, e.g.
education:  <Degree>, <College> (<years>)
location:   <City>, India
-->

---

## ᴛᴇᴄʜ ᴀʀꜱᴇɴᴀʟ

<div align="center">

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=java,py,js&theme=dark" />

**Backend & Web**
<br/>
<img src="https://skillicons.dev/icons?i=spring,fastapi,nodejs,express,react,tailwind&theme=dark" />

**Data**
<br/>
<img src="https://skillicons.dev/icons?i=postgres,mongodb&theme=dark" />

**ML, Testing & DevOps**
<br/>
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,docker,maven,githubactions,git&theme=dark" />

</div>

---

## ᴘʀᴏᴊᴇᴄᴛ ᴍᴀᴛʀɪx

| Project | What it is | Tech stack |
|:--|:--|:--|
| [**SecureLedger**](https://github.com/VaibhavChannalli/Secureledger) | Core banking transaction API | Java · Spring Boot · PostgreSQL · JWT · Docker |
| [**FraudScope**](https://github.com/VaibhavChannalli/fraudscope) | Fraud-scoring ML microservice with SHAP explanations | Python · XGBoost · FastAPI · SHAP · Docker |
| [**Quirky Quest**](https://github.com/VaibhavChannalli/Quirky-quest) | Gaming platform with real-time leaderboards | React · Node.js · Express · MongoDB · Socket.IO |
| [**Brain Tumour MRI**](https://github.com/VaibhavChannalli/Brain-tumor-classification-) | VGG16 vs ViT vs hybrid CNN–Transformer | PyTorch · timm · Grad-CAM |

### [SECURELEDGER] ᴄᴏʀᴇ ʙᴀɴᴋɪɴɢ ᴀᴘɪ
```diff
$ docker compose up --build
+ Atomic transfers with pessimistic row locks and a fixed lock order (no deadlocks)
+ Idempotency keys so a retried transfer never moves money twice
+ Stateless JWT auth, role-based access, append-only audit trail
+ 7 tests in CI, including a 25-thread concurrent-transfer test
```

### [FRAUDSCOPE] ᴍʟ ꜰʀᴀᴜᴅ ꜱᴄᴏʀɪɴɢ ꜱᴇʀᴠɪᴄᴇ
```diff
$ python -m src.train && uvicorn app.main:app
+ Time-ordered train/val/test split, so no future data leaks into training
+ Class-imbalance re-weighting; decision threshold tuned on validation only
+ Baselines in every evaluation report (prior, logistic regression)
+ Top SHAP reasons returned with every score; 14 pytest tests in CI
```

### [QUIRKY QUEST] ꜰᴜʟʟ-ꜱᴛᴀᴄᴋ ɢᴀᴍɪɴɢ ᴘʟᴀᴛꜰᴏʀᴍ
```diff
$ npm run dev
+ JWT auth with refresh-token rotation and server-side revocation on logout
+ zod validation and rate limiting on every write endpoint
+ Per-game and overall leaderboards pushed live over Socket.IO
+ Jest + Supertest suite on an in-memory MongoDB, run in CI
```

---

## ʀᴇꜱᴇᴀʀᴄʜ

### [[BRAIN TUMOUR MRI]](https://github.com/VaibhavChannalli/Brain-tumor-classification-) ᴄɴɴ–ᴛʀᴀɴꜱꜰᴏʀᴍᴇʀ ꜰᴜꜱɪᴏɴ
```diff
$ jupyter notebook notebooks/03_hybrid_vgg16_vit.ipynb
+ 4-class MRI classification (glioma, meningioma, pituitary, no tumour)
+ VGG16 98.74% · ViT-B/16 99.16% · Hybrid VGG16+ViT 99.16% in 15 epochs vs 20
+ Grad-CAM and attention-rollout explainability
! Threats to validity (possible duplicate scans, single seed) documented in the README
```

---

## ɢɪᴛʜᴜʙ ᴀɴᴀʟʏᴛɪᴄꜱ

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=VaibhavChannalli&show_icons=true&theme=radical&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VaibhavChannalli&layout=compact&theme=radical&hide_border=true&langs_count=6" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=VaibhavChannalli&theme=radical&hide_border=true" />

</div>

---

## ᴄᴏɴᴛʀɪʙᴜᴛɪᴏɴ ꜱɴᴀᴋᴇ

<div align="center">
  <img src="https://raw.githubusercontent.com/VaibhavChannalli/VaibhavChannalli/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" />
</div>

---

## ʟᴇᴛ'ꜱ ᴄᴏɴɴᴇᴄᴛ

<div align="center">

<a href="https://github.com/VaibhavChannalli"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<!-- Add your links, e.g.
<a href="https://linkedin.com/in/<your-id>"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:<your-email>"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
-->

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6d28d9,50:3b1f6e,100:1a1033&height=120&section=footer" width="100%"/>
