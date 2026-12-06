# Awesome AgentOpt [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools that **optimize AI agents without (or before) touching model weights**: skills, prompts, harnesses, evaluators, environments, model routing and workflows.

Agent optimization (AgentOpt) treats everything *around* a frozen model as trainable: the skills it loads, the prompts and context it sees, the harness it runs in, the evaluator that scores it, the environments it practices in, and which model handles which step. This list collects the **runnable** projects for doing that. For paper reading lists, see [Related Lists](#related-lists).

Projects tagged with [`agentopt`](https://github.com/topics/agentopt) on GitHub are tracked here.

## Contents

- [Skill Optimization](#skill-optimization)
- [Prompt and Program Optimization](#prompt-and-program-optimization)
- [Context and Experience Learning](#context-and-experience-learning)
- [Harness Optimization](#harness-optimization)
- [Workflow and Agent Design Search](#workflow-and-agent-design-search)
- [Evaluator Optimization](#evaluator-optimization)
- [Environment Optimization](#environment-optimization)
- [Model Routing and Selection](#model-routing-and-selection)
- [Evolutionary and Self-Improving Systems](#evolutionary-and-self-improving-systems)
- [Agent RL Training](#agent-rl-training)
- [Measurement and Observability](#measurement-and-observability)
- [Related Lists](#related-lists)

## Skill Optimization

*Learn, refine and validate reusable natural-language skills for frozen agents.*

- [SkillOpt](https://github.com/microsoft/SkillOpt) - Text-space optimizer that trains reusable skills for frozen LLM agents through trajectory-driven edits and validation-gated updates.
- [Resource2Skill](https://github.com/microsoft/Resource2Skill) - Distills human-created multimodal resources into executable skills that agents can browse, compose and run.
- [SkillLens](https://github.com/microsoft/SkillLens) - Framework for studying model-generated skills across the experience → extraction → consumption lifecycle.
- [darwin-skill](https://github.com/alchaincyf/darwin-skill) - Autoresearch-style loop for Claude Code skills: evaluate, improve, test, then keep or revert.

## Prompt and Program Optimization

*Treat prompts and LM programs as parameters and optimize them against a metric.*

- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for programming, not prompting, language models, with built-in optimizers for prompts and few-shot demos.
- [GEPA](https://github.com/gepa-ai/gepa) - Reflective, Pareto-aware evolution of prompts, code and other text components.
- [TextGrad](https://github.com/zou-group/textgrad) - Automatic "differentiation" via text: LLM feedback backpropagated as textual gradients.
- [Trace](https://github.com/microsoft/Trace) - End-to-end generative optimization of AI agents, with prompts, code and parameters as trainable nodes.
- [PromptWizard](https://github.com/microsoft/PromptWizard) - Task-aware, agent-driven prompt optimization through self-critique and refinement.
- [Promptomatix](https://github.com/SalesforceAIResearch/promptomatix) - Automatic prompt optimization framework that turns task descriptions into optimized prompts.
- [OPRO](https://github.com/google-deepmind/opro) - Official code for "Large Language Models as Optimizers".

## Context and Experience Learning

*Agents that improve by accumulating and curating what they learned at run time.*

- [ACE](https://github.com/ace-agent/ace) - Agentic Context Engineering: evolving playbooks of strategies that grow through generation, reflection and curation.
- [Agentic Context Engine](https://github.com/kayba-ai/agentic-context-engine) - Library that lets agents learn from their own execution experience.

## Harness Optimization

*Shape or minimize the scaffolding the model runs inside.*

- [FreeHand](https://github.com/microsoft/FreeHand) - Minimal harness that leaves decisions to the model: a ~200-word prompt, one bash tool and a self-edited context.
- [agentdescent](https://github.com/ThinkFlowLab/agentdescent) - "Gradient descent where the parameters are agents": parallel, asynchronous evolution of skills, prompts and harnesses, with diffs as gradients.

## Workflow and Agent Design Search

*Search over agent architectures and multi-step workflows automatically.*

- [AFlow](https://github.com/FoundationAgents/AFlow) - Automated agentic workflow generation using Monte Carlo tree search over code-represented workflows (ICLR 2025 oral).
- [ADAS](https://github.com/ShengranHu/ADAS) - Automated Design of Agentic Systems: a meta agent that programs new agents (ICLR 2025).
- [EvoAgentX](https://github.com/ANative-Lab/EvoAgentX) - Framework for building and automatically evolving multi-agent workflows.

## Evaluator Optimization

*Optimize the judge, not just the agent.*

- [EvalOpt](https://github.com/microsoft/EvalOpt) - Evolves evaluators for open-ended tasks from pairwise human preferences, learning what to check and how to score.

## Environment Optimization

*Generate the practice environments an agent needs.*

- [EnvOpt](https://github.com/microsoft/EnvOpt) - Maps a policy's failures, then plans and builds targeted tool-use training environments for them.

## Model Routing and Selection

*Choose the right model for each role or step.*

- [AgentOpt](https://github.com/AgentOptimizer/agentopt) - Finds the best LLM combination for each step of an agent, trading off accuracy, cost and latency.
  - [agentopt-research](https://github.com/AgentOptimizer/agentopt-research) - Code for "Which Model for Which Role? Cost-Efficient Pareto Recommendation for LLM Agentic Workflows".

## Evolutionary and Self-Improving Systems

*Open-ended search where agents or programs rewrite themselves.*

- [Darwin Gödel Machine](https://github.com/jennyzzt/dgm) - Open-ended evolution of self-improving coding agents that rewrite their own code.
- [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) - Open-source implementation of AlphaEvolve-style evolutionary code optimization.

## Agent RL Training

*When you do want to update weights: RL frameworks built for multi-step agents.*

- [Agent Lightning](https://github.com/microsoft/agent-lightning) - Trainer that adds RL and prompt optimization to existing agents with almost no code changes.
- [ART](https://github.com/OpenPipe/ART) - Agent Reinforcement Trainer: GRPO training for multi-step agents on real-world tasks.
- [verl](https://github.com/verl-project/verl) - Flexible, efficient RL post-training framework (HybridFlow).
- [rLLM](https://github.com/rllm-org/rllm) - Open-source framework for reinforcement learning of LLMs and agents.

## Measurement and Observability

*You cannot optimize what you do not measure.*

- [DeepEval](https://github.com/confident-ai/deepeval) - LLM evaluation framework with agent and tool-use metrics.
- [Opik](https://github.com/comet-ml/opik) - Tracing, automated evaluation and monitoring for LLM apps and agentic workflows.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source agent observability, evals and prompt management on OpenTelemetry.
- [AgentOps](https://github.com/AgentOps-AI/agentops) - SDK for agent monitoring, cost tracking and benchmarking.

## Related Lists

Paper lists and neighbouring topics:

- [Awesome-Self-Evolving-Agents (ANative-Lab)](https://github.com/ANative-Lab/Awesome-Self-Evolving-Agents) - Survey of self-evolving agents.
- [Awesome-Self-Evolving-Agents (XMUDeepLIT)](https://github.com/XMUDeepLIT/Awesome-Self-Evolving-Agents) - Surveys, papers, benchmarks and projects.
- [Awesome-Self-Improving-Agents](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents) - Self-improvement in foundation-model-based agents.
- [Awesome-LLM-Agent-Optimization-Papers](https://github.com/YoungDubbyDu/Awesome-LLM-Agent-Optimization-Papers) - Reading list for "A Survey on the Optimization of LLM-based Agents".
- [awesome-agentic-workflow-optimization](https://github.com/IBM/awesome-agentic-workflow-optimization) - Survey of workflow optimization for LLM agents.
- [awesome-prompt-optimization](https://github.com/malteos/awesome-prompt-optimization) - Manual and automatic prompt optimization.
- [awesome-harness-engineering](https://github.com/ai-boost/awesome-harness-engineering) - Tools and patterns for agent harnesses.
- [Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) - Context engineering survey and resources.
- [Awesome-Agent-RL](https://github.com/0russwest0/Awesome-Agent-RL) - Reinforcement learning for agents.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
