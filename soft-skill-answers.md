# Soft Skill Answers

**Name:** Omar Antonio Rodriguez Medrano
**ID:** ####

---

## Section 1. Behavioral and Situational Questions

### 1. Tell me about a time when you had a conflict with a team member. How did you approach the situation, and what was the outcome?

When I was working at Warner Bros., a senior colleague and I disagreed about using Amazon Kendra for our retrieval pipeline. He wanted to build it ourselves, with our own embedding model and chunking strategy. I preferred Kendra because its built-in role-based document access would save us a lot of infrastructure work. His concern was retrieval quality, which was a fair point.

Instead of going back and forth on opinions, we decided to test it. Together, we put together about 30 questions and agreed on thresholds for MRR, precision@5, and hit rate. Then we ran both approaches against them.

Kendra passed every threshold, so we agreed it was the best choice for both quality and security. What I took from it is that when you disagree on something technical, it helps to agree on how you'll measure success first. After that, the data makes the decision, and it stops being about who's right.

### 2. Tell me about a significant mistake you made at work. How did you take responsibility, resolve the issue, and ensure it didn't happen again?

I was building failure-prediction models from equipment telemetry. My first XGBoost model showed an AUC around 0.93 (est.), which looked great. But before the model review, I had to confirm the result was real.

I re-checked the split and found my mistake: I had split windows randomly, so the same machine appeared in training and tests. The model was memorizing machines, not learning failure. I flagged it at stand-up the same day instead of waiting for the review. I rebuilt validation with time-based backtests that held out whole machines and kept future work orders out of training. Then I added an automated leakage check to the pipeline.

Honest AUC dropped to around 0.81 (est.), but it held in the backtest. The production model warned about 10–14 days before failure (est.) and the analysts trusted it because we were open about the drop. The leakage check caught two similar issues later.

A number that looks too good usually is. I now set the validation design before I train anything.

### 3. Describe a situation where you had to manage multiple competing priorities. How did you organize your time and ensure timely delivery?

We had 6 weeks (est.) to deliver review thresholds for three equipment families before a dealer program launch. At the same time, analysts kept sending ad-hoc requests.

Hit the date without dropping quality or ignoring the analysts.

With the product owner, I broke the work into stories and ranked them: Must, Should, Could. Research questions became time-boxed spikes of 3 days. I set up a Kanban lane for ad-hoc requests with a WIP limit of 2, so they didn't swallow the sprint. I also moved slow feature generation into a scheduled PySpark job on Databricks and blocked two focus mornings a week.

Two families shipped on the date and the third the next sprint, which the PO agreed to in week 2 not in the last week. Feature runtime went from about 6 hours to 1.5 hours (est.). Say early what won't fit. A trade-off in week 2 is a plan; in week 6 it's a surprise.

### 4. In your previous roles, how did you interact with stakeholders? Did you communicate directly with them or primarily through your manager?

In December 2024, I joined Ford as Lead AI Architect for the dealer diagnostic assistant. There were a lot of teams involved: dealer service operations, warranty, platform engineering, security, privacy, legal, and of course the technicians. I gave myself the first 30 days to build trust and understand what each group needed before changing the design.

My manager introduced me to the directors and the product owner, and from there I set up one-on-ones with each lead, about 15 in the first month. I asked everyone the same three questions: what's slow today, what must never go wrong, and how will you judge success? I also visited a few dealerships to watch technicians work. Then I put together a stakeholder map and a RACI, and set up demos every two weeks and a monthly steering review.

Those conversations gave us our core design rules: read-only tools, market filters, and escalation to human reviewers. Security sign-off took about 4 weeks instead of the usual 8 to 10, because they'd been part of the design from the start. What I took from it is to go to stakeholders before you need their approval.

### 5. Tell me about a time when you failed to achieve an expected outcome. What did you learn, and how did it influence your approach going forward?

Back in 2020 at Netflix, I developed an initial log clustering pipeline relying on standard sentence embeddings. During a deployment, the system inadvertently merged timeout errors originating from two separate services into a single cluster. Consequently, an emerging failure was masked within an existing category, delaying the on-call team's response by roughly 40 minutes (est.), which ran completely counter to our goal.

I immediately reverted to the prior build that afternoon and drafted a post-mortem to analyze what went wrong. To address the core issue, I fine-tuned a custom Sentence-BERT architecture on our internal log data and enforced strict matching rules requiring identical service origins and exception types. Additionally, I integrated validation steps to benchmark clusters against historical incident records prior to shipping updates.

Cluster purity improved to roughly 0.91 (est.) from 0.72, cutting redundant notifications by about 60% (est.) while enabling engineers to manually un-suppress flagged patterns. What I took from it is that offline validation alone isn't sufficient; you must evaluate performance alongside the end users impacted when edge cases occur.

### 6. Describe a situation where you took the initiative beyond your assigned responsibilities. What motivated you, and what impact did it have?

While demonstrating an early prototype at Warner Bros. Discovery in 2023, the model pulled information from a superseded policy document to answer a rights question. Resolving this issue wasn't scoped into the sprint, but I recognized that outputting outdated guidance could introduce legal exposure and undermine user confidence in the system.

Ahead of the planned Kendra deployment, I initiated a proposal to map every question category directly to its verified source, functional owner, authorized user segment, and escalation workflow. I introduced this effort as a spike during backlog refinement and led collaborative sessions with legal and localization partners. We structured these requirements into explicit metadata tags including document status, effective date, and target territory, while implementing a fallback mechanism to display raw source files whenever confidence scores dropped or business logic conflicted.

Outdated responses dropped to zero across our evaluation dataset, and the legal department partnered with us to establish roughly 300 test cases (est.) as a mandatory deployment gate. What I took from it is that it's far better to proactively mitigate risk than to remediate it post-release.

### 7. Tell me about a time when you demonstrated leadership skills to motivate your team during a challenging situation.

At Ford in 2025, we went through a few weeks of retrieval failures, like the system pulling manuals for the wrong model year. The team was spending its sprints firefighting, and morale was low. As the lead, I had to get us out of reactive mode.

I started a weekly 'failure of the week' session, where we took one bad case and traced it end to end, with no blame. I also gave each engineer ownership of one part of the pipeline: the telemetry retriever, the manual retriever, or the critic agent. Then we made evaluation part of our definition of done and showed the eval dashboard at every sprint review, so everyone could see the progress.

Recall@10 went from about 0.72 to 0.88, wrong-filter results went to zero, and unplanned work dropped from about 40% of the sprint to 15%. What I learned is that people get motivated when they own something and can see it getting better.

### 8. Describe a situation where you were assigned a task outside your area of expertise. How did you approach it and ensure successful delivery?

At Netflix in 2020, I had a Sentence-BERT model in PyTorch, but the alerting systems ran in Java on EC2. I had to get the model running in production inside those Java services, and I'd never deployed a model inside the JVM.

I read the TorchScript and Deep Java Library docs and built a small prototype in two days. Then I asked a platform engineer to pair with me for an hour a day. I benchmarked latency and memory before touching production, and versioned the model in S3 so we could roll back if something went wrong.

We shipped in about three weeks. Embedding latency was around 15 milliseconds at p95, and caching repeated templates cut the embedding load by about 70%. Since then, my approach with anything new is to prototype small, ask the expert early, and measure before production.

### 9. Share an example of a professional goal you set for yourself. What steps did you take to achieve it?

In 2016, I was an associate analyst at General Motors, writing SQL and running baseline models that senior people had designed. My goal was to be the one designing and leading production AI systems end to end.

I treated each role as a step toward that. At ADM, I owned the models and the data lineage. At Netflix, I moved into deep learning and NLP. At Caterpillar, I learned MLOps at scale, and at Warner Bros. Discovery, I built generative AI with RAG and governance. I also completed a master's in Applied Statistics at UW–La Crosse to strengthen the theory behind it all.

Today I'm Lead AI Architect at Ford, designing a multi-agent system used by thousands of technicians. My next goal is to have more impact through a team, by mentoring engineers and setting AI standards across products.

### 10. Tell me about a difficult professional decision you had to make. What factors did you consider, and what was the outcome?

In late 2025, when I was at Ford, Gemini 3 Flash came out and business stakeholders wanted to switch right away because it looked better at reasoning. As the architect, I had to decide whether to promote it or keep Gemini 2.5 Flash in production.

I tested it offline first, replaying our golden set of about 400 real cases. The reasoning was better, but citation precision on EU market cases dropped from about 0.95 to 0.89, and it didn't always escalate when it should have. I walked the stakeholders through real examples, not just numbers, and agreed on clear promotion criteria with engineering and security.

We held it for about four weeks while we fixed the tool schemas and prompts, so those problems never reached technicians. Now stakeholders ask 'what does the eval say?' before they ask for a new model. For me, a newer model is a candidate, not an upgrade, until it passes your own tests.

### 11. Walk me through your problem-solving approach when dealing with a complex or unfamiliar issue at work.

I start by defining the problem and how we'll know it's fixed, including who's affected. Then I look at the data and reproduce the issue before I start guessing. From there, I list the possible causes, rank them by how likely they are and how cheap they are to test, and run the smallest experiment I can.

A good example is from Ford, when technicians were getting manuals for the wrong model year. I reproduced the problem on 50 replay cases and found that the model-year filter was stored as a string instead of a numeric range. I fixed the metadata and added a filter-correctness metric to our golden set, with a target of 100%, so we'd catch it if it ever came back.

Then I rolled the fix out gradually, starting with 5% of traffic, then 25%, then everyone, with a rollback ready. Wrong-year retrievals went to zero. After something like that, I keep monitoring it and run a short retro, because for me a problem isn't solved until we know it won't come back.
