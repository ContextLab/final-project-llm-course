# Final Project: Your LLM Research Capstone

> **Getting your repository:** send me your team members' names and GitHub usernames ([details below](#getting-your-repository))
>
> **Due:** March 8, 2027 at 11:59 PM EST (your video needs to be ready to play by the start of class that day, at 10:10 AM)
>
> Work in the template notebook that's in your team's repository (I recommend using Google Colab), then save your notebook and your writeup to that repository before the deadline.

---

## Overview

For the problem sets, I chose the questions. For the final project, you do! You'll work in a team of 2-3 students to build something, test something, or figure something out about language models. You could come up with a new application, replicate and extend a published study, try out a new model or training method, or carefully evaluate what existing models can (and can't) do.

I'd like you to be ambitious. A few years ago, most of the projects listed on this page would have been too big for a student team to finish in three weeks. With AI tools like Claude, ChatGPT, and Gemini to help you write and debug your code, they're realistic. My hope is that you'll pick a question you actually care about, and that you'll end up with something you'd want to show to other people.

You'll have three weeks to work on your project (February 15 to March 8, Weeks 7-10). By the end you'll turn in a notebook with your code and results, a short writeup, and a video that we'll watch together in class.

## Learning Objectives

By the end of this project, you will be able to:

- Connect ideas from across the course, from rule-based systems (ELIZA) to transformers (GPT), and from embeddings to fine-tuning
- Design and carry out research: come up with questions, choose methods, implement them, and evaluate what you find
- Work with LLM tools and frameworks, such as Hugging Face, the OpenAI, Anthropic, and Gemini APIs, and PyTorch
- Use AI tools to take on a bigger project than you could otherwise finish in the time you have
- Explain technical work using code, figures, a video, and a written report
- Think critically about AI, including its limitations, biases, ethical implications, and effects on society
- Work as a team to divide up tasks and put the pieces back together

---

## Project Scope

Plan on roughly 30 hours per person in total, spread out over the three weeks (Weeks 7-10). The actual time will depend on your background and on what you decide to do.

### Scale and Ambition

**About the right size:**
- Fine-tuning a model on a custom dataset for a specific task
- Building a system with several components (e.g., RAG with custom embeddings and retrieval)
- Replicating a recent paper and extending it with new experiments
- Creating a new way to evaluate what LLMs can do
- Building an agent that uses several tools and reasoning components

**Too small:**
- Simple prompt engineering exercises
- Basic API wrapper applications
- Straightforward classification tasks using existing models
- Tutorials, or literature reviews without any implementation

**Too ambitious (probably):**
- Training a foundation model from scratch
- Building a production-scale application with a full frontend and backend
- Projects that need weeks of data collection
- Several unrelated research questions that should be separate projects

### Finding the Right Balance

As a rule of thumb, your project should have at least 3-4 substantial parts (e.g., you might prepare a dataset, fine-tune a model, come up with a way to evaluate it, and then analyze the results). Each part should take some thought to design and implement. You should also use several of the ideas we've covered in class, and use them correctly. If you're not sure whether your idea is the right size, please come talk to me about it!

---

## Project Types

Your project should fall into one or more of these categories:

### 1. Novel Applications of LLMs
Design and build a new application that uses LLMs to solve a real problem, or to do something useful.

**Examples:**
- Domain-specific assistants (e.g., a medical diagnosis helper, a legal research tool, or a tutor)
- Creative tools (e.g., a story co-writer, a game master, or a lyric generator)
- Accessibility applications (e.g., sign language translation or simplified text generation)
- Professional tools (e.g., a code documentation generator or a literature review assistant)

### 2. Research Replication and Extension
Reproduce results from a recent paper, then extend the work with new experiments, datasets, or analyses.

**Examples:**
- Replicate a fine-tuning approach from a paper, then test it on new domains
- Reproduce an evaluation study, then add more models or metrics
- Implement a published architecture, then remove components to see what each one contributes

### 3. New Model Architectures or Training Approaches
Modify an existing architecture, or try out a new way of training one. This is the most technical option, but it's achievable with some help from AI tools.

**Examples:**
- Modified attention mechanisms for specific tasks
- New approaches to fine-tuning (e.g., parameter-efficient methods)
- Hybrid architectures that combine different types of models
- Custom loss functions or training objectives

### 4. Analysis and Evaluation of LLMs
Run a careful study of what LLMs can do, where they fail, or how they behave.

**Examples:**
- Evaluating reasoning abilities across several models
- Measuring bias in specific domains, or towards specific demographic groups
- Testing how consistent and reliable a model is under different conditions
- Comparing different prompting strategies or model families

### 5. Multimodal and Agent-Based Systems
Build a system that combines text with images or audio, or an agent that can reason and use tools.

**Examples:**
- Vision-language systems for describing images or answering questions about them
- Agents that can plan, use tools, and complete complex tasks
- Multi-agent systems, where each agent has its own role
- Systems for retrieving or generating content across modalities

### 6. Safety, Alignment, and Ethics
Study a question about AI safety, bias, fairness, or how AI affects society.

**Examples:**
- Detecting and preventing jailbreaks
- Measuring and reducing bias
- Analyzing factuality and hallucinations
- Privacy and security in LLM applications

---

## Project Ideas

Here are 22 ideas to get you started. You can use one of these, combine a few of them, or come up with something entirely different.

If you're not sure where to start, try a few of the [course demos](https://context-lab.com/llm-course/demos/). Seeing where a model goes wrong is a good way to find a question. For example:

- The [RAG demo](https://context-lab.com/llm-course/demos/rag/) has a set of experiments under the question box, and most of them show a way that retrieval fails. (Ideas 1-3)
- Activity 4 of the [GPT playground](https://context-lab.com/llm-course/demos/gpt-playground/) tests how many examples a model needs to pick up a pattern, and activity 5 compares a model before and after instruction tuning. (Ideas 7 and 20)
- Part 5 of the [attention demo](https://context-lab.com/llm-course/demos/attention/) shows why attention isn't always a good explanation of what a model is doing. (Idea 19)

### RAG and Retrieval Systems

1. **Domain-Specific RAG System**: Build a retrieval-augmented generation system for a specialized domain (e.g., medical literature, legal documents, or historical archives). Implement custom embeddings and retrieval strategies, and compare them with baselines.

2. **Conversational Search Engine**: Create a search system that you can have a conversation with. It should keep track of context, ask clarifying questions, and cite its sources. Compare different retrieval and reranking strategies.

3. **Hybrid Retrieval Architecture**: Combine dense embeddings, sparse retrieval (BM25), and knowledge graphs. How much does each one contribute?

### Fine-Tuning and Adaptation

4. **Low-Resource Language Adaptation**: Fine-tune an LLM for a language or dialect that doesn't have much training data. Try techniques like cross-lingual transfer, data augmentation, and parameter-efficient fine-tuning.

5. **Scientific Writing Assistant**: Fine-tune a model on high-quality publications from a specific field, to help researchers write better papers. Implement style transfer and citation generation.

6. **Personalized Conversation Models**: Adapt a dialogue model to a person's preferences and communication style, while keeping it helpful and safe.

### Dialogue and Interaction

7. **Multi-Turn Reasoning Dialogues**: Build a conversational system that can work through longer reasoning tasks (e.g., math problems, logic puzzles, or strategic planning) while explaining its thought process.

8. **Empathetic Support Chatbot**: Create a chatbot for emotional support or mental health check-ins that draws on ideas from psychology. Evaluate its empathy, safety, and effectiveness using human ratings and automated metrics.

9. **Socratic Tutoring System**: Build a tutor that guides students through a problem by asking them questions, rather than by giving them the answer.

### Code and Technical Applications

10. **Code Documentation Generator**: Build a system that writes documentation for code repositories, including docstrings, README files, and tutorials. Test it on different codebases and programming languages.

11. **Bug Detection and Repair**: Develop an LLM-based system that finds and fixes bugs in code. Create a benchmark, and compare your system with existing tools.

12. **Technical Interview Practice System**: Create a system that runs realistic technical interviews, gives feedback, and adjusts the difficulty based on how you're doing.

### Creative and Cultural Applications

13. **Interactive Fiction Engine**: Build a system for telling stories together with a model. Can it keep the plot coherent and the characters consistent over a long interaction, while still giving the player real choices?

14. **Cross-Cultural Communication Assistant**: Develop a tool that helps people communicate across cultures by explaining context, suggesting phrasing, and flagging potential misunderstandings.

15. **Historical Dialogue Simulation**: Create conversational agents that represent people from different time periods. Train them on texts from the period, and evaluate how authentic they are.

### Cognitive Science and Modeling

16. **LLMs as Cognitive Models**: Do LLMs show human-like cognitive biases, heuristics, and patterns of reasoning? Compare how models behave with findings from the psychology literature.

17. **Language Acquisition Simulation**: Study how LLMs "learn" linguistic structures over the course of training, and compare what you find with data on how children acquire language.

18. **Theory of Mind in LLMs**: Design experiments that test whether models can represent other people's beliefs, intentions, and mental states.

### Interpretability and Analysis

19. **Mechanistic Interpretability Study**: Use techniques like attention visualization, activation probing, and causal interventions to work out how models carry out a specific task (e.g., factual recall, arithmetic, or syntax).

20. **Failure Mode Taxonomy**: Collect and categorize LLM failures across several models and tasks. Can you predict when a failure will happen, or find ways to prevent it?

### Advanced Reasoning and Agents

21. **Multi-Step Planning Agent**: Build an agent that can break down a complicated goal, make a plan, carry it out using tools, and adapt based on feedback. Test it on challenging benchmarks.

22. **Scientific Hypothesis Generator**: Create a system that reads research papers, identifies gaps, and proposes testable hypotheses. Ask domain experts to evaluate how novel and plausible the hypotheses are.

---

## Example Projects

I made up these examples to give you a sense of what I'm hoping to see (they aren't real student projects):

- **Cognitive bias evaluation framework**: Tests whether LLMs show human-like cognitive biases, and compares different families of models
- **Domain-adapted medical QA system**: A fine-tuned model that answers medical questions using retrieval augmentation, evaluated against human experts
- **Interactive mathematical reasoning tutor**: A Socratic dialogue system that guides students through proofs and problem-solving
- **Multimodal scientific figure understanding**: A system that can interpret graphs, diagrams, and figures from research papers, and answer questions about them
- **Debate agent with evidence retrieval**: A system that argues positions on controversial topics by finding and citing evidence

---

## Requirements

Your team will turn in three things: a notebook, a video presentation, and a writeup. All of them are due in Week 10.

### 1. Code Implementation

Turn in **one notebook** (please fill in the template, `FinalProject_Template.ipynb`). It should:

- Run in Google Colaboratory without errors (see [Notebook Requirements](#notebook-requirements))
- Contain all of the code we'd need to reproduce your results, including any code that downloads or loads your datasets, models, and other resources
- Explain your approach, your decisions, and your findings in markdown cells
- Include figures, tables, and other visualizations of your main findings
- Have clear instructions for running your experiments or using your system
- Be organized, with modular code and helpful comments

**Please save your notebook with its outputs.** I won't re-run your code for grading, since some projects need a GPU or a paid API key. Your score is based on the results that are saved in your notebook (including the figures), so please make sure that they're there when you turn it in! Save your figures as ordinary pictures in the notebook (e.g., using matplotlib). An interactive figure (e.g., from plotly) won't show up when I look at your work, unless you also save a static copy of it in the notebook.

Your notebook (and your writeup) should also cover these:

- What's your question, and how did you test it? Choose measures that make sense for your question, compare your approach with at least one baseline (i.e., something simpler), and tell me how much data you used. Don't test your system on the same examples that you used to build it.
- What do you think your results mean? Go through a few specific failures, and describe the main limitations of your approach.
- If one of the smaller pieces of your project isn't working, just say so.

### 2. Presentation

Record an **8-10 minute video** about your project. We'll play everybody's videos in class on Monday, March 8, and after yours is over your team will lead a short (2-3 minute) live Q&A.

- **Uploading your video**: Put it on YouTube (unlisted is fine), and add the link to the "Video" line at the top of your notebook and to your writeup.
- **When it's due**: The video needs to be ready to play, with the link in your repository, by the start of class (10:10 AM). If you want to make changes after that, you can replace it (and update the link) until everything is due at 11:59 PM that night.
- **What to cover**: Why did you choose this project? What did you do, what did you find, and what are the limitations? What should we take away from it?
- **What to show**: Use slides, figures, or a demo, so that we have something to look at.
- **Who takes part**: Everybody on your team should contribute to the video, and be ready to answer questions afterwards.

Make your video for your classmates. They know what we've covered in class, but they might not know anything about your specific topic. If you'd like some advice on planning and recording your video, I've put together some [presentation guidelines](https://github.com/ContextLab/llm-course/blob/main/slides/week10/presentation_guidelines.md) (these are optional).

You don't need to turn in your slides. If you'd like to include them, you can add them to your repository.

### 3. Writeup

Write a **2-5 page** summary of your project (not including references or appendices). Think of it as a mini research paper, with these sections:

**Introduction (0.5-1 page)**
- Motivation and background
- Your research questions or goals
- Why somebody should care about this problem

**Approach (1-2 pages)**
- The methods, models, and datasets you used
- Technical details of your implementation
- Your design decisions, and the reasons for them

**Results (1-1.5 pages)**
- Your main findings, with figures and tables
- Quantitative metrics and qualitative observations
- How your results compare with baselines or related work

**Discussion (0.5-1 page)**
- What your results mean
- Limitations, and what you'd improve
- Broader implications
- Future directions

**References**
- Cite the papers, models, tools, and datasets that you used
- Use a consistent citation format (e.g., APA or IEEE)

The numbers in your writeup should match the ones in your notebook, so please double check them if you re-run anything at the last minute.

Please turn in your writeup as a PDF named `writeup.pdf`, in the same repository as your notebook. If you include your slides as a PDF, call that file `slides.pdf` so that I know which is which.

---

## Timeline and Milestones

### Week 7 (February 15–21): Team Formation and Brainstorming
- Form a team of 2-3 students
- Send me everyone's name and GitHub username, by email or on Discord ([details below](#getting-your-repository))
- Brainstorm project ideas, and look at recent papers and existing systems for inspiration
- Identify the datasets, models, and tools you'll need
- Make a timeline, and decide who's going to start on what
- Consider meeting with me early on, to make sure that your project is a reasonable size
- **Milestone**: Your team is formed (and I know who's on it!), and you've chosen a project idea

### Week 8 (February 22–28): Core Development and Iteration
- Implement the main technical components
- Run experiments and collect results
- Adjust your approach as needed, based on what you find
- Start drafting your writeup and planning your video
- **Milestone**: Major progress on your implementation, and some preliminary results

### Weeks 9–10 (March 1–8): Final Push and Presentations
- Finalize your code, and make sure that your results are reproducible
- Finish your experiments and analyses
- Finish your writeup, and record your video
- Watch the videos together in class on Monday, March 8, and take part in the discussions
- **Milestone**: Your video is ready by 10:10 AM on March 8, and everything is turned in by 11:59 PM

---

## Submission Guidelines

### Getting Your Repository

Once you've formed a team, please send me everyone's name and GitHub username during Week 7 (February 15–21). You can [email me](mailto:jeremy@dartmouth.edu) or send me a message on Discord, and just one of you needs to do this. I'll make a private repository for your team, and GitHub will email each of you an invitation. You'll each need to accept your invitation before you can see your repository (or push anything to it). If you can't find the email, try checking your spam folder. Invitations run out after a week, so if yours stops working, please let me know and I'll send you another one.

Your repository will be called `ContextLab/final-project-llm-course-team-NN`, where `NN` is your team's number (it's in the invitation email). It starts out as a copy of [this template](https://github.com/ContextLab/final-project-llm-course).

### Turning In Your Project

By the deadline, your team's repository should have these files in it:

- `FinalProject_Template.ipynb`: your notebook. It's already in your repository. Please keep its name (and turn in just the one notebook), so that I know which file to grade!
- `writeup.pdf`: your writeup, with the link to your video
- `slides.pdf`: your slides, if you'd like to include them (this is optional)

**If you're working in Google Colab** (this is what I'd recommend):

1. Go to your team's repository on GitHub and click on `FinalProject_Template.ipynb`. Then click the "Open in Colab" badge at the top.
2. Click **Copy to Drive** (at the top of the page). The badge opens the class template, which you can't save changes to, so do this *before* you start working. One person can do this and then share the copy with the rest of the team.
3. Work on your copy. When you're ready to turn it in, choose **Runtime > Run all**, and make sure that everything runs without any errors.
4. Choose **File > Save a copy in GitHub**. Select your team's repository and the `main` branch, change the file path to `FinalProject_Template.ipynb` (Colab adds "Copy_of_" to the beginning), and click **OK**.
5. To add your writeup, go to your repository on GitHub, choose **Add file > Upload files**, select `writeup.pdf`, and click **Commit changes**.

The first time you do this, Colab will ask to connect to your GitHub account. If your repository isn't in the list, open Colab's settings (the gear icon), click **GitHub**, and check "Access private repositories and organizations".

**If you're working on your own computers**, clone your repository, work on the notebook there, and then push your files:

```bash
git clone https://github.com/ContextLab/final-project-llm-course-team-NN.git
cd final-project-llm-course-team-NN
git pull   # do this each time you start working, to get your teammates' changes
# ...work on FinalProject_Template.ipynb, and save it with its outputs...
git add FinalProject_Template.ipynb writeup.pdf
git commit -m "Complete final project"
git push
```

However you decide to work, only one person should edit the notebook at a time. Saving a copy from Colab replaces the version that's in your repository, so if two of you are working on separate copies, one of you will overwrite the other's changes. GitHub also doesn't accept files over 100 MB, so please don't push model checkpoints or large datasets. (You can put them somewhere public, such as the Hugging Face Hub, and have your notebook download them.)

If any of this is new to you, my [GitHub tutorial](https://github.com/ContextLab/llm-course/blob/main/admin/github-tutorial.md) goes through each step.

**However you turned it in, please check that it worked.** Open your repository on [github.com](https://github.com) and click on your notebook and your writeup. You should see your finished work there, including the outputs of your code. Try your video link in a private browser window too, to make sure that it works for other people. If you can't see something, then I can't either! You don't need to turn in anything on Canvas.

### Deadlines

- **Video, ready to play in class**: Monday, March 8, 2027 at 10:10 AM EST
- **Final versions of everything (notebook, writeup, and video link)**: Monday, March 8, 2027 at 11:59 PM EST

I'll grade the last version you pushed before the final deadline. Unlike the problem sets, final projects can't be late, and they can't be resubmitted for a regrade (they're due on the last day of class). If you think I've made a mistake in grading your project, please let me know and I'll take another look.

### AI Disclaimer Statement

Please fill in the "AI disclaimer" section at the end of your notebook. In a few sentences, tell me what your team did versus what AI did (for the code, the writeup, and the video). For example: *"We designed the experiments and wrote the discussion. Claude wrote the plotting code, which we tested and edited. We have all reviewed everything in this submission."* If you didn't use AI, just say so. If you worked with anybody outside of your team, please list their names here too. Once is enough: you don't need to repeat this in your writeup.

### Notebook Requirements

Your notebook must run in Google Colab. Please test it in a fresh Colab session before you turn it in.

**Setup and data:**
- Include all of your installation commands in the notebook (`!pip install ...`)
- Use publicly accessible datasets (or include code that downloads them)
- Include code that downloads your datasets automatically
- Don't rely on local files or proprietary data
- Describe any steps that need to be done by hand

**Models:**
- Use open-source models if you can (e.g., from Hugging Face). If your project needs an API key instead, explain how to get one. (Please don't put the key itself in your notebook!)
- For large models, use quantized versions or API access
- Keep Colab's limits in mind (e.g., RAM and GPU availability). You can use `!nvidia-smi` to check which GPU you have.
- If your project is too big for Colab, you can run parts of it on Hugging Face's computers using clustrix, like you did in [Assignment 3](https://contextlab.github.io/llm-course/assignments/assignment-3/#running-it-on-hugging-face). (This is optional, and it won't change your grade. Your notebook still needs to run in Colab.) Your team will have its own group, and you can spend up to $5 on this project. Since you'll be in more than one group by then, `"auto"` won't know which one to use. In the widget, click **Find my groups** and choose your team's group. Please set a time limit on every job. [Assignment 5](https://contextlab.github.io/llm-course/assignments/assignment-5/#training-a-bigger-model-optional) has an example that uses a GPU.

**Reproducibility:**
- Set random seeds
- Include version numbers for key libraries
- Save and load model checkpoints appropriately
- Document your hyperparameters

**Documentation:**
- Include docstrings for your functions
- Comment any complicated sections of code
- Include a table of contents if your notebook is long (the template already has one)
- Consider adding a "Quick Start" section at the top of your notebook, which shows somebody else how to try out your project. This is a suggestion, not a requirement.

### Before You Submit

- [ ] The notebook runs in a fresh Colab session without errors, and all of its outputs (including the figures) are saved
- [ ] You've compared your approach with at least one baseline, and you didn't test it on the same examples that you used to build it
- [ ] You've gone through a few specific failures, and described the main limitations of your approach
- [ ] Your writeup is saved as `writeup.pdf` (2-5 pages, not including references or appendices), and its numbers match the ones in your notebook
- [ ] Your video is 8-10 minutes long, and everybody on your team contributed to it
- [ ] The link to your video is at the top of your notebook and in your writeup, and it works in a private browser window
- [ ] There aren't any API keys in your notebook
- [ ] The "Team Contributions" and "AI disclaimer" sections are filled in
- [ ] You can see your finished notebook and your writeup in your team's repository on GitHub

---

## Grading Rubric

If you meet all of the requirements, you'll earn a solid "B." To move into (potential) "A" territory, you'll need to go above and beyond, or go especially deep into one or more parts of the project. If you're not sure what that might look like, please ask me!

Everyone on your team will receive the same grade. AI models help me score your notebook and your writeup, and then I look everything over and decide on the final scores. I score your presentation and your teamwork myself. (The [syllabus](https://context-lab.com/llm-course/syllabus/) explains how this works.)

| Component | Weight | Criteria |
|-|-|-|
| **Implementation** | 45% | Your project does what you say it does; it's ambitious enough, and uses ideas from the course correctly; the code is well-written and documented; somebody else could get the same results in Colab |
| **Results and Analysis** | 25% | Well-designed and thorough experiments; appropriate metrics and baselines; what we learned from your results; careful thinking about the limitations, and about what your results mean |
| **Presentation** | 15% | Clear and well-organized; holds the attention of (and makes sense to) somebody who hasn't thought about your topic before; covers everything listed [above](#2-presentation); everyone on your team contributed to the video, and can answer a few questions about the project afterwards |
| **Writeup** | 10% | Clear, concise, and well-structured; has all of the sections; enough detail and analysis; sources are cited properly |
| **Teamwork and Collaboration** | 5% | Everyone made a real contribution; the pieces fit together; you worked well together |

The scoring sheet that I'll use ([`presentation_rubric.pdf`](presentation_rubric.pdf)) is in your repository. It covers your whole project, not just the presentation.

Please fill in the "Team Contributions" section at the end of your notebook. A sentence or two for each person is plenty, and it counts toward your teamwork score. I'll also look at what each of you pushed to GitHub. If two of you worked together on one computer, that won't show up on GitHub, so please tell me about it! If something isn't working on your team, please tell me (privately is fine) as early as you can, so that we can figure out what to do about it.

**Bonus points:** I may also add up to +5 bonus points for a project that goes well beyond what I asked for (e.g., because of a new insight, a result that's worth publishing, or a system that people could really use).

---

## Tips for Success

### Start Early
Projects like these nearly always take longer than you expect, even with help from AI. If you start early, you'll have time to fix whatever goes wrong.

### Expect Some Things to Fail
Not everything will work on the first try, and that's normal in research. Leave yourselves enough time to try a few approaches.

### Choose a Reasonable Scope
It's better to do one thing really well than three things poorly. If your project turns out to be too ambitious, narrow it down rather than turning in something unfinished.

### Write for Other People
Somebody smart who isn't an expert on your topic should be able to follow your code, your writeup, and your video.

### Keep Notes
Keep track of your experiments, decisions, and results as you go. It'll make your writeup much easier, and it'll help you to figure out what worked and why.

### Divide Up the Work
Some of you may be better at (or more excited about) coding, running experiments, writing, or making figures. It's fine to divide things up that way, but everyone should understand the full project.

### Pick Something You Care About
You'll be spending a lot of time on this, so choose a project that you're curious about.

---

## Using AI

You're encouraged to use Claude, ChatGPT, Gemini, or any other AI tool (including models that run on your own computer) ([here's how to set one up](https://context-lab.com/llm-course/coding-agents/)) to help you build your project. For example, you can use them to:
- Implement things you haven't built before
- Write data processing pipelines and boilerplate code
- Debug tricky errors
- Understand an unfamiliar library or paper
- Brainstorm

You must:
- Write your own explanations, analyses, and reflections, in your own words and without using AI. This includes the text of your writeup.
- Take responsibility for whatever you turn in, and make sure that you understand it
- Test and verify anything that AI writes for you
- Keep track of what you use AI for, and tell me about it in your [AI disclaimer](#ai-disclaimer-statement)

The [syllabus](https://context-lab.com/llm-course/syllabus/) has the full AI policy, including what happens if somebody doesn't follow it.

---

## Resources

### Course Materials
The assignments and lectures cover many of the techniques that you might want to use:
- **Assignment 1 (ELIZA)**: Rule-based systems, pattern matching, conversation management
- **Assignment 2 (SPAM)**: Classification, evaluation metrics, text preprocessing
- **Assignment 3 (Wikipedia)**: Embeddings (LSA, LDA, Word2Vec, MiniLM), dimensionality reduction (PCA, MDS, UMAP), streaming, Hugging Face jobs
- **Assignment 4 (Customer Service)**: Semantic search, retrieval, evaluating a retrieval system
- **Assignment 5 (GPT)**: Model architectures, training from scratch, how transformers work

### Key Libraries
- Hugging Face Transformers (pre-trained models, tokenizers, fine-tuning pipelines)
- Hugging Face Datasets (access to thousands of datasets)
- OpenAI, Anthropic, and Gemini APIs (access to GPT, Claude, and Gemini models)
- LangChain (building LLM applications, chains, and agents)
- FAISS / Pinecone (vector databases for retrieval systems)
- PyTorch / TensorFlow (deep learning frameworks)
- Weights & Biases / TensorBoard (experiment tracking and visualization)
- [LM Studio](https://lmstudio.ai/) or [Ollama](https://ollama.com/) (running open-source models on your own computer)

### Datasets
- [Hugging Face Datasets](https://huggingface.co/datasets)
- [Google Dataset Search](https://datasetsearch.research.google.com/)
- [Kaggle Datasets](https://www.kaggle.com/datasets)
- [Common Crawl](https://commoncrawl.org/)
- [The Pile](https://pile.eleuther.ai/)

### Papers
- [arXiv cs.CL](https://arxiv.org/list/cs.CL/recent) (Computation and Language)
- [arXiv cs.AI](https://arxiv.org/list/cs.AI/recent) (Artificial Intelligence)
- [Hugging Face Trending Papers](https://huggingface.co/papers/trending) (the latest research with code; replaces Papers with Code)
- [ACL Anthology](https://aclanthology.org/) (NLP conference papers)
- [NeurIPS](https://neurips.cc/), [ICML](https://icml.cc/), [ICLR](https://iclr.cc/) (ML conferences)

---

## Questions?

Ask on our course Discord (it's also a good place to share ideas and find teammates), come to office hours, or send me an email. I'm happy to talk about project ideas, problems you're stuck on, or what you have so far. I encourage you to discuss your ideas with other teams, too. I'm looking forward to seeing what you come up with!
