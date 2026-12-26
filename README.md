# Jeff Taylor <img src="assets/3d-ranger-bn.svg" alt="3d Ranger Battalion scroll and crest, 75th Ranger Regiment" height="56">

I'm finishing my **bachelor's degree in Computer Science** and looking for roles in **software engineering, AI orchestration, and technical game systems**.

I've worked in aerospace manufacturing and served in the U.S. Army. As a Forward Observer, I was professionally good at finding coordinates. These days I use them to tell you when to step outside and see the ISS.

## Selected projects

### [Armies of Heresy](https://github.com/Jffrsntaylor/Armies-of-Heresy) · Python and JavaScript

I built an [offline roster editor](https://jffrsntaylor.github.io/Armies-of-Heresy/) for three tabletop wargames. They share a [rules engine](https://github.com/Jffrsntaylor/Armies-of-Heresy/blob/main/engine.js) that handles squad size, equipment swaps, and per-model costs.

- One [roster test](https://github.com/Jffrsntaylor/Armies-of-Heresy/blob/main/tests/rosters.cjs) gives a Space Marine a lascannon. The squad goes from 175 to 185 points, and the test checks that the Marine didn't keep his boltgun too.
- On each push to `main`, [GitHub Actions](https://github.com/Jffrsntaylor/Armies-of-Heresy/blob/main/.github/workflows/pages.yml) runs a [Python importer](https://github.com/Jffrsntaylor/Armies-of-Heresy/blob/main/prepare.py) against pinned community catalogues, checks the generated site, and deploys it to GitHub Pages.
- A separate [Playwright test](https://github.com/Jffrsntaylor/Armies-of-Heresy/blob/main/tests/pages.cjs) adds a squad, closes the tab, takes the browser offline, then reopens the roster and looks up rules in all three games.

### [Today in Space](https://github.com/Jffrsntaylor/TodayInSpace) · C#, ASP.NET Core, and Azure

I turned a class project into a [satellite tracker](https://space.evergreensystemswa.com/) that predicts visible passes from your ZIP code. To spot the ISS, you need a dark sky while the station is still in sunlight.

- My [pass finder](https://github.com/Jffrsntaylor/TodayInSpace/blob/main/src/TodayInSpace.Core/Visibility/PassFinder.cs) checks elevation, twilight, and Earth's shadow. [xUnit tests](https://github.com/Jffrsntaylor/TodayInSpace/blob/main/tests/TodayInSpace.Web.Tests/Sgp4ReferenceTests.cs) compare orbital predictions with published reference positions.
- A [Web Worker](https://github.com/Jffrsntaylor/TodayInSpace/blob/main/src/TodayInSpace.Web/wwwroot/js/sat-worker.js) calculates satellite positions off the main thread so you can rotate the 3D globe while it updates.
- [Azure Functions](https://github.com/Jffrsntaylor/TodayInSpace/tree/main/src/TodayInSpace.Function) refresh orbital and space weather data on a schedule, so the site can serve stored results without waiting on those feeds.

### [GreenScope](https://github.com/Jffrsntaylor/greenscope) · C and Win32

I wrote a Windows terminal monitor that [loads NVIDIA's management library at runtime](https://github.com/Jffrsntaylor/greenscope/blob/main/src/greenscope.c). If the GPU driver resets, GreenScope retries the connection every five seconds while continuing to report CPU, memory, disk, and network activity.

## AI orchestration in Today in Space

[Build brief](https://github.com/Jffrsntaylor/TodayInSpace/blob/main/.claude/skills/build-brief/SKILL.md) guides a coding agent through planning, implementation, and testing against the brief's acceptance criteria. [Ship](https://github.com/Jffrsntaylor/TodayInSpace/blob/main/.claude/skills/ship/SKILL.md) requires passing tests and a description of how to verify the change on the live site. I make the design decisions, review the code, and decide what merges.

## Off the clock

My Drake equation estimate is **1.35 detectable civilizations in the Milky Way**. Error bars available on request. They are large.

<details>
<summary>Show my math</summary>

$$N = R_{\ast} \cdot f_p \cdot n_e \cdot f_l \cdot f_i \cdot f_c \cdot L$$

| Term | Meaning | My estimate |
|---|---|---|
| $R_\ast$ | New stars formed in the Milky Way per year | 3 |
| $f_p$ | Fraction of stars with planets | 1 |
| $n_e$ | Habitable planets per planetary system | 0.2 |
| $f_l$ | Fraction of those where life appears | 0.001 |
| $f_i$ | Fraction of those where intelligence appears | 1 |
| $f_c$ | Fraction of those that become detectable | 0.9 |
| $L$ | Years a civilization stays detectable | 2,500 |
| $N$ | Detectable civilizations in the galaxy | **1.35** |

</details>

<details>
<summary>Information is physical</summary>

![Timeline, information is physical: 1867 Maxwell, Maxwell's demon. 1929 Szilard, measurement has an entropy cost. 1961 Landauer, erasing a bit costs at least kT ln 2. 1972 Bekenstein, black hole entropy. 1982 Bennett, the demon pays when it erases its memory. 1989 Wheeler, "It from bit". 2002 Lloyd, computational capacity of the universe. 2010 Verlinde, gravity as an entropic force.](assets/timeline.svg)

</details>

<details>
<summary>Contribution history</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-view.svg">
  <img alt="3D contribution graph" width="640" src="./profile-3d-contrib/profile-green.svg">
</picture>

</details>
