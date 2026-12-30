<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Sidhartha Tummanapally. MSc Artificial Intelligence, Heriot-Watt University, Edinburgh, from January 2027.">
</picture>

<sub>The lines are the 2018 German Grand Prix, every driver's position on every lap, drawn from my <a href="https://github.com/sidharthabhi/f1-strategy-intelligence">F1 database</a>. Hamilton is the one in colour.</sub>

I'm Abhi. I finished a B.Tech in Computer Science (Data Science) at SR University in 2026 and I'm moving from Hyderabad to Edinburgh for the MSc. I train models, build the apps around them, and spend a lot of time checking whether a result is real.

I'm looking for research and engineering work in machine learning, LLM evaluation and applied AI.

[Portfolio](https://sidharthabhi.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/sidhartha-tummanapally-a79136288) · [Kaggle](https://www.kaggle.com/abhi1611) · [sidhartha1611@gmail.com](mailto:sidhartha1611@gmail.com)

## When does data augmentation hurt?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/specaugment-dark.svg">
  <img src="assets/specaugment-light.svg" width="100%" alt="Slope chart. Both models start near 70.7% accuracy. With SpecAugment the small CNN drops 1.5 points and ResNet18 gains 4.2 points, reaching 74.9%.">
</picture>

I trained a small CNN and a ResNet18 to recognise city sounds in UrbanSound8K. Without augmentation they tied at about 70.7%. SpecAugment then made the small network worse and the larger one better, and the gap between those two effects is significant (t = 4.96, p < 0.001). The best model reached 74.9% ± 6.2% across the dataset's official 10 folds. I used Grad-CAM to see which parts of each spectrogram drove the predictions.

## Apps you can try

**[MediCore HMS](https://medicore-hms-alpha.vercel.app)** runs a hospital's day: registration, scheduling, records, pharmacy, labs, beds and billing, 17 modules in all. Each of the 8 staff roles gets its own dashboard, and permissions are checked in the middleware, the API and the interface. Next.js, TypeScript, Prisma, PostgreSQL. [Code](https://github.com/sidharthabhi/medicore-hms)

**[Decision Intelligence Framework](https://dif-web.onrender.com)** reads a small business's monthly Excel sheet and suggests a hike, retain or review for each employee, with the reasoning shown. If the owner disagrees, it asks why and logs the answer. A review that took 2 to 4 hours by hand takes under 2 seconds. FastAPI, React, PostgreSQL, 86 automated tests. [Code](https://github.com/sidharthabhi/decision-intelligence-framework)

**[Career Ledger](https://career-ledger-taupe.vercel.app)** tracks job applications and picks out the skills that keep coming up in the job descriptions you save. FastAPI, React, PostgreSQL. [Code](https://github.com/sidharthabhi/career-ledger)

## Data work

| Project | What I found or built |
|:--|:--|
| [F1 Strategy Intelligence](https://github.com/sidharthabhi/f1-strategy-intelligence) | 208,962 laps from 149 races (2018 to 2024) in SQLite. 21 queries on undercuts, safety cars and tyre wear, all using one definition of a clean lap. |
| Two Numbers Don't Match | A bank reconciliation exercise on synthetic data. Traced a ₹52.9 lakh gap to six causes, leaving ₹116.95 explained by currency truncation. |
| Supply chain risk | Random Forest over 179K+ transactions and 45 suppliers, AUC 0.80, turned into 66 ranked recommendations in Power BI. |
| Fashion search with OpenCLIP | One set of image embeddings that handles recommendations, duplicate detection and text search. |

## Experience

**LLM Post-Training Associate Intern, Ethara AI** (remote, February to May 2026)<br>
Completed 1,200+ human-feedback tasks on image-generation models: rating outputs, rewriting prompts and flagging failures. That feedback contributed to a 15% improvement in response quality, and my automation scripts raised annotation throughput by 30%.

**President, E-Gaming Club, SR University**<br>
Ran 28 events and grew the club from about 400 members to over 1,600.

## Tools I use

Python, SQL, Pandas, scikit-learn, CNNs and transfer learning, Power BI<br>
FastAPI, React, Next.js, TypeScript, PostgreSQL, Docker, GitHub Actions

Certificates: [Architecting Solutions on AWS](https://drive.google.com/file/d/1jDotpgwrs4zwQcgcV78ay8zeRoBWqjJ5/view), [Data Structures and Algorithms, UC San Diego](https://drive.google.com/file/d/1F0PKEd_KTOQ-ECT1-dbdTSaciatwPosW/view), [Oracle SQL Databases, LearnQuest](https://drive.google.com/file/d/1AYQYNPLVAhLYSVBeKOJcmnj05U0ztqQP/view), [Python for Data Science, IBM](https://drive.google.com/file/d/1JdeK0HMFKsyTmKL2gGG1N_JG_GHPgGj-/view)
