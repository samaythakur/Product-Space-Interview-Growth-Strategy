# Product Space Interview Growth Strategy

This is a product strategy proposal for Product Space. People watch an interview video once and don’t come back. My plan turns each interview into practice: watch, answer the same question, compare, and track progress. I had no access to their data, so every idea is a small test.

[Full proposal, 7 pages](Documentation.pdf) | [Project page](https://samaythakur.vercel.app/#product-space-growth)

| Made for | When | Methods |
|---|---|---|
| Product Space, as a candidate proposal | October 2026 | Jobs-to-be-Done, RICE, North Star metric, A/B test design |

## The idea in one picture

![Six-step loop: discover, watch, practise, compare, track progress, and suggest the next question](images/loop.png)

*The loop that brings learners back. The last step suggests questions for the next guest, so it starts again.*

## The project, start to end

**1. The problem**

- Learners watch an interview video once and don’t come back.
- Free interviews are everywhere, so making more videos won’t fix it.

**2. The basic idea**

- People return to something when it helps them move forward and they can see it.
- Watching feels useful, but it doesn’t show if you are improving. Practice does.
- So the interview should be the start of practice, not the end.

**3. Who I chose first**

- Final-year students and career switchers, because they have an interview coming and need to practice now.

**4. What I would build, and why**

- Practice first: answer the question the guest was asked, then compare. It has high impact and low effort.
- Interviews sorted by target role, because people look for their own goal.
- Verified guests and one fixed format, because people act only on advice they trust.
- A weekly release, because a fixed day builds a habit.

**5. How I would measure it**

- I count learners who come back in a later week, not views. Autoplay and clips raise views without any learning.

**6. How I would test it**

- Give the feature to one group and not to another. Otherwise I can’t tell if the feature worked or the people were already motivated.
- Keep the practice question if 20% start it and more people return within 7 days. If not, stop and try the next idea.
- 90 days: measure first, then launch, then grow what works.

**7. What can go wrong**

- Few guests: start with past learners, and give each guest ready-made clips to share.
- Cost goes up: turn one recording into an interview, clips and practice questions.

**8. What is missing**

- I had no access to their data and have not interviewed learners. So the causes and targets are guesses to check in the first month.

**9. What I learned**

- Decide when to stop an idea before the test starts.

## In one picture

| Step | What happens |
|---|---|
| **Discover** | A shelf for the target role |
| **Watch** | A structured interview |
| **Practice** | Answer the same question |
| **Compare** | See the practitioner’s answer |
| **Track** | Progress and the next interview |
| **Ask** | Suggest a question for the next guest |

## More details

Click a line to open it.

<details>
<summary><b>How ideas were ranked</b></summary>

| Idea | Decision |
|---|---|
| **Practice question after each interview** | Do first: high reach, high impact, low effort |
| **Shelf for the learner’s target role** | Do first: high reach, low effort |
| **Verified guest badge and summary card** | Do first: high impact, low effort |
| **Weekly series, clips and community questions** | Next |
| **Search pages for each company and question** | Later: high effort, low confidence |
| **Heavy gamification, AI-made interviews** | Not now |

Ideas were scored high, medium or low on reach, impact, confidence and effort. The scores are my judgment, not measured data.

</details>

<details>
<summary><b>Experiments</b></summary>

| Test | Ship if |
|---|---|
| **Practice prompt after an interview** | 20% start practicing and 7-day return improves |
| **Role-based shelf** | Interview opens within 7 days rise 20% |
| **Verified badge and summary card** | Completion rises 10% or trust score rises 0.3 |
| **Weekly release with reminder** | Week-4 retention improves 5 points over control |
| **Clip styles** | Keep the style with the best click-through |

</details>

<details>
<summary><b>Targets to test</b></summary>

| Stage | What is measured | Target to test |
|---|---|---|
| **Discovery** | New users who open an interview in their first 7 days | Up 30% in 60 days, after a baseline |
| **Activation** | People who watch at least 60%, and who start practicing | 40% watch, 25% practice |
| **Retention** | Interview users still active in week 4, compared with others | 1.5 times the rate of non-users |
| **Credibility** | Rating after each interview | 4.3 out of 5, with 80% rated 4 or more |
| **Loop health** | Questions sent in, sign-ups from clips, practice completed | Rising every week |
| **Business** | Paid conversion and cost per weekly learner | Conversion up, cost down |

These are starting guesses, not results.

</details>

<details>
<summary><b>Main risks</b></summary>

| Risk | Planned action |
|---|---|
| **Not enough guests** | Build a list from past learners and guests, and offer them visibility and ready-made clips |
| **Quality drops as more interviews are made** | Keep the quality check and the fixed format, and review ratings every month |
| **Views rise but learning does not** | Track returning learners and completed practice, not views |
| **Production costs more than it brings in** | Track the cost per weekly learner, and reuse each recording |
| **Free interviews reduce paid course sales** | Keep interviews open, but put feedback and progress tracking behind sign-up or a paid plan |

</details>

<details>
<summary><b>What I chose not to do</b></summary>

- AI-generated interviews, because they risk trust before it is earned.
- Heavy gamification, before the core loop is proven.
- A paywall on everything, because it would hurt discovery.

</details>

<details>
<summary><b>Terms used</b></summary>

| Term | Plain meaning |
|---|---|
| **North Star metric** | The one number that best shows users are getting value |
| **RICE** | Reach, impact, confidence and effort: a way to rank ideas |
| **A/B test** | Show two versions to two groups and compare |
| **Holdout group** | Users who don’t get the change, used for a fair comparison |
| **Retention** | The share of users who come back |
| **Guardrail** | A number that must not get worse while another improves |
| **Jobs-to-be-Done** | Describing what a user is trying to get done |

</details>

## What is in this repository

| File | What it is |
|---|---|
| [Documentation.pdf](Documentation.pdf) | The full proposal, with the complete reasoning |
| [images/loop.png](images/loop.png) | The learner loop |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
