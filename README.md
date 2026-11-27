# From CSSE to Backend Engineer: A Graduation Learning Plan

![Cover illustration of a backend system: a client sends requests to an API, which reads and writes to a database, both on a cloud host. A latency graph below shows latency climbing to a bottleneck and dropping after the fix.](images/cover.png)

*Cover image © 2026 Slavik Arushanyan*

**Prepared for:** Husky student pursuing a job as a backend software engineer  
**Prepared by:** Slavik Arushanyan  
**Date:** November 5, 2026

© 2026 Slavik Arushanyan

---

**Table of Contents**

- [Purpose](#purpose)
- [Best Practices](#best-practices)
  - [Taking backend courses in order](#taking-backend-courses-in-order)
  - [Deploying and measuring a backend service](#deploying-and-measuring-a-backend-service)
  - [Contributing to open-source projects](#contributing-to-open-source-projects)
- [References](#references)

---

# Purpose

Most of what the CSSE core teaches you is how to write correct code. Backend job postings ask for more than that. GitLab's backend roles, for example, require experience fixing performance problems and the ability to work on a remote team, and none of those get much attention in core classes.[^1] This plan covers three things to do between junior year and graduation: take backend courses in the right order, deploy a service and measure how it performs, and contribute to an open-source project. The purpose of this plan is to get you to graduation with backend work you can point to on your resume and in interviews.

---

# Best Practices

Each practice below covers a gap the core leaves and gives you something concrete to show employers.

## Taking backend courses in order

The core gives you a solid base in data structures and algorithms, but it barely touches databases, networking, or cloud systems, which is what most backend work is built on. Kleppmann describes the main goals of a data system as keeping it reliable, scalable, and maintainable,[^2] and all of those depend on how databases and networks behave. Timing is the other issue. Some of these courses have prerequisites, and CSS 436 is only offered in winter and spring.[^3] Pairing each class with a piece of the same project also means you finish with one real system you can walk through in interviews, not a pile of separate homework assignments.

**Take CSS 475 Database Systems in junior year, then CSS 432 Network Design and Programming once you finish CSS 430, and leave CSS 436 Cloud Computing for senior winter.** CSS 430 is recommended before CSS 432, and CSS 436 requires one of the two.[^3] While you take each class, add one small piece to a personal server project. For example, build the database layer during CSS 475 and the REST API during CSS 432.

## Deploying and measuring a backend service

A personal or class project usually runs on your laptop with one person using it, so you never find out where it would break under real use. Diagnosing performance problems is listed as a requirement for every backend role at GitLab.[^1] Google's *Site Reliability Engineering* book recommends watching four "golden signals" on a live service: latency, traffic, errors, and saturation.[^4] Those numbers only mean something once a service is deployed. When an interviewer asks how you would handle a slow endpoint, you can answer with what you actually measured and fixed. Writing up what you built matters too, since GitLab also lists clear technical communication as a requirement.[^1]

**By the end of junior year, deploy one service with a database to a cloud host, load test it until it holds up at your target traffic, and write a one-page design doc on the tradeoffs you made.** Figure 1 shows how to read the golden signals during the test and what to fix when one breaks. Finish before senior fall, when full-time recruiting starts.

![Flowchart of the deploy-and-measure loop. Main path: deploy the service and database to a cloud host, load test it by ramping up traffic, and watch latency, errors, and saturation. If the service holds up at target traffic, write the design doc before senior fall. If not, check which signal broke first. Latency climbing points to slow database queries, fixed by adding an index or caching hot reads. Errors spiking points to requests timing out under load, fixed with timeouts, retries, and rate limits. Saturation maxing out points to CPU or database connections being used up, fixed with a connection pool or scaling up. After any fix, re-test.](images/figure1-signal-fixes.png)

*Figure 1. Using the golden signals to find what broke during a load test and what to fix*

## Contributing to open-source projects

GitLab lists open-source experience and developer tools as nice-to-haves for backend engineers, and it requires being able to work on a remote team that mostly communicates asynchronously.[^1] An open-source project covers both. You work in a codebase much bigger than anything from class, using the project's own Git and CI setup. People you have never met review your code in writing. Most students don't get that kind of review until their first internship, so a merged PR is public proof that you can already do the work remote backend teams hire for.

**Get at least two small PRs merged in a backend or developer-tools project before senior fall.** Start with something small like a typo or docs fix, and make sure to read the CONTRIBUTING file first.[^5] After you get comfortable, open an issue first for bigger changes.[^5] The Git workflow from CSS 360 covers most of the basics you need here.

---

# References

[1] GitLab, "Backend Engineering Roles," *The GitLab Handbook*, n.d. [Online]. Available: https://handbook.gitlab.com/job-description-library/engineering/development/backend/. [Accessed Oct. 26, 2026].

[2] [2] M. Kleppmann. *Designing Data-Intensive Applications*. (2017). Sebastopol, CA, USA: O'Reilly Media. [Print].

[3] University of Washington Bothell, "Computing and Software Systems," *UW Course Descriptions*, n.d. [Online]. Available: https://www.washington.edu/students/crscatb/css.html. [Accessed Oct. 26, 2026].

[4] R. Ewaschuk, "Monitoring Distributed Systems," in *Site Reliability Engineering*, B. Beyer, C. Jones, J. Petoff, and N. R. Murphy, Eds. Sebastopol, CA, USA: O'Reilly Media, 2016, ch. 6. [Online]. Available: https://sre.google/sre-book/monitoring-distributed-systems/. [Accessed Oct. 26, 2026].

[5] Open Source Guides, "How to Contribute to Open Source," *Open Source Guides*, n.d. [Online]. Available: https://opensource.guide/how-to-contribute/. [Accessed Oct. 26, 2026].

[word count: 648]

[↑ Back to top](#from-csse-to-backend-engineer-a-graduation-learning-plan)

[^1]: GitLab, "Backend Engineering Roles," *The GitLab Handbook*, n.d.
[^2]: M. Kleppmann, *Designing Data-Intensive Applications*, 2017.
[^3]: University of Washington Bothell, "Computing and Software Systems," *UW Course Descriptions*, n.d.
[^4]: R. Ewaschuk, "Monitoring Distributed Systems," in *Site Reliability Engineering*, 2016.
[^5]: Open Source Guides, "How to Contribute to Open Source," n.d.


