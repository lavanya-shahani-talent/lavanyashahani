# Talent Studio

An original interactive recruiting workflow prototype by Lavanya Shahani, built with AI-assisted development.

## Run
Download `index.html` and open it in a modern browser. No installation, dependencies, account or API key required. For hosted access, enable GitHub Pages from the repository settings and select main / root; then navigate to `/talent-studio/`.

## Features
Hiring intake, Boolean search, candidate outreach, role research, structured interviews and market research planning. Enter role requirements, choose a workflow, generate a result, copy or export it. Load the GTM sample to explore a different role family.

## Architecture
Single-page HTML/CSS/JavaScript application. Inputs are processed locally using deterministic templates. The optional AI prompt generator prepares text for an approved external assistant; it does not invoke a model. No backend, storage or telemetry.

## Validation checklist
Open the HTML in a browser, exercise all six tabs with the engineering and GTM examples, change requirements, verify outputs reflect inputs, export text and test narrow-screen layout. Browser runtime testing has not yet been independently completed.

## Responsible use
Use synthetic or nonconfidential role information. Review every output for accuracy, relevance and fairness. No automated candidate ranking, hiring decisions, live market data or proprietary employer material. Validate Boolean syntax on the target platform.

## Roadmap
Optional authenticated model integration, deeper role-specific knowledge, automated tests and analytics.
