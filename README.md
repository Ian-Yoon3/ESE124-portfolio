# ESE 124 Professional Portfolio

## What to do

1. Copy this README and the Projects folder into your GitHub portfolio repository.
2. Choose one project to showcase: BroBank, your final project, or another programming project you worked on. Add its files in the [Projects](Projects/) folder.
3. Replace the bracketed text below with your own words. For a group project, describe your individual contribution.
4. Check that your project files are visible, then submit your GitHub portfolio repository link as directed in the assignment.

## About me

[Sunghyuk (Ian) Yoon](https://github.com/Ian-Yoon3). I am an Electrical and Computer Engineering student at Stony Brook
University in a dual-degree program with Dongguk University.
This year I took part in several challenges and team projects.
One of them, [TouchSpace](https://github.com/holokcheung/touchspace), won Anthropic's Claude for Public Benefit prize at Cal Hacks 13.0,
and another is the [Supply Chain Recovery Decision Agent](https://github.com/Ian-Yoon3/IBM-Bibimbab), built with team Instant Bibimbab Masters
in the IBM SkillsBuild AI Experiential Learning Lab.


## Supply Chain Recovery Decision Agent (IBM SkillsBuild AI Experiential Learning Lab)

A team project of four for the IBM SkillsBuild AI Experiential Learning Lab,
written in Python. The full repository is in `Projects/IBM-Bibimbab-main.zip`.

**What it does:**  A manager asks in plain English how to recover from a late
component delivery. A simulation engine computes each recovery option, and a
Monte Carlo engine shows how each option holds up when delivery dates are
uncertain.

**What I did:** My part was the agent layer (`agent/`) and the Monte Carlo
engine (`montecarlo/`). The first feature is two-level sampling. The engine
draws 1,000 parameter sets and 200 situations for each set, then groups the
200,000 situations into 44,006 weighted worlds. The second feature is a run
fingerprint. A SHA-256 hash of the inputs, the settings and the code is stored
with each result, and a stored result is refused when any of them has changed.
I designed both features and verified their results. The code was written with
IBM Bob, the AI coding assistant that the program required. The calculation
engine, the data and the UI were built by my teammates.

**What I learned:** Testing against answers worked out before the code exists.
The estimation step has closed-form answers that are exact fractions. I derived
them first, and the tests compare the output of the code with them exactly
using Python's `Fraction`. Code from Bob was accepted only when it matched.

**How to run it:** Unzip `Projects/IBM-Bibimbab-main.zip` and run the commands
from the repository root. Python 3.11 or newer is required. No input files are
needed. The data is in `data/`.

```
python -m unittest discover -s tests    # runs 1,142 tests, about one minute
python -m engine.runs --check           # checks the stored Monte Carlo run
python demo.py                          # engine walkthrough in the terminal
pip install -r requirements.txt
python -m streamlit run app.py          # opens the app
```

The first three commands need no installation. The app opens in Fixtures mode
and shows saved answers from real agent runs. Asking the live agent a new
question needs IBM watsonx.ai credentials, which are not included.
