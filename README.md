<h1 align="center">Vaibhav Channalli</h1>
<p align="center"><b>Software Engineer · Backend &amp; Applied Machine Learning</b></p>
<p align="center">I build backend systems that stay correct under concurrency, and ML services that explain their predictions.</p>

---

### About me

- **Backend focus:** transactional APIs, locking and idempotency, stateless auth, and testing the hard paths such as concurrent writes.
- **ML focus:** taking models from notebook to service: leakage-safe evaluation, explainability (SHAP, Grad-CAM) and API serving.
- **Looking for:** SDE, backend and AI/ML engineering roles.
<!-- Add your degree, college and graduation year here, e.g.  - 🎓 B.E. Computer Science, <College>, 2027 -->

### Featured projects

#### Software engineering

| Project | What it is | Engineering highlights | Stack |
|---|---|---|---|
| [**SecureLedger**](https://github.com/VaibhavChannalli/Secureledger) | Core banking transaction API | Pessimistic row locks with fixed lock ordering · idempotency keys · append-only audit log written in the same transaction · 25-thread concurrent-transfer test | Java 17 · Spring Boot 3 · Spring Security (JWT) · PostgreSQL · JUnit 5 · Docker |
| [**Quirky Quest**](https://github.com/VaibhavChannalli/Quirky-quest) | Full-stack gaming platform with live leaderboards | Rotating refresh tokens in httpOnly cookies · zod validation · rate limiting · Socket.IO leaderboard push · Jest + Supertest on in-memory MongoDB | React · Node.js · Express · MongoDB · Socket.IO |

#### AI / ML engineering

| Project | What it is | Engineering highlights | Stack |
|---|---|---|---|
| [**FraudScope**](https://github.com/VaibhavChannalli/fraudscope) | Fraud-scoring ML microservice | Time-ordered split (no future leakage) · class-imbalance re-weighting · threshold tuned on validation only · baselines in every report · SHAP reasons on every response · 14 pytest tests | Python · XGBoost · SHAP · FastAPI · Docker |
| [**Brain Tumour MRI**](https://github.com/VaibhavChannalli/Brain-tumor-classification-) | VGG16 vs ViT-B/16 vs hybrid CNN–Transformer | Dual-branch feature fusion · stratified 80/10/10 split · Grad-CAM and attention rollout · 99.16% test accuracy on 716 held-out images (limitations documented) | PyTorch · timm · torchvision · Grad-CAM |

### Tech stack

| Area | Tools I've shipped with |
|---|---|
| **Languages** | Java · Python · JavaScript |
| **Backend** | Spring Boot · Spring Security · Spring Data JPA · FastAPI · Node.js · Express · Socket.IO |
| **Frontend** | React · Vite · Tailwind CSS |
| **Data** | PostgreSQL · MongoDB · H2 |
| **ML / DL** | PyTorch · timm · scikit-learn · XGBoost · SHAP · pandas · NumPy |
| **Testing &amp; DevOps** | JUnit 5 · pytest · Jest · Supertest · Docker · GitHub Actions · Maven |

### Engineering fundamentals in practice

- **DBMS:** isolation levels, `SELECT … FOR UPDATE`, unique-constraint idempotency, `NUMERIC` for money (SecureLedger)
- **Concurrency:** deadlock avoidance through lock ordering, verified with a multi-threaded integration test
- **Security:** stateless JWT, refresh-token rotation, bcrypt, role-based access, rate limiting
- **ML methodology:** leakage-aware splits, imbalanced-class metrics (PR-AUC), honest baselines and stated limitations

### Let's connect

<!-- Add LinkedIn / email / portfolio links here once you confirm them -->
[GitHub](https://github.com/VaibhavChannalli)
