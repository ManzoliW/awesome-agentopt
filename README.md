# Awesome AgentOpt [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools that **optimize AI agents without (or before) touching model weights**: skills, prompts, harnesses, evaluators, environments, model routing and workflows.

Agent optimization (AgentOpt) treats everything *around* a frozen model as trainable: the skills it loads, the prompts and context it sees, the harness it runs in, the evaluator that scores it, the environments it practices in, and which model handles which step. This list collects the **runnable** projects for doing that. For paper reading lists, see [Related Lists](#related-lists).

Projects tagged with [`agentopt`](https://github.com/topics/agentopt) on GitHub are tracked here.

## Contents

- [Skill Optimization](#skill-optimization)
- [Prompt and Program Optimization](#prompt-and-program-optimization)
  - [Frameworks](#frameworks)
  - [Platform and SDK Optimizers](#platform-and-sdk-optimizers)
  - [Prompt Optimization Methods](#prompt-optimization-methods)
- [Tool Optimization](#tool-optimization)
- [Context and Experience Learning](#context-and-experience-learning)
  - [Playbooks and Strategy Memory](#playbooks-and-strategy-memory)
  - [Procedural and Workflow Memory](#procedural-and-workflow-memory)
  - [Learning from User Feedback](#learning-from-user-feedback)
- [Harness Optimization](#harness-optimization)
  - [Harness Design and Search](#harness-design-and-search)
  - [Trace- and Eval-Driven Improvement](#trace--and-eval-driven-improvement)
  - [Multi-Method Frameworks](#multi-method-frameworks)
- [Workflow and Agent Design Search](#workflow-and-agent-design-search)
- [Evaluator Optimization](#evaluator-optimization)
- [Environment Optimization](#environment-optimization)
  - [Tool-Use Environment Synthesis](#tool-use-environment-synthesis)
  - [Task and Trajectory Synthesis](#task-and-trajectory-synthesis)
  - [Coding and Terminal Environments](#coding-and-terminal-environments)
  - [Environment Libraries](#environment-libraries)
- [Model Routing and Selection](#model-routing-and-selection)
- [Evolutionary and Self-Improving Systems](#evolutionary-and-self-improving-systems)
- [Measurement and Observability](#measurement-and-observability)
  - [Benchmarks](#benchmarks)
- [Agent RL Training](#agent-rl-training)

## Skill Optimization

*Learn, refine and validate reusable natural-language skills for frozen agents.*

- [SkillOpt](https://github.com/microsoft/SkillOpt) - Text-space optimizer that trains reusable skills for frozen LLM agents through trajectory-driven edits and validation-gated updates.
- [Resource2Skill](https://github.com/microsoft/Resource2Skill) - Distills human-created multimodal resources into executable skills that agents can browse, compose and run.
- [darwin-skill](https://github.com/alchaincyf/darwin-skill) - Autoresearch-style loop for Claude Code skills: evaluate, improve, test, then keep or revert.
- [EvoSkill](https://github.com/sentient-agi/EvoSkill) - Discovers and refines skills and prompts for coding agents (Claude Code, Codex CLI, OpenCode, OpenHands) by evolving them from benchmark failures.
- [Hermes Agent Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution) - Evolves Hermes Agent skills, tool descriptions and system-prompt sections with DSPy and GEPA, gated by held-out tasks and regression checks.
- [SkillClaw](https://github.com/AMAP-ML/SkillClaw) - Evolves agent skills in the background from real sessions, aggregating lessons across sessions, agents and users.
- [AutoSkill](https://github.com/ECNU-ICALK/AutoSkill) - Extracts reusable skills from dialogues and trajectories, then keeps improving them through merging, versioning, replay and mutation.
- [SkillHone](https://github.com/Tencent/SkillHone) - Repairs whole skill repositories (SKILL.md, scripts, references) from agent failure evidence, landing each fix as a tested local PR.
- [OpenSkill](https://github.com/OpenLAIR/OpenSkill) - Open-world skill self-evolution: builds skills from open-world resources and verifies them on self-constructed virtual tasks.
- [skill-up](https://github.com/alibaba/skill-up) - Evaluates Agent Skills against declarative cases across agent engines and evolves them in an eval-to-evolution loop gated by evidence.
- [Ingot](https://github.com/SlanchaAI/ingot) - Versions agent skills and runs SkillOpt-generated challenger edits against held-out tasks, quarantining them until a human promotes them.
- [SkillOpt-Lite](https://github.com/EvolvingLMMs-Lab/SkillOpt-Lite) - A coding agent runs looped `skill.md` optimization, optionally editing harness code, against bundled benchmarks.
- [Skill-Pro](https://github.com/Miracle1207/Skill-Pro) - Evolves a pool of natural-language skills for a frozen agent with non-parametric, text-space PPO (ICML 2026 spotlight).
- [XSkill](https://github.com/XSkill-Agent/XSkill) - Distills multimodal agent rollouts into skill documents and experience entries through cross-rollout critique, retrieved at inference (ICML 2026).
- [SkillX](https://github.com/zjunlp/SkillX) - Distills trajectories into a three-level library of planning, functional and atomic skills that transfer to weaker agents and new environments.
- [UpSkill](https://github.com/HKUDS/UpSkill) - Captures agent failures and distills them into validated skills so cheaper models approach stronger ones.
- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) - Anthropic's skill for drafting, evaluating and benchmarking Agent Skills, including a script that optimizes when a skill triggers.
- [Voyager](https://github.com/MineDojo/Voyager) - Lifelong-learning agent that grows a library of executable code skills checked by self-verification and environment feedback.

## Prompt and Program Optimization

*Treat prompts and LM programs as parameters and optimize them against a metric.*

### Frameworks

- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for programming, not prompting, language models, with built-in optimizers for prompts and few-shot demos.
  - [DSRs](https://github.com/krypticmouse/DSRs) - Rust rewrite of DSPy with COPRO and MIPROv2 optimizers.
  - [dspy-go](https://github.com/XiaoConstantine/dspy-go) - Go implementation of DSPy with GEPA, MIPRO, SIMBA, COPRO and BootstrapFewShot optimizers.
  - [DSPy.rb](https://github.com/vicentereig/dspy.rb) - Ruby port of DSPy with MIPROv2 and GEPA optimizer gems.
  - [Imp](https://github.com/deepfates/imp) - Elixir port of DSPy with signatures, modules, agent loops and optimizers.
  - [SideQuestions](https://github.com/cmpnd-ai/dspy-side-questions) - DSPy optimizer that mines traces for informative yes/no side questions and combines their answers with a small regression model.
- [GEPA](https://github.com/gepa-ai/gepa) - Reflective, Pareto-aware evolution of prompts, code and other text components.
  - [skilled-proposer](https://github.com/cmpnd-ai/skilled-proposer) - Drop-in GEPA instruction proposer that diagnoses failures, consults skill files and keeps a proposal journal to avoid overfitting.
- [TextGrad](https://github.com/zou-group/textgrad) - Automatic "differentiation" via text: LLM feedback backpropagated as textual gradients.
- [Trace](https://github.com/microsoft/Trace) - End-to-end generative optimization of AI agents, with prompts, code and parameters as trainable nodes.
- [AdalFlow](https://github.com/SylphAI-Inc/AdalFlow) - Library for building LLM apps and auto-optimizing their prompts and few-shot demos with text-gradient and demo optimizers.
- [Ax](https://github.com/ax-llm/ax) - DSPy-style TypeScript framework that optimizes typed signatures and multi-step flows with GEPA, ACE and few-shot bootstrapping.
- [SAMMO](https://github.com/microsoft/sammo) - Structure-aware, multi-objective optimization of metaprompts, treating prompts as programs and searching over their structure.

### Platform and SDK Optimizers

- [Opik Agent Optimizer](https://github.com/comet-ml/opik/tree/main/sdks/opik_optimizer) - One API over evolutionary, few-shot Bayesian, GEPA and meta-prompt optimizers for agent prompts and MCP tool use.
- [ADK Agent Optimization](https://github.com/google/adk-python/tree/main/src/google/adk/optimization) - Google ADK's `adk optimize`, which rewrites agent instructions from eval-set results with a GEPA-based optimizer.
- [AgentScope Tuner](https://github.com/agentscope-ai/agentscope/tree/v1/src/agentscope/tuner) - Tunes an agent's system prompt or selects its model against a task dataset and judge function.
- [AutoPDL](https://github.com/IBM/prompt-declaration-language/tree/main/src/pdl/optimize) - Successive-halving search over agent prompting patterns (CoT, ReAct, ReWOO), instructions and demos, emitting an editable PDL program.
- [Prompt Learning](https://github.com/Arize-ai/prompt-learning) - Optimizes agent prompts from natural-language evaluator feedback instead of scalar scores, in an agent → evaluator → meta-prompt loop.
- [Nova Prompt Optimizer](https://github.com/aws/nova-prompt-optimizer) - SDK that optimizes prompts for Amazon Nova and other models against your dataset and metric through pluggable adapters.
- [prompt-ops](https://github.com/meta-llama/prompt-ops) - Converts prompts written for other LLMs into Llama-optimized ones, evaluated against your data.
- [Promptomatix](https://github.com/SalesforceAIResearch/promptomatix) - Automatic prompt optimization framework that turns task descriptions into optimized prompts.
- [DSPyground](https://github.com/karthikscale3/dspyground) - Optimizes the system prompt of an AI SDK agent with GEPA, importing its tools and scoring tone, accuracy, efficiency, tool use and guardrails.

### Prompt Optimization Methods

- [SPO](https://github.com/FoundationAgents/MetaGPT/tree/main/examples/spo) - Self-Supervised Prompt Optimization: iterates prompts using pairwise LLM comparison of outputs, without ground truth.
- [PromptWizard](https://github.com/microsoft/PromptWizard) - Task-aware, agent-driven prompt optimization through self-critique and refinement.
- [promptolution](https://github.com/gepromptet/promptolution) - Modular framework implementing and comparing discrete prompt optimizers such as EvoPrompt, OPRO and CAPO.
- [SCOPE](https://github.com/JarvisPei/SCOPE) - Evolves an agent's system prompt online by turning execution traces into guidelines (AAAI 2027).
- [AutoPrompt](https://github.com/Eladlev/AutoPrompt) - Intent-based prompt calibration that refines a prompt on synthetic boundary cases.
- [EvoPrompt](https://github.com/beeevita/EvoPrompt) - Genetic and differential evolution over populations of discrete prompts, with an LLM as the mutation operator (ICLR 2024).
- [PromptAgent](https://github.com/maitrix-org/PromptAgent) - Prompt optimization as strategic planning: Monte Carlo tree search over prompts revised from error feedback (ICLR 2024).
- [OPRO](https://github.com/google-deepmind/opro) - Official code for "Large Language Models as Optimizers".
- [APE](https://github.com/keirp/automatic_prompt_engineer) - Automatic Prompt Engineer: LLM-proposed instructions selected by held-out score (ICLR 2023).

## Tool Optimization

*Rewrite, create and select the tools an agent calls.*

- [DRAFT](https://github.com/quchangle1/DRAFT) - Iteratively rewrites tool documentation from the agent's own trial calls, stopping when the docs converge (ICLR 2025 oral).
- [Play2Prompt](https://github.com/wfangtw/play2prompt) - Lets an agent "play" with each tool to generate usage examples, then optimizes the tool documentation without labeled data (ACL 2025).
- [ToolOptimization](https://github.com/Bingo-W/ToolOptimization) - Jointly optimizes agent instructions and tool descriptions from verbal feedback on tool calls and final answers (ACL 2025).
- [Yunjue Agent](https://github.com/YunjueTech/Yunjue-Agent) - Starts with no tools and creates, refines and reuses them across runs, using execution success as the feedback signal.
- [LLM-ToolMaker](https://github.com/ctlllll/LLM-ToolMaker) - Large Language Models as Tool Makers: a strong model writes and validates reusable tools for a cheaper model to use (ICLR 2024).

## Context and Experience Learning

*Agents that improve by accumulating and curating what they learned at run time.*

### Playbooks and Strategy Memory

- [ACE](https://github.com/ace-agent/ace) - Agentic Context Engineering: evolving playbooks of strategies that grow through generation, reflection and curation.
  - [Agentic Context Engine](https://github.com/kayba-ai/agentic-context-engine) - Packaged implementation of ACE and Dynamic Cheatsheet that adds a persistent reflect-and-curate loop to existing agents.
- [Dynamic Cheatsheet](https://github.com/suzgunmirac/dynamic-cheatsheet) - Test-time learning with a self-curated memory of reusable strategies and code snippets for black-box LLMs.
- [ReasoningBank](https://github.com/google-research/reasoning-bank) - Distills reasoning strategies from both successful and failed trajectories into reusable memory, with memory-aware test-time scaling.
- [Training-Free GRPO](https://github.com/TencentCloudADP/youtu-agent/tree/main/utu/practice) - Runs group rollouts, derives semantic advantages and distills them into an experience library injected into a frozen model's prompt.
- [autocontext](https://github.com/greyhaven-ai/autocontext) - Turns agent runs into distilled playbooks and lessons that are fed back as context in later runs.
- [ACON](https://github.com/microsoft/acon) - Agent Context Optimization: refines natural-language context-compression guidelines from failures, then distills the compressor into smaller models.
- [RSIGames-Play](https://github.com/Coolnextai/RSIGames-Play) - Turns failed game actions into tested conditional rules fed back as hints to the same model across episodes, measured with hints on and off.
- [Reflexion](https://github.com/noahshinn/reflexion) - Verbal reinforcement: agents reflect on failures and store the reflections as episodic memory (NeurIPS 2023).
- [ExpeL](https://github.com/LeapLabTHU/ExpeL) - Agents gather experience across tasks and extract natural-language insights to reuse later (AAAI 2024 oral).

### Procedural and Workflow Memory

- [MemSkill](https://github.com/ViktorAxelsen/MemSkill) - Evolves a bank of memory skills (what to extract, consolidate or forget) from mined hard cases, with a small trained controller composing them while the executor LLM stays frozen (NeurIPS 2026).
- [MemEvolve](https://github.com/bingreeky/MemEvolve) - Meta-evolves both an agent's memory contents and the memory system's architecture, with a codebase for comparing memory designs (ICML 2026).
- [MemP](https://github.com/zjunlp/MemP) - Distills trajectories into step-level procedural memory and keeps updating, correcting and deprecating it (ACL 2026).
- [ReMe](https://github.com/agentscope-ai/ReMe) - Refines procedural and tool-use experience from agent runs, including HoMe, which diagnoses failures and tunes the memory system itself.
- [Agent Workflow Memory](https://github.com/zorazrw/agent-workflow-memory) - Induces reusable workflows from past trajectories and feeds them back to guide future web-navigation tasks.
- [Memento](https://github.com/Memento-Teams/Memento) - Continual learning without fine-tuning: case-based reasoning over a growing bank of past trajectories improves a planner–executor agent.
- [RSIAgent](https://github.com/AetherLabsAI/RSIAgent) - Curriculum, actor and verifier agents explore new digital environments and keep verified procedures and failure lessons as memory.
- [WorldMind](https://github.com/zjunlp/WorldMind) - Extracts causal rules and heuristics from successes and prediction errors into a world-knowledge store that embodied agents refine without gradient updates (EMNLP 2026).
- [Mobile-Agent-E](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-E) - Self-evolving mobile agent that accumulates tips and reusable shortcuts from past tasks.

### Learning from User Feedback

- [Reflexio](https://github.com/ReflexioAI/reflexio) - Turns user corrections, expert answers and successful runs into per-user profiles and shared agent playbooks, with success evaluation.
  - [claude-smart](https://github.com/ReflexioAI/claude-smart) - Reflexio plugin for Claude Code, Codex and OpenCode that learns project and shared skills from session corrections.
- [backpass](https://github.com/kunchenguid/backpass) - Treats AGENTS.md, CLAUDE.md and project skills as trainable weights, mining session transcripts for small, evidence-backed edits.
- [claude-reflect](https://github.com/BayramAnnakov/claude-reflect) - Captures corrections from Claude Code sessions and turns them, after review, into CLAUDE.md or AGENTS.md rules and skills.
- [EvoOntology](https://github.com/ruc-datalab/EvoOntology) - Builds a versioned ontology over a user's data, serves it to data agents through MCP and evolves it from interaction history.
- [LangMem](https://github.com/langchain-ai/langmem) - Extracts and consolidates knowledge from interactions and refines agent prompts from feedback.

## Harness Optimization

*Shape or minimize the scaffolding the model runs inside.*

### Harness Design and Search

- [Freehand](https://github.com/microsoft/FreeHand) - Minimal harness that leaves decisions to the model: a ~200-word runtime description, one bash tool and control over its own context.
- [Harness²](https://github.com/google-research/harness2) - Recursive agent harnessing: a Propose-Probe-Compose step refines harness components per task without ground truth, while an outer harness accumulates lessons.
- [Meta-Harness](https://github.com/stanford-iris-lab/meta-harness) - End-to-end search over task-specific harnesses (what a fixed model stores, retrieves and sees), with reference experiments on Terminal-Bench.
  - [metaharness](https://github.com/SuperagenticAI/metaharness) - Unofficial Python library and CLI running a Meta-Harness-style outer loop over instruction files and scripts around coding agents.
  - [Harness Forge](https://github.com/001TMF/harness-forge) - Claude Code skill reimplementing Meta-Harness's propose, score and Pareto-merge loop over the code around a frozen model.
  - [Hermes Agent Meta-Harness](https://github.com/howdymary/hermes-agent-metaharness) - Meta-Harness outer loop for Hermes Agent that searches candidate harnesses on coding benchmarks.
- [RRSI](https://github.com/google-research/rrsi) - Regularized harness evolution: edit budgets, a critic that screens out benchmark-specific logic and noise-adjusted acceptance keep evolved prompts, tools and control flow general.
- [Agentic Harness Engineering](https://github.com/china-qijizhifeng/agentic-harness-engineering) - Observability-driven evolution of coding-agent harnesses, split into git-tracked components and improved from trace digests.
- [RHO](https://github.com/wbopan/retro-harness) - Retrospective Harness Optimization: improves skills, tools and workflows from an agent's own past trajectories, without labels.
- [PluginRSI](https://github.com/syr-cn/PluginRSI) - Treats a harness as a workflow of atomic plugins, mutating one at a time and recombining winners from a reusable library.
- [TransHarness](https://github.com/hustvl/TransHarness) - Learns trigger-and-guidance policies for coding-agent harnesses from runs, keeping only candidates that pass cross-task replay.
- [HarnessMinusMinus](https://github.com/microsoft/HarnessMinusMinus) - Cuts the tokens a harness spends while keeping task performance, modeling it as an executable decision graph whose nodes are added, removed or rewritten by self-improvement.
- [The Trinity](https://github.com/InfRec-Cardinal/The-Trinity) - Evolves specialized harnesses for multimodal agents along a capability tree, with generated verifiable worlds per capability and a capability-aware harness router.
- [Continual Harness](https://github.com/sethkarten/continual-harness) - Reset-free online adaptation where an LLM refiner rewrites the system prompt, sub-agents, skills and memory mid-episode.
- [Video-RSI](https://github.com/bingjunluo/Video-RSI) - Evolves the executable harness of a video-understanding agent, keeping code revisions from failed cases that pass a cost-aware paired gate.

### Trace- and Eval-Driven Improvement

- [AutoAgent](https://github.com/thirdlayerinc/autoagent) - Autoresearch-style loop where a meta-agent rewrites a single-file harness (prompt, tools, routing) and hill-climbs a benchmark.
- [auto-harness](https://github.com/neosigmaai/auto-harness) - Mines benchmark failures, edits the agent's prompt and tools, and gates each change on a self-maintained regression suite.
- [HALO](https://github.com/context-labs/HALO) - Hierarchical Agent Loop Optimizer: reads production OpenTelemetry traces, reports recurring harness failure modes and has a coding agent apply fixes.
- [cap-evolve](https://github.com/skillberry-ai/cap-evolve) - Improves prompts, tool code, MCP tool surfaces and skills from failed eval traces, accepting edits only past a held-out significance gate.
- [Strands Evals Optimization](https://github.com/strands-agents/evals/tree/main/src/strands_evals/optimization) - `strands-evals optimize` searches an agent's declared tunables (prompts, skills, tool descriptions, numeric settings) against an experiment, validates the winner on held-out cases and returns a diff.
- [HookEvo](https://github.com/HuangShengZeBlueSky/HookEvo) - Evolves coordinated plugins and hook handlers around a frozen tool-using agent, with an improver that patches them from execution traces.
- [EVoDSH](https://github.com/Yanyin-Guo/EVoDSH) - Evolves DeepSeek Harness workflow policies with frozen weights by diagnosing traces, proposing local edits and keeping winners from paired runs.

### Multi-Method Frameworks

- [Beagle](https://github.com/SalesforceAIResearch/Beagle) - Platform for evaluating and evolving agent harnesses at scale, including DarwinX evolution against verifier-backed tasks.
- [agentdescent](https://github.com/ThinkFlowLab/agentdescent) - "Gradient descent where the parameters are agents": parallel, asynchronous evolution of skills, prompts and harnesses, with diffs as gradients.
- [A-Evolve](https://github.com/A-EVO-Lab/a-evolve) - Infrastructure for evolving an agent's harness, skills and prompts against a benchmark with pluggable algorithms, GEPA among them.
- [Hermit](https://github.com/Infini-AI-Lab/hermit) - Trains external harness adapters with an RL-style loop, implementing GEPA, SkillOpt, ACE, Meta-Harness, OPRO and other methods.
- [Gear](https://github.com/rsi-gear/gear) - Modular framework that evolves an agent's harness against your benchmark with pluggable algorithms, with optional model and training-data evolution.
- [Proteus](https://github.com/proteus-evolve/Proteus) - Modular self-improvement framework that optimizes prompts, memory, skills or harness code, with ACE and GEPA recipes.

## Workflow and Agent Design Search

*Search over agent architectures and multi-step workflows automatically.*

- [EvoAgentX](https://github.com/ANative-Lab/EvoAgentX) - Framework for building and automatically evolving multi-agent workflows.
- [AFlow](https://github.com/FoundationAgents/AFlow) - Automated agentic workflow generation using Monte Carlo tree search over code-represented workflows (ICLR 2025 oral).
- [ADAS](https://github.com/ShengranHu/ADAS) - Automated Design of Agentic Systems: a meta agent that programs new agents (ICLR 2025).
- [MaAS](https://github.com/bingreeky/MaAS) - Multi-agent Architecture Search that samples a query-specific multi-agent system from an agentic supernet (ICML 2025 oral).
- [GPTSwarm](https://github.com/metauto-ai/GPTSwarm) - Agents as computational graphs, optimizing both node prompts and edge connectivity (ICML 2024 oral).
- [AgentSquare](https://github.com/tsinghua-fib-lab/AgentSquare) - Searches a modular design space of planning, reasoning, tool-use and memory modules through module evolution and recombination (ICLR 2025).
- [MetaAgent](https://github.com/SaFo-Lab/MetaAgent) - Builds a multi-agent system as a finite state machine from a task description and refines it without external data (ICML 2025).
- [syftr](https://github.com/datarobot/syftr) - Multi-objective Bayesian search over agentic and RAG workflow configurations for Pareto-optimal accuracy against cost and latency.
- [Optimas](https://github.com/snap-stanford/optimas) - Optimizes the prompts, hyperparameters and model choices of a compound AI system through locally aligned rewards that track global performance.
- [AgentDropout](https://github.com/wangzx1219/AgentDropout) - Optimizes multi-agent communication topology by learning which agents and links to drop each round (ACL 2025).
- [ARG-Designer](https://github.com/Shiy-Li/ARG-Designer) - Autoregressively generates a task-specific multi-agent team and communication graph (AAAI 2026 oral).
- [MASPO](https://github.com/wangzx1219/MASPO) - Jointly optimizes the role prompts of a multi-agent system without labels, scoring local, downstream and final-answer effects (ICML 2026).
- [MASPOB](https://github.com/HZ1008/MASPOB) - Sample-efficient prompt optimization for fixed multi-agent workflows using bandits and a graph neural network (ICML 2026 spotlight).
- [OMAC](https://github.com/xiwenchao/OMAC) - Jointly optimizes agent prompts, agent construction and LLM controllers for agent selection and communication (ICML 2026 oral).

## Evaluator Optimization

*Optimize the judge, not just the agent.*

- [EvalOpt](https://github.com/microsoft/EvalOpt) - Evolves evaluators for open-ended tasks from pairwise human preferences, learning what to check and how to score.
- [MLflow Judge Optimizers](https://github.com/mlflow/mlflow/tree/master/mlflow/genai/judges/optimizers) - `align()` optimizers (MemAlign, GEPA, SIMBA) that rewrite an LLM judge's instructions and memory from human-labeled traces.
- [OpenJudge](https://github.com/agentscope-ai/OpenJudge) - Generates scenario-specific rubrics as graders and turns them into reward signals, including rubrics learned from preference data.
- [LLM-Rubric](https://github.com/microsoft/LLM-Rubric) - Calibrates multi-dimensional LLM rubric judgments to individual human annotators (ACL 2024).
- [Autorubric](https://github.com/delip/autorubric) - Rubric-based LLM judges with weighted criteria, ensembles and few-shot calibration, validated against human labels with agreement metrics.
- [AutoMetrics](https://github.com/SALT-NLP/autometrics) - Builds an interpretable evaluator from under 100 human labels by generating and optimizing LLM-judge criteria and combining them by regression (ICLR 2026).
- [AutoLibra](https://github.com/Open-Social-World/autolibra) - Turns open-ended human feedback on agent trajectories into fine-grained judge metrics scored for coverage and redundancy (ICLR 2026).

## Environment Optimization

*Generate the practice environments an agent needs.*

### Tool-Use Environment Synthesis

- [EnvOpt](https://github.com/microsoft/EnvOpt) - Maps a policy's failures, then plans and builds targeted tool-use training environments for them.
- [AutoEnv](https://github.com/FoundationAgents/AutoEnv) - Generates agent environments from text themes by factoring them into dynamics, observations and rewards.
- [EnvScaler](https://github.com/RUC-NLPIR/EnvScaler) - Synthesizes tool-interactive environments as code, with tasks and checkers, at scale.
- [EnvFactory](https://github.com/LARK-AI-Lab/EnvFactory) - Builds stateful, executable tool environments with a verify-and-refine loop, then synthesizes trajectories in them.
- [ASTRA](https://github.com/LianjiaTech/astra) - Synthesizes rule-verifiable tool environments with step-wise process rewards and verified multi-step trajectories.

### Task and Trajectory Synthesis

- [TaskCraft](https://github.com/OPPO-PersonalAI/TaskCraft) - Generates verifiable multi-tool agentic tasks with adjustable difficulty, plus execution trajectories (ICLR 2026).
- [Toucan](https://github.com/TheAgentArk/Toucan) - Synthesizes tool-agent tasks and trajectories from hundreds of real MCP servers.
- [AgentSynth](https://github.com/sunblaze-ucb/AgentSynth) - Generates computer-use tasks and trajectories of adjustable difficulty by chaining generated subtasks (ICLR 2026).

### Coding and Terminal Environments

- [SWE-smith](https://github.com/SWE-bench/SWE-smith) - Builds software-engineering task instances from any Python repo by injecting bugs validated by tests (NeurIPS 2025 D&B spotlight).
- [SWE-Factory](https://github.com/DeepSoftwareAnalytics/swe-factory) - Multi-agent builder that sets up Docker evaluation environments for GitHub issues across languages, with fail-to-pass validation (FSE 2026).
- [SWE-rebench V2](https://github.com/SWE-rebench/SWE-rebench-V2) - Pipeline that builds decontaminated, executable software-engineering tasks in any language.
- [CodeGym](https://github.com/StigLidu/CodeGym) - Turns static coding problems into verifiable multi-turn tool-use environments (ICLR 2026).
- [Endless Terminals](https://github.com/kanishkg/endless-terminals) - Procedurally generates and verifies containerized terminal-use tasks without human annotation.
- [SETA](https://github.com/camel-ai/seta) - Converts diverse sources into verified terminal-agent environments and evolves new ones with controlled difficulty.

### Environment Libraries

- [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) - Library for building multi-turn, tool-using RL environments and evals as reusable modules with rubrics.
- [OpenEnv](https://github.com/openenv/OpenEnv) - Framework for building, deploying and sharing isolated agentic RL environments as containers, with many ready-made environments.
  - [Agent World Model](https://github.com/openenv/OpenEnv/tree/main/envs/agent_world_model_env) - Synthesized, database-backed MCP tool-use environments, merged into OpenEnv from the archived Snowflake repo (ICML 2026).
- [Reasoning Gym](https://github.com/open-thought/reasoning-gym) - Procedurally generated reasoning environments with verifiable rewards and adjustable difficulty for curricula (NeurIPS 2025 spotlight).

## Model Routing and Selection

*Choose the right model for each role or step.*

- [AgentOpt](https://github.com/AgentOptimizer/agentopt) - Finds the best LLM combination for each step of an agent, trading off accuracy, cost and latency.
  - [agentopt-research](https://github.com/AgentOptimizer/agentopt-research) - Code for "Which Model for Which Role? Cost-Efficient Pareto Recommendation for LLM Agentic Workflows".
- [MasRouter](https://github.com/yanweiyue/masrouter) - Learns per-query collaboration mode, role allocation and LLM assignment for multi-agent systems (ACL 2025).
- [BAMAS](https://github.com/chunfenri/BAMAS) - Selects LLMs and collaboration topology for a multi-agent system under a user-set cost budget (AAAI 2026).
- [SkillOrchestra](https://github.com/jiayuww/SkillOrchestra) - Learns skills from execution experience, models each agent's competence and cost per skill, and routes under a cost-performance trade-off (NeurIPS 2026).
- [LLMRouter](https://github.com/ulab-uiuc/LLMRouter) - Library of LLM routing algorithms with shared training, evaluation and serving.
- [RouteLLM](https://github.com/lm-sys/RouteLLM) - Framework for training and serving routers that send each query to a strong or a weak model to cut cost at fixed quality.
- [BEST-Route](https://github.com/microsoft/best-route-llm) - Selects both the model and the number of samples per query to trade quality against cost (ICML 2025).
- [FrugalGPT](https://github.com/stanford-futuredata/FrugalGPT) - LLM cascades that try cheaper models first and stop when a learned scorer accepts the answer.
- [Cascade Routing](https://github.com/eth-sri/cascade-routing) - Unifies routing and cascading into one cost-quality-optimal model selection strategy.
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) - Policy-driven layer that picks or combines models per call from request signals such as intent and reasoning need.
- [Plano](https://github.com/katanemo/plano) - AI-native proxy with a small routing model that sends requests to models based on stated preferences (formerly archgw).
- [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) - Picks a model for each request an agent makes, from the request or recent tool activity, to balance task success, cost and latency.

## Evolutionary and Self-Improving Systems

*Open-ended search where agents or programs rewrite themselves.*

- [Darwin Gödel Machine](https://github.com/jennyzzt/dgm) - Open-ended evolution of self-improving coding agents that rewrite their own code.
- [Huxley-Gödel Machine](https://github.com/metauto-ai/HGM) - Self-improving coding agent that grows a tree of self-modifications, guided by an estimate of each lineage's long-term productivity (ICLR 2026).
- [AgentPilot](https://github.com/HKUDS/AgentPilot) - A small strategy model steers a frontier coding agent's self-improvement, choosing what to try next and allocating the trial budget, with an arena that scores learning ability.
- [HyperAgents](https://github.com/facebookresearch/HyperAgents) - Self-referential agents that edit both their task-solving code and their own self-improvement procedure.
- [Gödel Agent](https://github.com/Arvid-pku/Godel_Agent) - Self-referential framework in which an agent inspects and rewrites its own logic at run time.
- [Self-Improving Coding Agent](https://github.com/MaximeRobeyns/self_improving_coding_agent) - Coding agent that benchmarks itself and edits its own codebase to raise its scores.
- [Live-SWE-agent](https://github.com/OpenAutoCoder/live-swe-agent) - Software engineering agent that writes and revises its own tools at run time, starting from a minimal scaffold.
- [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) - Open-source implementation of AlphaEvolve-style evolutionary code optimization.
- [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) - Sample-efficient evolutionary program search with LLM mutation, novelty rejection and island populations.
- [AntOmniEvo](https://github.com/inclusionAI/AntOmniEvo) - Treats an agent system's skills, prompts, workflow configs and code as tunable files and evolves them concurrently from failure trajectories.
- [Co-RSI](https://github.com/openJiuwen-ai/co-rsi) - Evolves agent prompts, skills, harnesses and repositories under isolated splits and scoped writeback, with GEPA, ACE, OPRO, SkillOpt and other optimizers as YAML recipes.
- [ARSI](https://github.com/ARSI-LAB/ARSI) - Plugin framework that generates, evaluates and iterates candidate harnesses, skills and inference settings with swappable self-improvement strategies.
- [Recurva](https://github.com/LARK-AI-Lab/Recurva) - Nested improvement loops: one layer edits a harness, the next searches for better editing strategies, each scored by held-out gains of the layer below.
- [Dream-RSI](https://github.com/google-research/dream-rsi) - Improves the exploration policy guiding a coding agent's discovery search by rewriting it offline against replayed histories.
- [RSIHub](https://github.com/simple-agent-lab/RSIHub) - File-based evolution of candidate agents against a frozen evaluator within declared mutation boundaries, with full Git lineage.
- [KADATH](https://github.com/i3T4AN/KADATH) - Evolves populations of complete agent frameworks (prompt, code, tools) toward a goal through grading, selection and mutation.
- [CORAL](https://github.com/Human-Agent-Society/CORAL) - Multi-agent evolution where coding agents iterate on a codebase against a grader, sharing notes and skills across islands.

## Measurement and Observability

*You cannot optimize what you do not measure.*

- [DeepEval](https://github.com/confident-ai/deepeval) - LLM evaluation framework with agent and tool-use metrics.
- [Opik](https://github.com/comet-ml/opik) - Tracing, automated evaluation and monitoring for LLM apps and agentic workflows.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source agent observability, evals and prompt management on OpenTelemetry.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) - OpenTelemetry-based tracing, evaluation, datasets and experiments for LLM apps and agents.
- [MLflow](https://github.com/mlflow/mlflow) - AI engineering platform with agent tracing, GenAI evaluation, a prompt registry and prompt optimization.
- [Weave](https://github.com/wandb/weave) - Toolkit for tracing, evaluating and comparing LLM applications and agents.
- [Laminar](https://github.com/lmnr-ai/lmnr) - Self-hostable observability and evaluation platform built for AI agents.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry instrumentations that export LLM and agent traces to any backend.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework for LLM and agent evaluations with tool use, sandboxes and scorers.
- [AgentEvals](https://github.com/langchain-ai/agentevals) - Ready-made evaluators that score agent trajectories against references or with LLM judges.
- [Latitude](https://github.com/latitude-dev/latitude-llm) - Clusters failing traces into issues, has a coding agent fix them and replays fixes against regression datasets built from real failures.
- [Kiln](https://github.com/Kiln-AI/Kiln) - Workbench that generates LLM-judge evals, aligns them to human ratings and optimizes prompts against the same dataset.
- [AgentOps](https://github.com/AgentOps-AI/agentops) - SDK for agent monitoring, cost tracking and benchmarking.

### Benchmarks

*Fixed task suites to score an optimized agent against.*

- [Harbor](https://github.com/harbor-framework/harbor) - Framework for evaluating agents and generating RL rollouts across containerized benchmarks such as Terminal-Bench.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Evaluates coding agents on resolving real GitHub issues.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) - Tool-agent-user interaction benchmark in simulated customer-service domains.
- [BrowserGym](https://github.com/ServiceNow/BrowserGym) - Gym environment that unifies web-agent benchmarks such as WebArena, WorkArena and MiniWoB.
- [OSWorld](https://github.com/xlang-ai/OSWorld) - Open-ended tasks for multimodal agents in real computer environments (NeurIPS 2024).
- [AgentBench](https://github.com/THUDM/AgentBench) - Multi-environment benchmark for evaluating LLMs as agents (ICLR 2024).
- [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) - Community collection of ready-to-run agentic and capability evals for Inspect.
- [rsi-eval](https://github.com/Danielxu0208/rsi_eval) - SDK and CLI that put any self-improvement method behind one `evaluate()` interface across agent benchmarks.
- [SkillsBench](https://github.com/benchflow-ai/skillsbench) - Measures how much Agent Skills help across coding-agent harnesses, comparing no, curated and self-generated skills.
- [VeRO](https://github.com/scaleapi/vero) - Evaluation harness for coding agents acting as agent optimizers, with versioned candidates and budget-limited evaluation (ICML 2026).
- [SkillLens](https://github.com/microsoft/SkillLens) - Framework for studying model-generated skills across the experience → extraction → consumption lifecycle.
- [RewardBench](https://github.com/allenai/reward-bench) - Benchmark and tooling for measuring reward models and LLM judges before you optimize against them.
- [NeoMundi OpenTelemetry integration](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/otel) - Connects OpenTelemetry instrumentation with behavioral measurements for AI applications.

## Agent RL Training

*When you do want to update weights: RL frameworks built for multi-step, tool-using agents.*

- [Agent Lightning](https://github.com/microsoft/agent-lightning) - Trainer that adds RL and prompt optimization to existing agents with almost no code changes.
- [ART](https://github.com/OpenPipe/ART) - Agent Reinforcement Trainer: GRPO training for multi-step agents on real-world tasks.
- [verl](https://github.com/verl-project/verl) - Flexible, efficient RL post-training framework (HybridFlow).
  - [verl-agent](https://github.com/langfengQ/verl-agent) - Extension of verl for long-horizon, multi-turn LLM and VLM agents with GiGPO.
  - [Search-R1](https://github.com/PeterGriffinJin/Search-R1) - Reference implementation for training LLMs to reason and call search engines with RL.
- [rLLM](https://github.com/rllm-org/rllm) - Open-source framework for reinforcement learning of LLMs and agents.
- [SkyRL](https://github.com/skyrl-project/SkyRL) - Modular full-stack RL library for long-horizon, tool-using agents with gym-style environments.
- [AReaL](https://github.com/areal-project/AReaL) - Fully asynchronous RL system that connects existing agent applications to RL training.
- [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) - Asynchronous trainer for agentic RL at scale on Verifiers environments.
- [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) - Ray- and vLLM-based RL framework with PPO, REINFORCE++ and asynchronous multi-turn agent training.
- [slime](https://github.com/THUDM/slime) - Megatron- and SGLang-based RL framework with customizable rollouts for agentic, multi-turn training.
- [ROLL](https://github.com/alibaba/ROLL) - Scalable RL library with dedicated pipelines for multi-turn agent-environment interaction.
- [RAGEN](https://github.com/mll-lab-nu/RAGEN) - Multi-turn agent RL built on StarPO, with diagnostics for reasoning collapse.
- [Agent-R1](https://github.com/AgentR1/Agent-R1) - End-to-end RL framework for training LLM agents that call tools across multiple turns.
- [AgentFlow](https://github.com/lupantech/AgentFlow) - Trains the planner of a modular agent system inside the live loop with Flow-GRPO (ICLR 2026).
- [AgentJet](https://github.com/modelscope/AgentJet) - Agentic RL framework that trains the model behind any agent workflow (OpenAI SDK, AgentScope, LangChain or raw HTTP).
- [AgentRL](https://github.com/THUDM/AgentRL) - Multi-turn, multi-task agentic RL training framework from the GLM team.
- [Agent0](https://github.com/aiming-lab/Agent0) - Self-evolving agents from zero data, co-evolving a curriculum agent and an executor through tool-integrated RL.
- [WHALE](https://github.com/krafton-ai/WHALE) - Alternates rejection-sampling fine-tuning of the model with Meta-Harness search over its harness, so weights and harness improve together.

## Related Lists

Paper lists and neighbouring topics:

- [Awesome-Self-Evolving-Agents (ANative-Lab)](https://github.com/ANative-Lab/Awesome-Self-Evolving-Agents) - Survey of self-evolving agents.
- [Awesome-Self-Evolving-Agents (XMUDeepLIT)](https://github.com/XMUDeepLIT/Awesome-Self-Evolving-Agents) - Surveys, papers, benchmarks and projects.
- [Awesome-Self-Improving-Agents](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents) - Self-improvement in foundation-model-based agents.
- [Awesome-LLM-Agent-Optimization-Papers](https://github.com/YoungDubbyDu/Awesome-LLM-Agent-Optimization-Papers) - Reading list for "A Survey on the Optimization of LLM-based Agents".
- [awesome-agentic-workflow-optimization](https://github.com/IBM/awesome-agentic-workflow-optimization) - Survey of workflow optimization for LLM agents.
- [awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering) - Tools and patterns for agent harnesses.
- [awesome-rsi](https://github.com/lobehub/awesome-rsi) - Recursive self-improvement papers and projects for agents.
- [Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) - Context engineering survey and resources.
- [Agent-Memory-Paper-List](https://github.com/Shichun-Liu/Agent-Memory-Paper-List) - Paper list for "Memory in the Age of AI Agents: A Survey".
- [Awesome-AI-Memory](https://github.com/IAAR-Shanghai/Awesome-AI-Memory) - Knowledge base on memory for LLMs and agents.
- [claude-code-skills](https://github.com/VoltAgent/claude-code-skills) - Directory of agent skills from official teams and the community.
- [Awesome-LLM-as-a-judge](https://github.com/llm-as-a-judge/Awesome-LLM-as-a-judge) - Papers on LLM-as-a-judge methods and evaluation.
- [Awesome-Routing-LLMs](https://github.com/MilkThink-Lab/Awesome-Routing-LLMs) - Papers on routing queries across LLMs.
- [Awesome-Agent-RL](https://github.com/0russwest0/Awesome-Agent-RL) - Reinforcement learning for agents.
- [Awesome-AgenticLLM-RL-Papers](https://github.com/HHHHHejia/Awesome-AgenticLLM-RL-Papers) - Paper list for the agentic RL for LLMs survey.
- [AgentsMeetRL](https://github.com/thinkwee/AgentsMeetRL) - Open-source agentic RL projects compared by environment, reward and algorithm.
- [Awesome-RL-for-LRMs](https://github.com/TsinghuaC3I/Awesome-RL-for-LRMs) - Reading list for "A Survey of Reinforcement Learning for Large Reasoning Models".

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
