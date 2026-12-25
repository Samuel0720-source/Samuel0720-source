# Samuel Koo

Biomedical Engineering (Co-op) at the University of Waterloo. I build search tools, medical prototypes and simulations. I test where they fail and share the results.

[Portfolio](https://samuel-koo.vercel.app/) · [Software and data projects](https://samuel-koo.vercel.app/?focus=sw#projects)

## Projects

**[ClearCart](https://clearcart-beta.vercel.app/)** · [compare rankings](https://clearcart-beta.vercel.app/compare?q=Bluetooth%20mouse%20under%20%2425) · [test results](https://clearcart-beta.vercel.app/about#results)

For “Bluetooth mouse under $25,” the original engine ranked a $25.99 listing third. I combined keyword and vector search with price and connection checks across 3,729 listings. The browser demo lets you explore the catalog. The comparison replays the Python engine’s rankings.

In 190 results from 19 feasible searches, budget violations fell from **45 to 0**. Relevance (nDCG@10) fell from 0.870 to 0.750 across all 30 searches. A language model wrote and graded the test.

`Python` `FastAPI` `BM25` `MiniLM` `FAISS` `JavaScript`

**[Camera Hand-Symptom Checker](https://github.com/Samuel0720-source/finger-color)** · [live](https://finger-color.vercel.app)
A browser app that checks hand symptoms for Raynaud's, trigger finger and carpal tunnel with a phone camera (MediaPipe hand landmarks, CIELAB colour change, 3D joint angles) against published clinical criteria. Pre-registered validation: a 3-person pilot against a goniometer, with the failed pass rules reported as they are.
`JavaScript` `MediaPipe` `Vite` `Python analysis` `Vercel serverless`

**[duri-chrome-starter](https://github.com/Samuel0720-source/duri-chrome-starter)** · [live](https://duri-chrome-starter.vercel.app)
A private real-time room for two people: chat, WebRTC calls, shared album, synced video and seven multiplayer games, as a website, PWA and Chrome extension. All rules live in Postgres (RLS + 88 security-definer functions); hidden game state never leaves the database. 66 unit, 32 database and live two-browser end-to-end tests on every push.
`Next.js` `TypeScript` `Supabase` `PostgreSQL` `WebRTC` `Playwright`

**[Nephron](https://github.com/Samuel0720-source/Nephron)**
Waterloo Engineering Competition (Bio-Engineering, 2-person team). My part: a digital twin for a farm-drain atrazine filter; a Monte Carlo model over 200 seasons shows sensor-driven control raises removal from 67% to 83%.
`Python` `NumPy` `Matplotlib`

**[Spine-ai](https://github.com/Samuel0720-source/Spine-ai)** · in progress
Lumbar MRI disc-herniation classifier on the SPIDER dataset: orientation-safe preprocessing done, patient-level split and ResNet18 training next.
`Python` `SimpleITK` `PyTorch`

## Contact
samuelkoo0720@gmail.com
