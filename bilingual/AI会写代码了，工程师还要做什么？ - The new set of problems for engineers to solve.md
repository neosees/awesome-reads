# AI会写代码了，工程师还要做什么？

## The new set of problems for engineers to solve

翻译：Neo，微信：neoafterai

> A lot of software engineers are going through what can only be described as an identity crisis. The job has changed a lot. Some are depressed, others are having the time of their lives. There's a really specific thing I see happening that makes me really excited for what engineering looks like over the next, call it a year or two - AI just isn't going to be able to create the incredible outcomes it's capable of creating unless software engineers solve problems to make it possible. This is existential, which is honestly a lot of fun, so it's a pretty incredible time to be a software engineer.

许多软件工程师正在经历一场只能用身份危机来形容的困境。这份工作已经发生了很大变化。有些人感到沮丧，另一些人则正享受着人生中最美好的时光。我看到一件非常具体的事情正在发生，它让我对未来一两年软件工程的发展感到非常兴奋——除非软件工程师解决一系列问题、创造必要条件，否则 AI 根本无法实现它本有能力创造的惊人成果。这关乎软件工程师的存在意义，而说实话，这非常有意思，所以现在成为一名软件工程师，是一件相当了不起的事。

> Multiagent systems are creating these problems

多智能体系统正在带来这些问题

> Agents started out as basic, human in the loop chats. Then models got better at running for longer on harder problems, and agentic systems started moving to the cloud. While that was happening, models have started to get better at working together, and people have built basic multiagent systems. Like an orchestrator that spawns some subagents for a given task, or giving agents jobs other than executing to improve outcomes, like grading or advising or dreaming.

智能体最初只是简单的、有人参与的对话。后来，模型越来越擅长长时间运行并解决更困难的问题，智能体系统也开始向云端迁移。与此同时，模型之间的协作能力开始提升，人们也构建了基础的多智能体系统。比如，由一个协调者针对某项任务派生出若干子智能体；或者让智能体承担执行以外的工作，例如评分、提供建议或畅想，以改善结果。

> Now, some folks are starting to build truly amazing multiagent systems to tackle the world's hardest and most important problems, like serious research, discovery, and hardware design. Picture thousands of agents, persistently working towards these outcomes. This comes with a new set of software engineering problems that we're already seeing crop up.

现在，一些人正开始构建真正令人惊叹的多智能体系统，来应对世界上最困难、最重要的问题，例如严肃的科研、发现和硬件设计。想象一下，成千上万个智能体持续不断地为实现这些目标而工作。这带来了一系列新的软件工程问题，我们已经看到其中一些开始出现。

> Infrastructure needs to evolve to handle burstier workloads. We need proper authentication and authorization to identify agents, let them work together, enable them to take the actions they should, and prevent them from taking the actions they shouldn't. Security and proper isolation are critical for untrusted code and content. And we've gotta have monitoring and the ability to stop a system in its tracks when it's veering into the wrong territory.

基础设施需要演进，以应对突发性更强的工作负载。我们需要完善的身份验证和授权机制，来识别智能体、让它们相互协作、使它们能够执行应该执行的操作，并阻止它们执行不该执行的操作。对于不可信的代码和内容，安全性和适当的隔离至关重要。我们还必须具备监控能力，并能在系统偏离正确方向时立即将其叫停。

> Models will keep getting better, and these types of multiagent systems will become really powerful. But software engineers have to solve all these problems if we're going to actually unlock that power and enable the world to trust it to create good outcomes like cured diseases rather than bad outcomes.

模型会不断变得更强，这类多智能体系统也会变得非常强大。但如果我们想真正释放这种力量，让世界能够信任它，并用它创造治愈疾病这样的好结果，而不是造成坏结果，软件工程师就必须解决所有这些问题。

> The problems

这些问题

> Infrastructure needs to evolve

基础设施需要演进

> The software industry has been building on Kubernetes, which was designed for stateless, replicated apps or stable numbered sets of stateful pods. Agents are totally different. They're essentially isolated, stateful, single-instance workloads. They can go idle for arbitrary amounts of time between bits of work, and they spend a lot of time waiting on tools, model inference, other agents, or human input. Some workloads need fast startup times, others need to avoid wasting compute, and others need crazy scale. Amazing engineers are pushing hard on this problem space - like AI infra companies building new filesystems and sandboxing offerings, and the Google team building Agent Substrate as a new runtime. There's a ton left to figure out.

软件行业一直在基于 Kubernetes 构建系统，而它是为无状态的、可复制的应用，或具有稳定编号的有状态 Pod 集合设计的。智能体则完全不同。它们本质上是相互隔离、有状态、单实例的工作负载。它们在各项工作之间可能会闲置任意长的时间，而且会花大量时间等待工具、模型推理、其他智能体或人类输入。有些工作负载需要快速启动，有些需要避免浪费计算资源，还有些需要极其庞大的规模。优秀的工程师们正在全力攻克这一领域的问题——例如，AI 基础设施公司正在构建新的文件系统和沙箱产品，Google 团队则正在将 Agent Substrate 打造为一种新的运行时。还有大量问题有待弄清。

> Identity and access

身份与访问

> There are problems to solve in agent authentication - identifying an agent that took an action. This area has the benefit of the building blocks that have been built and hardened from the microservices world, like workload identity with short-lived certs rather than static keys, and folks are beginning to apply these concepts to agents.

智能体身份验证方面存在一些有待解决的问题——例如，如何识别执行了某项操作的智能体。这个领域的优势在于，可以利用微服务领域已经构建并经过安全加固的基础组件，比如使用短期证书而非静态密钥的工作负载身份机制，人们也开始将这些概念应用于智能体。

> Agent authorization as a problem space is much more wide open - what do you allow an agent to do? Many agents work on behalf of a human, and use that human's identity and credentials to access various systems and take actions. There's already a problem in there, which is identifying that it was the agent and not the actual human who took an action. But there are deeper problems in this on-behalf-of (OBO) setup, like consent. If multiagent systems are working for weeks, how does the human meaningfully approve what their agent can do? Agentic platform features like auto approval for tool calls helps, but there's deeper permissioning needed to get this right at high scale. And then we have agents working with their own identity, which is even less solved, and how we apply that to agents working together - how does an agent trust another agent that asked it for something?

智能体授权这一问题领域则有更大的探索空间——你允许智能体做什么？许多智能体代表人类工作，并使用该人的身份和凭证访问各种系统、执行操作。这里已经存在一个问题：如何识别出执行操作的是智能体，而不是真人。但在这种代行（on-behalf-of，OBO）模式下，还有更深层的问题，比如同意。如果多智能体系统要工作数周，人类如何切实地批准其智能体可以做什么？智能体平台中工具调用自动批准之类的功能有所帮助，但要在大规模场景下把这件事做好，还需要更深入的权限控制。接下来还有使用自身身份工作的智能体，这方面的问题解决得更少；以及如何将这种身份机制应用于智能体之间的协作——一个智能体如何信任向它提出请求的另一个智能体？

> Security and isolation

安全与隔离

> Over the past few months and especially in the past couple weeks, we've seen vulnerabilities surfacing faster than the industry can patch them, much of it in critical core software that many systems rely on. Now think about thousands of persistent agents running on top of that core software, writing untrusted code and reading untrusted content. Those unpatched vulns get a lot more dangerous in that world, and one of the most important things for software engineers to do is get creative about how to harden that software - kernels, browsers, runtimes, and common libraries.

在过去几个月里，尤其是在最近几周，我们看到漏洞出现的速度超过了行业修补它们的速度，其中许多漏洞存在于大量系统所依赖的关键核心软件中。现在想象一下，成千上万个持续运行的智能体建立在这些核心软件之上，编写不可信的代码、读取不可信的内容。在这样的环境中，那些尚未修补的漏洞会危险得多，而软件工程师最重要的任务之一，就是创造性地寻找加固这些软件的方法——包括内核、浏览器、运行时和常用库。

> Multiagent systems add another twist. A compromised agent could pass injected instructions to other agents it's working with, and those instructions could end up in memory for future agents to accidentally trust. Blast radius gets real - how much of the multiagent system is at risk when that first agent got compromised? Isolation becomes important in that world - agents should use strongly isolated sandboxed execution environments to take actions. I wrote a bit about that here.

多智能体系统又带来了另一层复杂性。一个被攻陷的智能体可能会将注入的指令传递给与其协作的其他智能体，而这些指令最终可能进入记忆，导致未来的智能体无意中信任它们。影响范围会成为一个切实的问题——当第一个智能体被攻陷时，多智能体系统有多大一部分会面临风险？在这样的环境中，隔离变得十分重要——智能体应该使用强隔离的沙箱执行环境来执行操作。我在这里稍微讨论过这个话题。

> Monitoring and halting

监控与停止

> Lastly, we need the tools to make sure these multiagent systems are working in a positive direction, and that we catch them and cut them off if they're not. We need OTel tracing across agents, and to ensure that an agent can never modify its own trace or another agent's trace. We need kill switches that monitoring can trigger, that truly stop the whole system at once and cut off its creds. Really the hard part is how to know when the system is going in the wrong direction. Well-intentioned persistence to solve a problem can look a lot like maliciousness - repeated attempts to reach a domain that isn't on its allowlist, for example.

最后，我们需要工具来确保这些多智能体系统朝着积极的方向运作；如果它们没有，我们要能及时发现并切断它们。我们需要跨智能体的 OTel 链路追踪，并确保任何智能体都无法修改自己或其他智能体的追踪记录。我们需要能够由监控系统触发的紧急停止开关，真正做到同时停止整个系统并切断其凭证。真正困难的部分在于，如何知道系统正在朝错误的方向发展。出于善意、为解决问题而持续尝试的行为，可能看起来很像恶意行为——例如，反复尝试访问一个不在其允许名单上的域名。

> Software engineers should be excited

软件工程师应该感到兴奋

> This is for the engineers feeling an identity crisis because they think their knowledge and skills won't be important - you and your skills can be the difference in whether or not these problems get tackled and multiagent systems can solve the world's hardest problems. You can and should go deep in these domains, learn new things, and form opinions. So much of this problem space is wide open for new solutions. It's an incredibly exciting time to put your skills to work.

这段话是写给那些因为觉得自己的知识和技能不再重要而产生身份危机的工程师的——你和你的技能可能决定这些问题能否得到解决，以及多智能体系统能否解决世界上最困难的问题。你能够而且应该深入钻研这些领域，学习新知识，形成自己的见解。这一问题领域的许多方面都为新解决方案留下了广阔空间。现在正是发挥你技能的绝佳时刻，令人无比兴奋。

---

Katelyn Lesse · 2026-10-25 · [英文原文](<https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve>)

中文为 AI 辅助翻译，尚未完成人工校对，请以英文原文为准。
