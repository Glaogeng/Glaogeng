<!--
GitHub profile README for Glaogeng.
To use: create a PUBLIC repo named exactly "Glaogeng" on github.com/Glaogeng,
put this file in it as README.md. GitHub then shows it on the profile page.
Do this BEFORE applying to Grok for Builders — see ../CHECKLIST.md.
-->

# Hi, I'm Glaogeng 👋

**Independent builder · Gym owner · Neihuang, Henan, China**

I run two self-service gyms (Banli Fitness / 板栗健身） in Neihuang, a small city in Henan. My members train alone — no coach on the floor — so I build the software that coaches them.

## What I'm building

### 🏋️ [Banli AI Fitness Gym （板栗AI健身馆）](https://github.com/Glaogeng/banli-ai-fitness-gym)

A WeChat mini-program for my gyms' real members:

- **Personalized diet plans** — targets calculated per member, food data checked against the *China Food Composition Tables*
- **Personalized training plans** — generated from each member's body, goals and injuries, with automatic injury avoidance
- **Companion mode** — voice-guided workouts, set by set
- **Coach mode** — on-device pose detection (WeChat VisionKit) scoring reps in real time with spoken corrections — **55 exercises** supported so far (37 fully scored; 18 fixed-machine exercises scored on depth and rhythm)
- **876-exercise library** with Chinese names and form cues

**Status:** live product, currently in real-user testing with members of both gyms.

**Next (planned):** an AI coaching assistant powered by the Grok API, developed with Grok Build — see the [roadmap in the project README](https://github.com/Glaogeng/banli-ai-fitness-gym#roadmap).

## How I build

- I am not a software company. I am a gym owner who builds one product, for people I know by name.
- Every version is tested by real members, on real phones, on the gym floor, before it ships.
- If a feature can't be measured reliably, I don't ship it — exercises that the camera can't judge stay in voice-guided companion mode instead of being "coached" badly.

## Links

- Project: https://github.com/Glaogeng/banli-ai-fitness-gym
- Email: laogengde@gmail.com
