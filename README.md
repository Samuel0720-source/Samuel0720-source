# Samuel Koo

Biomedical Engineering (Co-op) at the University of Waterloo. I build search, real-time, camera and sensor software, then test it with simulations and experiments.

**[Website](https://samuel-koo.vercel.app)** · **[Résumé (PDF)](https://samuel-koo.vercel.app/Samuel_Koo_Resume.pdf)** · **[LinkedIn](https://www.linkedin.com/in/samuel-koo-9a80b2435/)** · s2koo@uwaterloo.ca

## Projects

**ClearCart: Hybrid Product Search Engine** · [live](https://clearcart-beta.vercel.app)
Product search over 3,729 Amazon keyboard and mouse listings that checks price and connection before ranking. An inverted index scores BM25 60x faster with all 111,870 scores unchanged. Wrong-price results fell from 45 to 0 in 190, and 120,000 simulated A/A and A/B tests show what early checking does to false positives.
`Python` `FastAPI` `BM25` `MiniLM` `FAISS` `JavaScript`

**[ResiliGuard: Self-Healing Server Platform](https://github.com/AndrewOh077/Software-project)** · [live](https://andrewoh077.github.io/Software-project/) · team of 3
My part: monitoring, load tests, early warnings and the experiment. Z-score alerts flag a server failing 30% of requests in 21 seconds while its health check still passes, and cut errors by 47% in a 10-run A/B test (p = 0.008).
`Python` `FastAPI` `Docker` `Prometheus` `Grafana` `Locust`

**[Camera-Based Hand Symptom Checker](https://github.com/Samuel0720-source/finger-color)** · [live](https://finger-color.vercel.app)
A mobile web app that checks for signs of Raynaud's, trigger finger and carpal tunnel with a phone camera. It detects 96.2% of trigger finger cases in 10,000 simulated users, up from 85.6%, and has a +0.5° angle bias against a goniometer in a 3-person pilot.
`JavaScript` `MediaPipe` `Python` `XGBoost` `Gemini API`

**[NEPHRON: Digital Twin for a Farm Drainage Filter](https://github.com/Samuel0720-source/Nephron)** · [video](https://samuel-koo.vercel.app/images/nephron-twin.mp4) · team of 2
1st place, Bioengineering, Waterloo Engineering Competition 2026. My digital twin times the carbon changes, raising atrazine removal from 89% to 94% over 200 simulated seasons.
`Python` `NumPy` `Matplotlib`

**[Low-Cost 3D-Printed Grip Dynamometer](https://github.com/nxtkim-1/hand-dynamometer)** · [live](https://gripcheck.vercel.app) · team of 2
My part: the Flask app and analysis. A random forest flags unreliable trials with 0.99 macro-F1 versus 0.92 for rules on 1,000 simulated users, behind 102 pytest tests.
`Python` `Flask` `Arduino` `SciPy` `scikit-learn`

**[Duri: Real-Time App for Two](https://github.com/Samuel0720-source/duri-chrome-starter)** · [live](https://duri-chrome-starter.vercel.app)
A website, PWA and Chrome extension with calls and eight live games. All game rules run in 92 secured Postgres functions with row locks and revision numbers, and one golf physics simulation matches in SQL and TypeScript on 270 test shots.
`Next.js` `TypeScript` `PostgreSQL` `Supabase` `WebRTC` `Playwright`

**[Lumbar MRI disc herniation classifier](https://github.com/Samuel0720-source/Spine-ai)** · in progress
Preprocessing on the SPIDER dataset is done; the patient-level split and ResNet18 training come next.
`Python` `SimpleITK` `PyTorch`
