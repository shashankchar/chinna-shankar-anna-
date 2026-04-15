# chinna-shankar-anna-
Bro, **first week project nee stages laga divide chesta** – raw ga, clear ga, no bakwas. Project name: **"Job Research Helper Agent"** (single agent, 8GB RAM safe, earning kosam base).

Idi simple: Job title or company name ivvu → agent research chestundi + useful points istundi (apply cheyadaniki, leads kosam). Earning ki first demo idi.

**Week 1 – 7 Days Stages (daily 1 hour max):**

**Day 1: Setup Stage (Today chey – 45 mins)**
- Ollama download & install (ollama.com Windows).
- Terminal open chesi:
  ```
  ollama pull phi4:mini
  ollama serve   ← background lo undali
  ```
- Python + VS Code ready.
- New folder "job_helper" create.
- Terminal lo: `pip install crewai`
- Test: `ollama list` run chesi phi4:mini unda chudu.

Done ante "Day 1 setup complete" ani cheppu.

**Day 2: First Code Run Stage (60 mins)**
- VS Code lo new file `job_research_helper.py` create.
- Ee code exact copy-paste:

```python
from crewai import Agent, Task, Crew, LLM

llm = LLM(model="ollama/phi4:mini", base_url="http://localhost:11434")

researcher = Agent(
    role='Job Research Helper',
    goal='Research job or company and give useful info for students',
    backstory='You are fast researcher helping Hyderabad students find jobs or leads',
    llm=llm,
    verbose=True
)

task = Task(
    description='Research this: {input_text}. Give 5 clear bullet points useful for applying or contacting.',
    expected_output='Bullet points summary',
    agent=researcher
)

crew = Crew(agents=[researcher], tasks=[task], verbose=1)

result = crew.kickoff(inputs={'input_text': 'Software Engineer job at Google Hyderabad'})
print(result)
```

- Run chey: `python job_research_helper.py`
- Slow ayithe close all other apps. Output vasthe screenshot or copy chesi pettuko.

**Day 3: Test & Debug Stage (60 mins)**
- Same code run chesi 3 different inputs try chey (example: "Data Analyst job in TCS Hyderabad", "Flipkart internship").
- Errors vasthe exact error copy chesi cheppu – nenu fix ista.
- Output better avvalante task description lo small changes chey.

**Day 4: Improve Output Stage (60 mins)**
- Code lo task modify chey: "Add one follow-up message suggestion" ani add chey.
- Run chesi chudu output ela undi.
- README file create chesi simple ga rayi: "My first local Agentic AI project on 8GB laptop".

**Day 5: GitHub Upload Stage (45-60 mins)**
- GitHub account create (free).
- New repo "job-research-helper-agent".
- Code + README upload chey.
- Repo link ready pettuko.

**Day 6: Polish & Test Stage (60 mins)**
- Agent prompt fine-tune chey (better bullets kavali ante).
- 4-5 real tests run chey (different jobs).
- Output clean unda chudu.

**Day 7: Review & Next Prep Stage (60 mins)**
- All tests review chey.
- LinkedIn/Upwork bio ready chey: "Built my first local Job Research Agent with CrewAI + Ollama (runs on 8GB laptop)".
- Week 1 complete ayithe "Week 1 done" ani cheppu – next week Lead Qualifier ki move.

**Raw Rules:**
- Prathi day end lo "Day X done, output ela undi" ani cheppu.
- RAM full ayithe Chrome close chesi run chey.
- Lazy avvu ante drop avuthav – daily run mandatory.

Ippudu **today Day 1 start chey**. Setup complete ayithe cheppu. Em error vachindi or output ela undi exact ga cheppu – next day sharp ga help chestha.

Blind ga follow avvala? Leda prathi stage lo enduku ante aduguthava? Decide chey ra. Editor open chey now. Go. Time waste cheyaku.
