# SpendWise — Personal Budget & Expense Tracker

## Project Description
SpendWise is a responsive web application designed to help users track their monthly spending, set budgets, and manage personal finances in Kenyan Shillings (KSh). Users can set a monthly budget, log expenses across multiple categories (Food, Transport, Rent, Entertainment, Utilities, Savings, and Other), and automatically monitor their total expenses, remaining balance, and category-level spending breakdowns in real time.

## Technologies Used
* **HTML5** – Semantic structure for the dashboard, forms, and expense tables.
* **CSS3** – Custom styling, layout grid, and responsive design.
* **JavaScript (ES6+)** – Dynamic budget calculations, expense logging, category tracking, and DOM manipulation.
* **Git & GitHub** – Version control and remote source code hosting.
* **Netlify** – Cloud web hosting and Continuous Deployment (CI/CD).

## GitHub Repository Information
* **Repository Link:** `https://github.com`
* **Visibility:** Public
* **Main Branch:** `main`

## Live Netlify Website URL
* **Live Application:** [https://netlify.app](https://my-budget-tracker-kfmr.netlify.app/)

## Deployment Process Summary
1. **Project Preparation:** Reviewed the local SpendWise directory structure to ensure `index.html` was properly placed at the root and all asset, stylesheet, and script references used relative paths.
2. **GitHub Setup:** Initialized a local Git repository, committed all project files, and pushed the codebase to a new public repository on GitHub.
3. **Netlify Integration:** Logged into Netlify, selected **Import an existing project**, and connected the public GitHub repository.
4. **Build & Publish:** Configured the deployment settings to serve from the root directory and published the application live to the web.
5. **Continuous Deployment Verification:** Made a visible update to the local codebase, pushed the commit to the `main` branch on GitHub, and verified that Netlify automatically triggered a rebuild and updated the live site.

## Challenges Encountered During Deployment
* **Ensuring Public Accessibility & Clean URLs:** Initially, the project was deployed with an auto-generated preview URL (`my-budget-tracker-j57a.netlify.app`). Understanding how Netlify manages site ownership, custom subdomains, and continuous integration from GitHub required re-linking the project properly through a public GitHub repository so updates would deploy automatically.
* **Verifying Relative File Paths:** Double-checking that all CSS, JavaScript, and navigation routes resolved properly in a cloud hosting environment rather than relying on local machine paths.

## Lessons Learned
* **Continuous Deployment (CI/CD) Workflow:** Connecting GitHub directly to Netlify streamlines updates—every `git push` to the `main` branch automatically builds and deploys the latest version of the site without manual re-uploads.
* **Production Testing:** Always test a deployed site in an incognito/private browser window after deployment to confirm public visibility and verify that all interactive features and calculations work identically to the local development environment.
