# Alvea

**Describe a process in plain text. Get a swimlane diagram, a list of weak points and a written procedure.**

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab?logo=python&logoColor=white)
![Works offline](https://img.shields.io/badge/works-offline-1e3a5f)
[![MIT](https://img.shields.io/badge/licence-MIT-00a86b)](LICENSE)

![A refund process typed as five lines becomes a diagram, a report and a numbered procedure](docs/media/demo.gif)

## An example

You write this:

```text
Customer: Request a refund [5m]
Support: Check the photo [15m]
If photo is missing, Support returns to Customer. Otherwise, Support confirms the damage.
If amount > 100, Manager approves the refund. Otherwise, System auto-approves the refund.
Finance: Pay the refund [1d]
```

Alvea draws this, without any AI:

![Swimlane diagram of the refund process with five lanes, two decisions and one loop back](docs/media/diagram.png)

## What you get

- **The diagram,** with one lane per team, decisions, parallel work and loops back. You can also build it from dropdown menus, without writing.
- **A report** with the longest path, the handoffs between teams, the loops and the step most likely to become a bottleneck. It is calculated with graph analysis, not guessed by a model.
- **A procedure (SOP)** with numbered steps, who does what, the decisions and the time limits.
- **Files to share:** PDF, PNG, SVG, Markdown, YAML and JSON.

## With or without AI

**Without AI,** Alvea reads short lines such as `Team: action [time]`. Nothing leaves your computer.

**With AI,** it can also read meeting notes or a long email. You choose the model: a local one with Ollama or LM Studio, or a provider such as Gemini, OpenAI, Anthropic or Mistral with your own key. The answer has to fit a fixed structure before it is drawn, and the key is not saved on the server.

## Run it

On Windows, double-click `start_alvea.bat`. On any system with Python 3.11 or newer:

```bash
pip install -r requirements.txt
python run_alvea.py --open
```

Tests: `python -m unittest discover -s tests` (39).

## What it does not do

- The diagram follows the BPMN style, with lanes, tasks and decisions. Some shapes are simplified, and it does not write `.bpmn` files for tools such as Camunda.
- Without AI, free text can be read wrongly. Start each line with the team, and give every "If" an "Otherwise".
- The grade from A+ to C is my own formula. It helps to compare two versions of the same process. It is not a standard.
- The report only knows what you write. Without times, the longest path uses rough effort points instead of hours.

## Where to look

| If you want to see | Open |
|---|---|
| How text becomes a process | [`nlp_parser.py`](alvea/engine/nlp_parser.py) |
| How bottlenecks and the longest path are found | [`analytics.py`](alvea/engine/analytics.py) |
| How the diagram is drawn | [`swimlane_svg.py`](alvea/engine/swimlane_svg.py) |
| How the procedure is written | [`sop.py`](alvea/engine/sop.py) |
| How an AI answer is checked and repaired | [`pipeline.py`](alvea/ai/pipeline.py) |
| Protection against unsafe addresses | [`ssrf.py`](alvea/security/ssrf.py) |

## Who made it

**Alejandro Sánchez Ramírez**, AI Agents & Automation Specialist and Business Analyst in Berlin. For four years I worked with procedures, quality checks and escalations for 14 European markets. Now I also build the automation.

I am looking for a role in process automation, AI operations or knowledge management in Berlin, and I am available now.
[LinkedIn](https://www.linkedin.com/in/sralejandrodeutschland/) · [Portfolio](https://asrtech-dev.github.io) · [Nexus Command](https://github.com/ASRtech-dev/nexus-command), the larger workspace for the same kind of work
