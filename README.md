# Hi, I'm Dnyaneshwar Fulsundar

Software Developer · Computer Engineering Undergraduate

Building software across backend systems, native applications and full-stack development, with a focus on concurrency, reliability and system design.

[LinkedIn](https://www.linkedin.com/in/dnyaneshfulsundar/) · [Email](mailto:dnyaneshwarxi@gmail.com) · [Stack Overflow](https://stackoverflow.com/users/26663464/dnyanesh) · [LeetCode](https://leetcode.com/u/dnyaneshxi/)

## Engineering Highlights

### TDrive — Cross-Process Runtime Ownership

**Stack:** Go · Wails · Android · JNI · SQLite

While extending [TDrive](https://github.com/dnyanesh1011/TDrive), an open-source Telegram-backed storage application, I addressed backend ownership coordination between Android foreground and headless execution.

- Centralized runtime ownership to prevent competing backend consumers.
- Coordinated cancellation, operation draining and resource release.
- Validated persistent backup state, deduplication and interrupted-job recovery.
- Tested concurrency using Go's race detector and native instrumentation on a physical Android device.

#### Implementation history

| Commit | Contribution |
| --- | --- |
| [`84aa592a`](https://github.com/dnyanesh1011/TDrive/commit/84aa592a) | Synthetic Android headless JNI probe |
| [`bd41320b`](https://github.com/dnyanesh1011/TDrive/commit/bd41320b) | Physical-device headless JNI validation |
| [`4eb85290`](https://github.com/dnyanesh1011/TDrive/commit/4eb85290b44d5ce5954fa2b3602d3d3a4fbd593d) | Centralized backend runtime ownership |
| [`582cd6e6`](https://github.com/dnyanesh1011/TDrive/commit/582cd6e604f39184bebacaa63547461812ce317c) | Android shared runtime ownership validation |
| [`b8a08ce6`](https://github.com/dnyanesh1011/TDrive/commit/b8a08ce615cd3fdcb50a1227a6c88227e1b1c2b7) | 16 KiB native library alignment |

**Status:** Runtime ownership and synthetic recovery scenarios validated. Full restartable Android lifecycle remains in development.

[View merged pull request](https://github.com/dnyanesh1011/TDrive/pull/1) · [Source code](https://github.com/dnyanesh1011/TDrive)

## Technical Stack

| Area | Technologies |
| --- | --- |
| Languages | ![Languages](https://skillicons.dev/icons?i=go,ts,js,py,cpp,c) |
| Frontend | ![Frontend](https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind) |
| Backend & data | ![Backend and data](https://skillicons.dev/icons?i=nodejs,django,sqlite,firebase) |
| Native & tooling | ![Tools](https://skillicons.dev/icons?i=androidstudio,docker,git,github,linux,vscode) |

**Additional frameworks:** Wails, Tauri, React Native, Expo  
**Engineering:** Concurrency, system design, native interoperability, full-stack development, fault recovery and automated testing.

## GitHub Activity

[![GitHub contribution summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dnyanesh1011&theme=github_dark)](https://github.com/dnyanesh1011)

## Connect

[GitHub](https://github.com/dnyanesh1011) · [LinkedIn](https://www.linkedin.com/in/dnyaneshfulsundar/) · [Stack Overflow](https://stackoverflow.com/users/26663464/dnyanesh) · [LeetCode](https://leetcode.com/u/dnyaneshxi/) · [Email](mailto:dnyaneshwarxi@gmail.com)
