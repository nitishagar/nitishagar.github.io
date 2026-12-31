---
title: Taskcluster fellowship plan
---

# Fellowship plan: Taskcluster upstream work

Nitish Agarwal, application to FOSS United, 31 December 2026. Amount: INR 120,000 over six months.

A six-month part-time fellowship to keep working on Taskcluster, the open-source task execution system behind Mozilla's continuous integration and release process, including Firefox. I am a contributor, not a maintainer, and I do not work for Mozilla. The Taskcluster team has not been asked to endorse this request.

Why me: 17 of my pull requests have been merged into Taskcluster since November 2025, covering the web interface, worker manager, GitHub service, generic-worker and documentation. Before that I contributed to balena's open-source projects (2020 to 2022), and in 2026 I also had changes merged into Apache Superset, LiteLLM, NextDNS, Jenkins, minikube and Arduino CLI.

Why fund this from India: I do this work unpaid, in my own time, and the fellowship would let me set aside regular hours for it. I also want more developers in India to contribute to large open-source projects, and I would use this work to show them how.

Budget: INR 120,000 for about 120 hours of my time, roughly 5 hours a week for six months. No equipment or hosting costs.

Milestone 1 (months 1 and 2): worker reliability. Fix the crash when long-running workers upgrade from versions before 100 (9453), and work with the maintainers on letting tasks shut down cleanly before they are killed (9272). Both issues were open and unassigned on 31 December 2026.

Milestone 2 (months 3 and 4): things that trip up users. Make the Python client's download helpers usable from async code (8050), and document the Docker payload format that is now hard to find (8622). Also open and unassigned on 31 December 2026.

Milestone 3 (months 5 and 6): finish my open pull requests and share the work. Take hooks search beyond the current page (7972), the generic-worker error format that breaks macOS workers (9487) and Windows tests for the proxy's connection check (9650) through review. I also have a change for a misleading WebSocket error (9648); the maintainers would rather fix the load balancer first, so I will follow their decision. Run the community session described below.

If any of this is finished before the fellowship starts, or someone else fixes it first, I will agree a replacement with the maintainers and post the change publicly. Success is merged work or a maintainer's decision, not the number of pull requests.

Community in India: a progress update on the FOSS United forum every quarter, and one talk or hands-on session for a FOSS United or Python group on making a first useful contribution to a large project, using Taskcluster as the example. I will publish the material under an open licence.

After the fellowship: I plan to keep contributing at a smaller scale. All code goes upstream under the Mozilla Public License 2.0.

I use AI coding tools in my work and take responsibility for everything I submit. This application was drafted with AI help.

Links: [my merged pull requests](https://github.com/taskcluster/taskcluster/pulls?q=is%3Apr+author%3Anitishagar+is%3Amerged), [Taskcluster](https://github.com/taskcluster/taskcluster), [issue 7972](https://github.com/taskcluster/taskcluster/issues/7972), [issue 9487](https://github.com/taskcluster/taskcluster/issues/9487), [issue 9650](https://github.com/taskcluster/taskcluster/issues/9650), [issue 9648](https://github.com/taskcluster/taskcluster/issues/9648), [issue 9453](https://github.com/taskcluster/taskcluster/issues/9453), [issue 9272](https://github.com/taskcluster/taskcluster/issues/9272), [issue 8050](https://github.com/taskcluster/taskcluster/issues/8050), [issue 8622](https://github.com/taskcluster/taskcluster/issues/8622)
