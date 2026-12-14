<p>
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/ansh-garg-mobile.svg">
    <img src="./assets/ansh-garg.svg" width="100%" alt="Ansh Garg, full-stack developer. From git init to global impact: Build to inspire.">
  </picture>
</p>

<p align="center"><a href="https://www.linkedin.com/in/ansh-garg-tech">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:gargansh2207@gmail.com">Email</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/PixelForge">PixelForge</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub?tab=repositories">Repositories</a></p>

<p>I’m <strong>Ansh Garg</strong>, a B.Tech Computer Science student at <strong>BMU</strong>. I’m based in New Delhi, India, where I run <a href="https://github.com/Ansh-2007-hub/PixelForge"><strong>PixelForge</strong></a>, my solo studio for web apps, AI tools and automation.</p>

<p>I like building software around a question. Can I move a 3D object with a pinch? Can I make sorting a bank statement feel like a game? Those questions became <a href="https://github.com/Ansh-2007-hub/ULTRON">ULTRON</a> and <a href="https://github.com/Ansh-2007-hub/Expense_Quest">Expense Quest</a>.</p>

<p>
  <a href="https://github.com/Ansh-2007-hub/PixelForge"><picture>
    <source media="(max-width: 680px)" srcset="./assets/studio-mobile.svg">
    <img src="./assets/studio.svg" width="100%" alt="PixelForge in New Delhi. My studio pass and an illustrated sunset over India Gate. Open the PixelForge repository.">
  </picture></a>
</p>

<p>My work spans <strong>full-stack app development, big data and cybersecurity</strong>. I’m especially interested in how backend systems handle growing datasets and how AI agents can work within clearly defined permissions.</p>

<h2>What I build</h2>

<p>
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/skills-mobile.svg">
    <img src="./assets/skills.svg" width="100%" alt="Full-stack apps, big data and cybersecurity. Interfaces, data pipelines, access control and file validation.">
  </picture>
</p>

<p><strong>Full-stack app development.</strong> I build the screens people use and the APIs behind them. In CircularX, a booking starts on a React map and ends with a QR code that a recycling hub can scan.</p>

<p><strong>Big data.</strong> I work on the steps that turn raw records into useful reports. My <a href="https://github.com/Ansh-2007-hub/Expense_Quest/blob/main/backend/src/reports.js">MongoDB aggregation pipeline</a> groups transactions by month, merchant and category. I’m interested in how those queries hold up as the dataset grows.</p>

<p><strong>Cybersecurity.</strong> I write tests for the requests an app should reject. In Expense Quest, I check that <a href="https://github.com/Ansh-2007-hub/Expense_Quest/blob/main/backend/test/upload-validation.test.js">signed-out users can’t upload statements</a> and that <a href="https://github.com/Ansh-2007-hub/Expense_Quest/blob/main/backend/test/security.test.js">repeated login attempts trigger rate limits</a>.</p>

<p>
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/night-train-mobile.svg">
    <img src="./assets/night-train.svg" width="100%" alt="A night train carries four steps from git init through build and test to git push.">
  </picture>
</p>

<h2>Inside three projects</h2>

<p>
  <a href="https://github.com/Ansh-2007-hub/ULTRON"><picture>
    <source media="(max-width: 680px)" srcset="./assets/ultron-mobile.svg">
    <img src="./assets/ultron.svg" width="100%" alt="ULTRON. Speak to a 3D orb, then pinch your fingers to move it. Everything runs in the browser. Built with Next.js, Three.js, MediaPipe. Open repository.">
  </picture></a>
</p>

<p><strong>A pinch should feel steady.</strong> The camera measures the gap between your thumb and index finger. If that gap hovers around a single cutoff, the orb can jump between moving and stopping. I used two thresholds so a tiny movement won’t break your grip.</p>

<p><a href="https://github.com/Ansh-2007-hub/ULTRON">View ULTRON</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/ULTRON/blob/main/lib/handTracker.ts">Hand tracking</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/ULTRON/blob/main/lib/orbScene.ts">Three.js scene</a></p>

<details>
  <summary><strong>How the hand tracker reads a pinch</strong></summary>

<p>One hand spins the orb. Pinch with both hands and move them apart to zoom. The tracker divides the finger gap by hand size, so moving closer to the camera doesn’t change what counts as a pinch. It grabs below <code>0.32</code> and releases above <code>0.45</code>.</p>

</details>

<p>
  <a href="https://github.com/Ansh-2007-hub/CircularX"><picture>
    <source media="(max-width: 680px)" srcset="./assets/circularx-mobile.svg">
    <img src="./assets/circularx.svg" width="100%" alt="CircularX. Estimate the value of old electronics and plan a pickup using a sample catalogue. Built with React, Express, Leaflet. Open repository.">
  </picture></a>
</p>

<p><strong>Where does an old phone go?</strong> I built a demo that follows a device from a household to a recycling hub. Upload a photo or a list of devices, see the estimated material value, then choose a pickup or drop-off. The hub can track the recovered materials and list them for bulk buyers.</p>

<p><a href="https://github.com/Ansh-2007-hub/CircularX">View CircularX</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/CircularX/blob/main/server/routes/schedule.js">Booking API</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/CircularX/blob/main/server/routes/inventory.js">Inventory</a></p>

<details>
  <summary><strong>Follow a drop-off booking</strong></summary>

<p>A user picks a hub on a Leaflet map and chooses a time. The Express route creates a booking ID and generates a QR code for check-in. The demo uses a sample catalogue and keeps bookings in memory, so you can explore the full flow without a live recycling partner.</p>

</details>

<p>
  <a href="https://github.com/Ansh-2007-hub/Expense_Quest"><picture>
    <source media="(max-width: 680px)" srcset="./assets/expense-quest-mobile.svg">
    <img src="./assets/expense-quest.svg" width="100%" alt="Expense Quest. Import a bank CSV and earn XP as you review transactions and spot duplicates. Built with React, Node.js, MongoDB. Open repository.">
  </picture></a>
</p>

<p><strong>One bank statement, one quest.</strong> Every reviewed transaction earns XP and lowers the boss’s health. Skipping a row leaves it for later. Changing a category won’t earn a second reward. When the quest ends, you can export a clean CSV or print a spending report.</p>

<p><a href="https://github.com/Ansh-2007-hub/Expense_Quest">View Expense Quest</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/Expense_Quest/blob/main/backend/src/csv.js">CSV importer</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/Expense_Quest/blob/main/backend/test/csv-preview.test.js">Import tests</a></p>

<details>
  <summary><strong>See what happens before the first XP</strong></summary>

<p>Bank exports vary. Some banks split debits and credits into separate columns. Others use signed amounts. The import preview lets you map the columns, flags likely duplicates and catches invalid dates before the review starts.</p>

</details>

<h2>More experiments</h2>

<p>
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/lab-mobile.svg">
    <img src="./assets/lab.svg" width="100%" alt="AutoWeb, Anveshi and MediAlert.">
  </picture>
</p>

<p><strong><a href="https://github.com/Ansh-2007-hub/AutoWeb">AutoWeb</a></strong> turns a brief into a page you can edit. I split the generated site into sections so you can move the pricing block, rewrite a headline and preview three screen sizes before exporting one HTML file. Generation uses Base44.</p>

<p><strong><a href="https://github.com/Ansh-2007-hub/anveshi-">Anveshi</a></strong> helps students in classes 1–8 move from an NCERT chapter video to a <a href="https://github.com/Ansh-2007-hub/anveshi-/blob/main/api.ts">chapter quiz</a>. Students can navigate in English, Hindi or Punjabi and compare their attempts on the same device.</p>

<p><strong><a href="https://github.com/Ansh-2007-hub/MediAlert">MediAlert</a></strong> brings reminders, dose logs and refill lists into one app. The <a href="https://github.com/Ansh-2007-hub/MediAlert/blob/main/src/pages/FamilyDashboard.jsx">family dashboard</a> lets people switch between household members and see their schedules and goals.</p>

<h2>My toolkit</h2>

<p>
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/tools-mobile.svg">
    <img src="./assets/tools.svg" width="100%" alt="TypeScript, React, Next.js, Node.js, Express, MongoDB, Three.js, MediaPipe, Gemini, Git, Vite and Tailwind CSS.">
  </picture>
</p>

<p>I use <strong>React and TypeScript</strong> for interactive screens, <strong>Node.js and Express</strong> for APIs, and <strong>MongoDB</strong> for reporting. For 3D work, I connect <strong>MediaPipe</strong> hand tracking to <strong>Three.js</strong>.</p>

<details>
  <summary><strong>How I built my studio site</strong></summary>

<p>For <a href="https://github.com/Ansh-2007-hub/PixelForge">PixelForge</a>, I used HTML, CSS and JavaScript. The <a href="https://github.com/Ansh-2007-hub/PixelForge/blob/main/main.js">Three.js background</a> runs at a capped frame rate so the page can show motion without spending every frame on the particle effect.</p>

</details>

<p>
  <a href="mailto:gargansh2207@gmail.com"><picture>
    <source media="(max-width: 680px)" srcset="./assets/connect-mobile.svg">
    <img src="./assets/connect.svg" width="100%" alt="Let’s build together. Email PixelForge.">
  </picture></a>
</p>

<p>Working on a data-heavy app, a secure backend or an unusual browser interaction? Send me the problem you’re trying to solve and what you’ve tried so far.</p>

<p align="center"><a href="https://www.linkedin.com/in/ansh-garg-tech">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:gargansh2207@gmail.com">Email</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub/PixelForge">PixelForge</a> &nbsp; · &nbsp; <a href="https://github.com/Ansh-2007-hub?tab=repositories">All repositories</a></p>

<details>
  <summary><strong>Profile in plain text</strong></summary>

From **`git init`** to global impact: Build to inspire.

I’m Ansh Garg, a B.Tech Computer Science student at BMU and founder of [PixelForge](https://github.com/Ansh-2007-hub/PixelForge). I work on full-stack app development, big data and cybersecurity in New Delhi, India.

- **[ULTRON](https://github.com/Ansh-2007-hub/ULTRON)** — Speak to a 3D orb, then pinch your fingers to move it. Everything runs in the browser.
- **[CircularX](https://github.com/Ansh-2007-hub/CircularX)** — Estimate the value of old electronics and plan a pickup using a sample catalogue.
- **[Expense Quest](https://github.com/Ansh-2007-hub/Expense_Quest)** — Import a bank CSV and earn XP as you review transactions and spot duplicates.

I also work on [Anveshi](https://github.com/Ansh-2007-hub/anveshi-), [AutoWeb](https://github.com/Ansh-2007-hub/AutoWeb) and [MediAlert](https://github.com/Ansh-2007-hub/MediAlert). [Email the studio](mailto:gargansh2207@gmail.com).

</details>
