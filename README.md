# Patrick Pan

**MS in Financial Engineering · UIUC** &nbsp; / &nbsp; Computer Science · NYU Shanghai &nbsp; / &nbsp; [lp29@illinois.edu](mailto:lp29@illinois.edu)

## Towards Self-Improving Decentralized LLM Swarms with Latent Reasoning and Cross-Model Communication

Can a swarm of language models learn to work together without a central coordinator, even when its members reason and communicate without words?

<img src="./research.svg" width="100%" alt="Three research directions — coordinate as a swarm, reason in latent space, and communicate across models" />

### 01 &nbsp; Swarm self-organization

When several tasks depend on one another, each agent has to decide what to tackle next. We use reinforcement learning to study how agents learn to divide the work from local information alone. As the swarm grows, we measure how much of the overall task graph they complete together.

### 02 &nbsp; Recursive self-improvement for latent reasoning

Can a language model improve the way it thinks without writing out intermediate steps? We study how models learn to refine their internal representations, when they decide to stop, and whether the reasoning skills they develop transfer to unfamiliar tasks.

### 03 &nbsp; Helios · Cross-model latent communication

Different models can represent the same idea in different ways. In **Plato’s Key**, we study whether one model can use another’s internal representations directly. In controlled classification experiments, recipient models have used these representations to make predictions. The next question is whether this works during collaboration.

> **Next experiment**  
> Bring the three projects together and compare swarms that exchange text with swarms that share internal representations. As the swarm grows, can agents complete more interdependent tasks while exchanging less information?

<details>
<summary><strong>中文简介 · 去中心化大模型集群的自我改进</strong></summary>

我在 UIUC 攻读金融工程硕士，本科就读于上海纽约大学计算机科学专业。我关注一个问题：如果没有中央调度，智能体能否在潜空间中推理、彼此通信，并在协作中持续改进？

**01　集群自组织**  
面对一组有先后依赖关系的任务，每个智能体只能看到局部信息。我们用强化学习研究它们如何自主分工，并观察集群扩大后，整体任务完成率如何变化。

**02　潜空间推理与递归自我改进**  
我们研究模型能否在不写出中间步骤的情况下，学会反复改进内部表征、自主判断何时停止推理，并把学到的能力迁移到陌生任务上。

**03　Helios · 跨模型潜空间通信**  
不同模型表达同一个概念的方式可能不同。通过 Plato’s Key，我们在受控分类实验中观察到，接收模型可以直接利用另一模型的内部表征做出预测。接下来要验证的是，这种能力能否用于多智能体协作。

**下一步**　把三个独立项目结合起来，比较文本通信与潜空间通信。随着集群规模扩大，智能体能否用更少的通信量完成更多相互依赖的任务？

</details>

---

**Other work** &nbsp; [Syngrad](https://github.com/PatrickEleeve/Syngrad) · Verifiable distributed computing &nbsp; / &nbsp; [MAPEval](https://github.com/PatrickEleeve/mapeval) · Trading simulation

<details>
<summary>GitHub activity</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=PatrickEleeve&theme=dark&hide_border=true&background=0D1117&ring=3A9BC9&fire=3A9BC9&currStreakLabel=3A9BC9" />
    <img src="https://streak-stats.demolab.com?user=PatrickEleeve&hide_border=true&ring=2c5364&fire=2c5364&currStreakLabel=2c5364" alt="GitHub streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PatrickEleeve/PatrickEleeve/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/PatrickEleeve/PatrickEleeve/output/github-snake.svg" alt="Contribution snake" />
  </picture>
</p>

</details>
