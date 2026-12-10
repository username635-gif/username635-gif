# Hi, I'm Daniel van Zyl

Platform and backend developer in Cape Town, South Africa. I think around problems, not just at them: who depends on a system, what a change will affect and what the real cause is. Then I finish the job with whatever tools fit. I use AI every day, but the judgement stays mine.

I don't have five years of experience, but I can adapt to your company and learn how your team does things from day one, instead of carrying fixed habits from past work.

📫 vanzyldanie635@gmail.com · [LinkedIn](https://www.linkedin.com/in/daniel-van-zyl-233a99214)

---

## How I work, with and without AI

**Thinking around the problem**
- **Start with the why.** What does the person actually need, who relies on how it works today, and what breaks if I change it?
- **Find the real cause.** The first error is often only a symptom. I follow it until the cause is clear and fix that.
- **Think in systems.** A change in one place reaches data, permissions, other people's work and deployment. I check those edges before I ship.
- **Weigh the trade-offs.** Speed or safety, build or reuse, simple or flexible. I choose on purpose and explain why.
- **Not tied to one tool.** When one route stalls, I step back and find another way to finish.
- **Same quality, team or solo.**

**Telling right from wrong**
- An answer, whether mine, a colleague's or an AI's, is right when a test, a reproduction or the data proves it.
- I say clearly what is confirmed and what is assumed, then check the assumptions.

**Working with AI**
- **Context:** the real material, the goal, the constraints, what not to touch, and an example of a good result.
- **Prompting:** a plan and the ways it could fail before any code, then small steps, with verified and assumed parts labelled.
- **Review:** I check its work against the source. "Done" means proven, not reported.

**Reliability and people**
- I save a working checkpoint at every step, ship with a way back, raise blockers early, and keep code clear for the next developer.
- Clear communication: I explain decisions simply and turn discussions into written decisions people can act on.

---

## The problems I've worked on and how I thought about them

### Stanly: live Grade 12 Maths learning platform
*Sep – Dec 2026 · five-developer team · I owned the platform layer: sign-in, access, data and releases*

| The problem | How I thought about it | What I did |
|---|---|---|
| A double tap, a retry on a weak connection or two open tabs could **lose a learner's work or pay a reward twice**. | Real users retry, so the system has to expect the same request twice. I wrote the rule before any code: one submission, one result, one reward. | Saving became all-or-nothing, repeated submissions are ignored, and updates based on old data are rejected. Tests send submissions at the same moment and prove the rule holds. |
| Every new question needed a **developer to change code**. | The bottleneck was developers, not content. The people writing questions should be able to add them on their own. | Rebuilt the learning service so any reviewed question runs from content alone. |
| One user must **never see or change another user's data**. | If every feature checks users its own way, one of them will get it wrong. One shared check is safer than many. | Built one shared user check that every feature on the platform used, and tests that prove users stay separate. |
| **Five developers changing one database** at the same time. | The risk was the order of the changes, not the changes themselves. | Agreed names and order with the team, made changes one at a time, and tested both a fresh install and an upgrade from existing data. |
| **Releasing to a live platform** could leave it broken. | Plan the way back before the way forward. A failed release should never leave users with a broken site. | Health checks, a startup check that stops the app if settings are missing, and one-command release and rollback that stops before restarting if anything fails. I ran a rollback drill before launch and recorded the evidence. |
| Learners are **under 18**, and their personal data is protected by law. | Privacy rules shape how data is stored, so decide them early rather than bolt them on later. | Drafted the data retention, consent and deletion policy, including guardian consent, got it approved, and tested deletion before it went live. |
| The shared server's **nightly backup** wasn't doing its job. | It wasn't on my task list, but a broken backup puts everyone at risk, and nobody notices until it's too late. | With approval, I fixed the backup and added the platform to it. |

**Looking back:** several of my tasks waited on other people's content and decisions. Next time I would agree inputs, owners and decision dates at kickoff, and send setup requirements in week one.

### Capstack: lending platform demo
*Four connected apps: operations, partner, borrower and API*

| The problem | How I thought about it | What I did |
|---|---|---|
| Four apps needed to **share code without turning into one tangled app**. | Keep the apps separate but share the building blocks, so a fix is made once. | Put all four apps in one repository with shared packages. |
| **Deployment kept failing** on a hosting platform. | Check my own setup before blaming the code, and when fixes keep failing, ask whether the problem is mine at all. | Fixed a misconfigured project setting, then traced a second, stubborn error to the hosting platform rather than my code. |
| I didn't want to **depend on one hosting provider**. | If I understand what a host does for me, I'm never stuck when it fails. | Deployed to my own Linux server with a web server and process manager in front, and tested it on a temporary address before setting up a domain. |
| **Sign-in broke after deployment** but worked on my machine. | If it works locally but not on the server, the difference is the environment, not the code. | Read the sign-in code, found two settings that didn't match between the app and the server, and fixed them. |
| Screens looked **inconsistent and unreadable in dark mode**. | Fix the system, not each screen one by one. | Moved colours into shared theme settings, fixed the unreadable parts and added mobile navigation. |

---

## Currently learning
Algorithms and data structures, Python, and AWS fundamentals.
