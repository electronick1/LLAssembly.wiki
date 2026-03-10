Anthropic’s recent work on ["Programmatic tool calling"](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) drew a lot of attention to the LLMs tools orchestration problem.

The idea is compelling. Instead of asking the model for sequence of tools or decide step by step what to do next making roundtrips to the model, you let it generate a small program that describes the logic up front. That program can express branches, loops, retries, and intermediate processing.

**Anthropic chose Python as the language for that orchestration layer**. That choice makes sense at first glance. Python is familiar, expressive, and good at representing control flow. But once you let a model generate Python and then execute it, a second problem appears: how to run LLM generated python code for tools orchestration safely while avoiding unnecessary complexity.

Tool orchestration is often a fairly narrow task. Most of the time, you need conditions, loops, simple transformations, and a way to pass values between steps. Python can certainly do that, but it can also do far more. That extra expressive power comes with a cost. The runtime becomes harder to constrain, harder to inspect, and harder to trust. As a result, the system around the orchestrator becomes more complex as well.

**Anthropic proposed running the generated code in a container and bridging execution between the orchestrator and the actual tool layer**. Containers are nice, but they are not really designed to be a perfect security boundary for untrusted code. When we consider network access (with potential DNS tunneling), runtime pausing, and external tool coordination - proposed solution starts looking much more complex to support.

People began looking for solutions.

One way is to harder containers with something like [gVisor](https://gvisor.dev) - a secure layer of isolation between running applications and the host operating system. **Another way is to consider VMs**. VMs are great, but VM startup can be painful. There are some solutions like Firecracker, but still this can be a noticeble overhead for tools orchestration problem. Both solutions still require a network between the orchestrator and the actual tool layer.

Pydantic team decided to preserve the convenience of Python while restricting execution more tightly, [**by emulating Python in Rust**](https://github.com/pydantic/monty). This can work, but you need to implement all python core parts, builtin modules (like regexp) and keep them up to date, as well as handle python and libraries versioning that could be different between different LLM models.

Those are all valid directions, and each solves part of the problem. But they also suggest something deeper: maybe the real issue is not how to safely run Python, but whether Python is the right abstraction in the first place.

Recently [a new post appeared on the HackerNews](https://news.ycombinator.com/item?id=47312728). A new language called Mog promised to solve that problem and be the one that LLMs are speaking and which is safe to execute. But new languages face a practical problem. Models are good at generating code that already have a large corpus of examples, documentation, and training data behind them. A brand new language may be good at solving tool calls problem, but it is hard for LLMs to **produce reliably until it becomes widely used**. And it is hard for it to become widely used until models can already produce it well. 

LLAssembly propose yet another solution - What if Assembly?

That may sound unusual at first, but the idea is surprisingly practical. Tool orchestration does not usually need classes, imports, or advanced libraries. It mostly needs explicit control flow. It needs to move data around, check conditions, repeat steps, and decide what happens next. Assembly-like code is good at exactly that. It is small, direct, and easy to interpret. More importantly, it can be emulated with a very small runtime, which means the trusted execution surface can be much smaller too.

**An assembly-like  language offers a middle ground. Assembly is known for LLMs, It is expressive enough to describe orchestration logic, but limited enough that execution remains understandable and easier to control.**

It may turn out that this is not the only good solution, and probably not the final one. But it does highlight an important point: when we ask LLMs to orchestrate tools, we may not need a rich language runtime at all. We may just need a format that is structured enough to express control flow and simple enough to execute safely.
That is the direction LLAssembly is exploring.

Check out LLAssembly project and try yet another way of solving tool orchestration problem.