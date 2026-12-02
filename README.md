<h1 align="center">Gabriel Mazor</h1>

<p align="center">
  <b>I build homes that run themselves, from the circuit board to the interface.</b><br>
  Co-founder at <a href="https://wishzz.com">wishzz.</a> &nbsp;·&nbsp; Design &amp; UX/UI &nbsp;·&nbsp; M.Sc. Machine Learning &amp; Data Science &nbsp;·&nbsp; Israel
</p>

<p align="center">
  <a href="https://wishzz.com"><img alt="wishzz.com" src="https://img.shields.io/badge/wishzz.com-DD8556?style=for-the-badge"></a>
  <a href="https://demo.wishzz.com"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-26292D?style=for-the-badge"></a>
  <a href="https://linkedin.com/in/gabrielmazor"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
</p>

---

## The short version

Since I was a kid I've been playing with electronics: planning boards, soldering things together, taking apart whatever had a circuit in it. That never stopped. It just got a bigger board, and the board is now a whole home.

My own apartment came first: 100+ devices, fully automated, with stronger opinions about when the lights should be on than I have. Then a few small projects for friends and family, then bigger ones for paying clients, and most recently a penthouse with 50+ lighting loads that now run fully autonomously. Shabbat mode included. Yes, it handles Shabbat. Now it's a company.

The route here: a web studio (**Brender**, 2017 to 2021) that shipped 150+ projects for 27 clients, Bezeq and AudioCodes among them; four years at **SAP.iO Foundries** working with startups on technical integrations and go-to-market; and in 2026, after SAP, a move to **HED** as a Solution Engineer. I know exactly what "make the logo bigger" means in Hebrew, English and Russian.

## How I think

I studied design and UX/UI, and it's the backbone of how I do product. I start with the person standing in a dark hallway reaching for a switch, then work backwards to the system that should have already turned the light on. Design gives me the *why* and the *feel*. Engineering lets me build it myself. The M.Sc. in machine learning is where I'm pointing it next: homes that learn a household's rhythm instead of waiting for rules.

## What I'm up to right now

**[wishzz.](https://wishzz.com)** I'm co-founding a home automation company for Israeli homes. The pitch: any home can be made *controllable*. We make it *autonomous*. Scenes that trigger themselves, lighting and climate that follow the people living there, and zero "which app was that in?" I design the systems, write the logic, and build the interface.

**WishzzOS.** The operating system your home was missing. Instead of a drawer full of hubs and a phone full of apps, one layer built from modules (lighting, climate, shutters, media, energy, scenes) that plug into the same core. A home gets a new ability by adding a module, not another app.

**Wishzz UI**, previously known as Savvy Cards. The interface layer of WishzzOS: custom dashboard cards for lights, climate, media, covers, cameras, energy and scenes, designed to feel like a product and not a settings menu. [Poke at the live demo](https://demo.wishzz.com) on phone, tablet, wall panel or desktop.

**M.Sc. final project.** A brain tumor segmentation study asking a question every hospital eventually asks: *a model trained at some hospitals, does it survive contact with the others?* Cross-institution generalization, per-patient Dice, patient-level splits, and a firm policy of not fooling ourselves with leaky evaluation.

## A day in my house, in YAML

```yaml
# automations.yaml (abridged, mostly true)
- alias: "Nobody home, so everything stops pretending"
  trigger:
    - platform: state
      entity_id: group.family
      to: "not_home"
      for: "00:05:00"
  action:
    - service: light.turn_off
      entity_id: all
    - service: cover.close_cover
      entity_id: all
    - service: climate.turn_off
      entity_id: all
```

That's the whole business model in twelve lines: a house that notices you left, so you don't have to. I also spent an embarrassing amount of time making presence sensors stop turning the lights off while I sit still at my desk. The M.Sc. was easier.

## Things I've built

| Project | The story |
|---|---|
| [autonomous-negotiation-agent-for-anl-2025](https://github.com/gabrielmazor/autonomous-negotiation-agent-for-anl-2025) | An agent that negotiates for itself. Tougher than it sounds: it never gets tired, and it never says "let me check with my partner." |
| [reference-free-english-hebrew-mt-evaluation](https://github.com/gabrielmazor/reference-free-english-hebrew-mt-evaluation) | Grading English to Hebrew machine translation with no answer key. Hebrew is hard to translate into. It is also hard to grade. |
| [graph-slam](https://github.com/gabrielmazor/graph-slam) | A robot figuring out where it is while building the map of where it is. Chicken, egg, linear algebra. |
| [mlds-computer-graphics-ray-tracing](https://github.com/gabrielmazor/mlds-computer-graphics-ray-tracing) | Light, but make it math. |
| [WebGL Basketball Court](https://github.com/gabrielmazor/Computer-Graphics-WebGL-Interactive-Basketball-Court) | An interactive 3D court in the browser. Shooting percentage not included. |
| [zigbee2mqtt](https://github.com/gabrielmazor/zigbee2mqtt) and [converters](https://github.com/gabrielmazor/zigbee-herdsman-converters) | Teaching devices to talk to a house that didn't ask to meet them. |
| [llm-rag-news-reranker](https://github.com/gabrielmazor/llm-rag-news-reranker) and [hands-on-rl](https://github.com/gabrielmazor/hands-on-rl) | LLM and reinforcement learning homework that grew up. |

## Toolbox

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
</p>
<p>
  <img alt="Home Assistant" src="https://img.shields.io/badge/Home%20Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white">
  <img alt="Node-RED" src="https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white">
  <img alt="Zigbee" src="https://img.shields.io/badge/Zigbee-EB0443?style=flat-square&logo=zigbee&logoColor=white">
  <img alt="MQTT" src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white">
</p>
<p>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-6DA55F?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="Three.js" src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white">
  <img alt="Webflow" src="https://img.shields.io/badge/Webflow-146EF5?style=flat-square&logo=webflow&logoColor=white">
</p>
<p>
  <img alt="Figma" src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white">
  <img alt="Illustrator" src="https://img.shields.io/badge/Illustrator-FF9A00?style=flat-square&logo=adobeillustrator&logoColor=white">
  <img alt="Blender" src="https://img.shields.io/badge/Blender-F5792A?style=flat-square&logo=blender&logoColor=white">
</p>

## Background

- 🎨 **Diploma** in Design and UX/UI
- 🎓 **M.Sc.** Machine Learning and Data Science, Reichman University (final project in progress)
- 🎓 **B.A.** Business Administration with Digital Innovation, Reichman University
- 🗣️ Hebrew, English, Russian
- 🧠 Highly technical, mission-driven, and a problem solver by default. Technical enough to build the system, designer enough to care how it feels, stubborn enough to ship it. Hand me a messy goal and a box of parts, and I'll come back with a working product and an explanation a client can follow.

## Say hello

Want a home that runs itself? Start at **[wishzz.com](https://wishzz.com)**.
Want to talk ML, systems, or something that doesn't fit in a box? **[LinkedIn](https://linkedin.com/in/gabrielmazor)** is the fastest way.

If you read this far, you're either hiring, building, or lost. All three are welcome.
