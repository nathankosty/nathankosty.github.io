[About Me](#about-me) · [Skills](#skills) · [Projects and Experiences](#projects-and-experiences) · [Resume](#resume) · [Reflection](#reflection)

## About Me

**Nathan Kostynick**

- B.S. Computer Science and Data Science; minors in Applied Statistics and Philosophy
- College of Arts and Sciences, University of St. Thomas, St. Paul, Minnesota
- Expected graduation: May 2027
- Interests: data engineering, data science, analytics, software development, sustainability, ultimate frisbee, swing dance

I build data systems that people actually use. At QuVA Brightstream, that meant automated pipeline monitoring, so engineers caught failures before they caused problems. For GreenStep Cities, it meant a dashboard that worked with staff's existing spreadsheet instead of making them change it. My technical foundation comes from computer science, data science, and statistics, including research with the Minnesota DNR that reconstructed 40+ years of moose population data.

The other half of my education is what makes that work useful. Philosophy taught me to weigh competing goods and defend a position against its strongest objection, and I bring the same discipline to technical trade-offs. As a teaching assistant, a university ambassador, and an ultimate captain, I've learned to explain hard ideas simply and to give feedback that helps people improve. Together, these give me the skill to build reliable systems and the judgment and communication to make sure they solve the right problem.

[GitHub](https://github.com/nathankosty) · [LinkedIn](https://www.linkedin.com/in/nathan-kostynick-182200356) · [nathankosty@gmail.com](mailto:nathankosty@gmail.com)

## Skills

**Technical skills**

- **Languages:** Python, SQL, R, Java, TypeScript, C
- **Data science and statistics:** Pandas, NumPy, scikit-learn, PySpark, statistical modeling, maximum likelihood estimation, machine learning and predictive modeling
- **Data engineering and back end:** ETL and data pipelines, Azure Synapse, SQLite, database design and management, FastAPI, REST API development, Spring, Spring Batch
- **Visualization and BI:** Power BI, Tableau, Streamlit, dashboarding
- **Tools and practices:** Git and version control, SSMS, Power Automate, AI-assisted development (GitHub Copilot)

**Professional competencies**

- **Communication:** coaching students as a teaching assistant; presenting to families and donors as a university ambassador
- **Servant leadership:** captaining my ultimate team through film review, personal feedback, and practice planning
- **Teamwork:** a three-person capstone team; co-developing research models with a partner
- **Critical thinking:** philosophical argumentation; weighing technical trade-offs, such as choosing SQLite so GreenStep could maintain its tool after handoff
- **Adaptability:** working across two teams at QuVA Brightstream; adjusting my team's strategy after a down season
- **Digital awareness:** building data tools for public-good organizations like GreenStep Cities and the Minnesota DNR

## Projects and Experiences

### GreenStep Cities Staff Dashboard (CISC480 Capstone)

*Team of three, Fall 2026. My role: I contributed to every part of the project, including the data pipeline, the color parser, the dashboard, the API, and the PDF reports.*

![Diagram of the GreenStep data flow: the master Excel file goes through a cleaning and color parser into a SQLite database, which feeds a Streamlit dashboard, a FastAPI JSON API, and PDF reports](assets/img/greenstep-pipeline-diagram.png)

*How data moves through the system we built, from the program's Excel file to the dashboard, API, and reports.*

**Keywords:** Python, Pandas, SQLite, Streamlit, FastAPI, data pipeline, stakeholder requirements, Agile, sustainability

**Situation.** GreenStep Cities is a Minnesota sustainability program that tracks about 140 metrics for 44 cities in one master Excel file. Our client needed a way for staff to explore and compare city data without digging through that file. We turned the client's stakeholder requirements into user stories and built the tool in two-week Agile sprints.

**Obstacle.** Part of the file's meaning lived in its colors. Staff mark data quality with 5 cell colors across more than 3,300 cells, flagging values that are outdated or can't be compared between cities. A database can't read colors, and dropping them would let bad values into city comparisons. The tool also had to stay free and easy to maintain after we graduated.

**Action.** We built a data pipeline in Python and Pandas that rebuilds a SQLite database from the master file on every refresh, and wrote a parser that converts each cell color into a database flag. On top of that we built a Streamlit dashboard; a read-only JSON API with FastAPI, so the program's public Tableau dashboard and partners can pull clean data without emailed spreadsheets; and automated PDF progress reports for all 34 reporting cities.

**Result.** Staff kept their spreadsheet workflow, and flagged values stay out of comparisons. The PDF reports replace the per-city reports staff used to assemble by hand. Our client was very happy with how the tool works, and the project is set up for the next capstone team to add a data import feature and polish the interface.

### QuVA Brightstream: Data Engineering and Data Science Intern

*Minneapolis, June to August 2026*

![Diagram of the monitoring system: 670+ scheduled Azure Synapse jobs feed automated prep and refresh, then a Power BI monitoring dashboard, which sends alerts when a report falls behind](assets/img/quva-monitoring-diagram.png)

*How the monitoring system I built fits together (simplified, no company data).*

**Keywords:** data engineering, Azure Synapse, Power BI, Power Automate, Python, SQL, automation, pipeline monitoring, healthcare analytics

**Situation.** In summer 2026 I interned at QuVA Brightstream in Minneapolis, split across two teams. On the data engineering team, I worked with production Azure Synapse pipelines that run more than 670 scheduled jobs and feed the company's internal reports.

**Obstacle.** The team usually found out about failed jobs and stale dashboards only after something had already broken, and engineers spent time every day pulling and preparing data by hand.

**Action.** I automated data prep and refresh with Python, SQL, and Power Automate flows. I then built pipeline monitoring for all 670+ jobs and surfaced it in a Power BI dashboard that flags failed jobs, shows run-time trends, and sends an alert when any internal report falls behind its expected refresh time.

**Result.** The automation saves about 1.5 hours of engineer time every day, and the team now catches outages proactively instead of reacting after something breaks.

On the Software Products team, I also explored a newly onboarded national medical claims dataset with SQL and Python, engineered features so the data fit the inputs of existing machine learning models, and built a Power BI dashboard on market opportunity, reimbursement trends, and payer-mix and denial patterns with healthcare-systems experts. This side of the internship was my introduction to healthcare analytics.

### Reconstructing 40+ Years of Moose Population Dynamics

*Undergraduate researcher, St. Thomas Center for Applied Mathematics, with the Minnesota DNR, June to September 2025. My role: I co-developed the project with one other student, sharing the design and implementation of the predictive models.*

![Line chart of estimated moose abundance in northeastern Minnesota from 1985 to 2024, with an uncertainty band](assets/img/moose-population-estimates.png)

*Estimated moose abundance in northeastern Minnesota, 1985 to 2024, from our population reconstruction models.*

**Keywords:** R, statistical modeling, population reconstruction, maximum likelihood, wildlife ecology, conservation, interdisciplinary research

In summer 2025 I was an undergraduate researcher at the St. Thomas Center for Applied Mathematics, working with one other student under a faculty advisor and in partnership with the Minnesota Department of Natural Resources (DNR).

We built population reconstruction models in R for moose in northeastern Minnesota. The models combine four data sources (aerial surveys, harvest records, telemetry, and demographic data) in one maximum likelihood model, which we optimized with L-BFGS-B to estimate more than 40 parameters at once, including age-specific survival and vulnerability to harvest. This statistical modeling gave a better estimate of how the moose population has changed over the last 40+ years, including years with no survey data. The work received the Center for Applied Mathematics Research Award (2025).

This was interdisciplinary research. Building models that made sense meant learning the wildlife ecology behind the numbers, including survival, predation, and winter ticks. Our future-directions section connects the results to climate, disease, and habitat questions that matter for moose conservation.

### Conflict or Cohesion: Animal Liberation and Environmental Ethics

*Term paper, PHIL 258: Environmental Ethics, Spring 2025 (Philosophy minor, outside my CS major)*

![Diagram of the layered ethical framework: three nested circles labeled Individual, Community, and System](assets/img/layered-framework-diagram.png)

*The layered framework I propose in the paper: moral obligations at three levels, weighed against each other case by case.*

**Keywords:** environmental ethics, moral reasoning, argumentation, layered ethical framework, ecosystems, animal welfare, critical writing

I wrote this term paper for my Philosophy minor, outside my Computer Science and Data Science majors. It takes on a long-running debate in environmental ethics: can protecting individual animals and protecting whole ecosystems be compatible goals? Mark Sagoff argues they can't, because animal welfare centers on individuals while environmental ethics centers on species and systems. I side with Dale Jamieson, who argues that you can't care for animals apart from the environments they live in.

I then build on his view with a layered ethical framework. In it, moral obligations exist at three levels: the individual, the community, and the whole system. Hard cases, like removing an invasive species, are settled by weighing those layers against each other instead of choosing one. I end by answering the objection Sagoff would raise: that a layered view lets people pick whichever principle suits them. My reply is that weighing competing goods is how most ethical reasoning already works.

Writing it sharpened my moral reasoning, argumentation, and critical writing. I had to take a clear position, build past my sources instead of summarizing them, and defend my view against the strongest objection. It also connects to my technical work: my moose population research deals with the same individual-versus-population trade-offs, from the data side.

### Ultimate: Missing Regionals and Rebuilding as Captain

*Team captain, University of St. Thomas ultimate frisbee*

![Screenshot of the Purple Reign Stats app showing a player's top points, with scores, throws, catches, and touches for each point](assets/img/purple-reign-stats.jpg)

*The stats app I built for my team. It credits every touch in a point, not just goals and assists, so players can see their progress.*

**Keywords:** leadership, team culture, accountability, growth mindset, adaptability, feedback, film analysis, strategy, data analytics

**What we were trying to do.** Two seasons ago, our team qualified for regionals. We didn't graduate a single senior, so we went into last season expecting to be even better and make it back.

**What didn't go as well as we hoped.** We missed regionals. Our talent and experience hadn't gone anywhere; our mentality had. Practices got more casual, effort slipped, and we assumed experience alone would carry us. I was part of that. I showed up and played, but I didn't hold myself or the people around me to a higher standard.

**What I learned and what I do differently now.** Talent sets a team's ceiling, but team culture decides how close it gets to that ceiling. This year I became a captain to rebuild ours around a winning, high-effort mentality, a growth mindset, and the adaptability to change what isn't working.

- I use film analysis to give each player personal feedback on specific skills.
- I use what I see on film to find our weak spots and organize drills that target them.
- I research other teams and help shape our strategy, so we aren't relying on what worked two years ago.
- I built a data analytics app that tracks each player's stats and credits every contribution to a possession, not just goals and assists. Players can see their hard work turn into progress they can measure, which makes the effort feel worth it.
- At practice, I push everyone to work harder and set clear expectations from the start of the season. I keep the team, including me, to them, so accountability is part of every practice.

Stepping into leadership taught me that a capable team still needs someone to set the standard. I bring the same approach to group projects: find the gap, make a plan, and keep the effort high.

## Resume

[View my resume (PDF)](assets/Nathan_Kostynick_Resume.pdf)

## Reflection

My Holistic Signature Work reflection is the README of this site's repository: [read the reflection on GitHub](https://github.com/nathankosty/nathankosty.github.io#readme).
