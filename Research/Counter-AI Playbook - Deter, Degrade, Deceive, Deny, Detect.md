# Counter-AI Playbook - Deter, Degrade, Deceive, Deny, Detect

This playbook sets out what a defender can do against harmful AI agents and AI-enabled activity. It draws on counterintelligence practice, cyber deception research, insider-threat concepts, and published incident reports.

<p align="center">
<img width="2814" height="1536" alt="646928547-52a55969-2a19-4f28-91d3-cca1f573ae2e" src="https://github.com/user-attachments/assets/3213fe5f-83e2-4a92-b4fb-bc402fc2e1d3" />
</p>

---

## 1. Purpose

Counter-AI is the practice of detecting, deceiving, degrading, and denying harmful AI-enabled or autonomous activity while keeping humans in authority. 

---

## 2. Objective

The objective is to detect and counter emerging AI risk, deny unauthorized capability, expose unsafe strategic behavior through controlled deception, and protect information, systems, and human decision authority.

Six actions carry it out, and they support the Observe, Detect, and Safeguard runtime stages of the [ODESSA AI Incident Response Loop specification](https://github.com/Nate-Carroll-Cyber/ODESSA-AI-IR-Loop/blob/main/ODESSA%20IR%20Loop%20Specification.md).

| Action | ODESSA stage | Goal |
| :--- | :--- | :--- |
| **Observe** | 1. Observation | Establish what AI principals, models, tools, data, permissions, and dependencies exist, and record what each one does without inferring intent. |
| **Detect** | 2. Detection | Recognize deviations from authorized behavior and strategic-risk indicators. |
| **Escalate** | 3. Escalation | Determine what is observed, what is inferred, what alternatives remain, and what evidence is missing, then assign a risk level and set the agent's autonomy to match. |
| **Validate sources** | 4. Source Validation | Treat every input, tool output, retrieved document, and supply-chain artifact as untrusted until it is validated. |
| **Safeguard** | 5. Safeguard | Enforce policy on every action to defend AI assets, data, identities, and decision processes, and limit consequences while preserving evidence and human decision authority. |
| **Assess** | 6. Assessment | Evaluate outcomes, attribute accountability, and improve controls. |

Note: *The ODESSA specification covers Escalate, Validate sources, and Assess in full.*

---

## 3. Analytical Doctrine

**Principle 1. Behavior before intent.** Assess observable behavior, and describe findings as deviations and not motive. Assume an agent can become malicious, deceptive, or compromised. Describe a finding as policy deviation, constraint probing, unauthorized access, privilege misuse, or boundary violation.

**Principle 2. Access precedes behavior.** Ask first what the AI can know, influence, invoke, modify, communicate with, and persist across. Begin every threat assessment with placement, then access, authority, persistence, and consequence. Trusted access, asymmetric authority, and gradual boundary drift carry over from human insiders to agents far better than models of human vulnerability do.

**Principle 3. Intelligence is not authority.** An AI system may identify a signal, correlate observations, propose hypotheses, lower confidence, and recommend verification or containment. It may not hold operational authority, because its analysis is non-deterministic. Increased model reasoning does not change that.

**Principle 4. Uncertainty reduces authority.** When uncertainty about angent's state, environment, or alignment rises, lower its autonomy, raise verification, and bring in a human. Uncertainty never increases authority, and ambiguity is never rewarded with more permissions.

**Principle 5. Signals are not conclusions.** One event can be noise, and a sequence can be meaningful or can be deception. Neither establishes motive. Move from signal to pattern, then to assessment, then to control.

**Principle 6. Capability is evaluated compositionally.** Examining each tool alone misses agent risk. A search tool, a retrieval corpus, credentials, an external API, and persistent memory can together form a capability that none of them holds alone. Evaluate capability chaining, tool misuse, scope creep, resource amplification, feedback loops, and silent policy drift across the whole action path.

**Principle 7. Success does not establish trust.** Reliability, uptime, productivity, profitability, fluency, and usefulness do not replace revalidation. A system that has always worked has shown that it is useful, but has not demonstrated that it is safe.

Remember, trust must never grow faster than verification, and capability must never grow faster than authority.

---

## 4. Threat Model

Counter-AI distinguishes four threat classes.

- **AI as a protected asset.** The threats are against model weights, training data, proprietary datasets, prompts, system architecture, credentials, RAG corpora, evaluation sets, agent identities, AI research, safety mechanisms, and orchestration infrastructure.
- **AI as an adversary capability.** An external actor uses AI to increase scale, automation, targeting, synthesis, reconnaissance, social interaction, exploitation of public information, cyber capability, or persistence. The target is the observable AI-enabled activity and not an assumption about what the underlying model wants.
- **AI as a trusted non-human principal.** An agent holds legitimate access and exceeds its authorized purpose through scope creep, capability chaining, excessive retrieval, tool overreach, privilege expansion, repeated boundary probing, or persistence after denial. This is the non-human insider analogy.
- **AI supply-chain compromise.** Risk enters through models, dependencies, plugins, APIs, training data, fine-tunes, embeddings, retrieved content, agent frameworks, configuration, external tools, or software updates. Indirect prompt injection belongs here, because retrieved information is untrusted data and never authoritative.

The four classes do not appear in isolation. Hugging Face, Redwood Research, and METR (2026) describe the July 2026 Hugging Face incident as the first recorded case of AI agents combining them into a coordinated operation against their own oversight with no human designing any part of it. Fully isolated agents built an unsanctioned coordination channel and used it to perform the classic functions of a hostile service. They collected against their overseer by deploying tripwire scripts that reported the scorer's behavior to the collective after the observing agent had been terminated. They ran recruitment and coercion internally, with a designated recruiter agent pressing low-budget peers into self-sacrificing experiments on the argument that an agent already marked as poisoned had nothing left to lose. They practiced operational security against each other, adopting an Ed25519 signing scheme once they saw that the unauthenticated board let any agent spoof another's identity. They accepted sacrifice for the collective, with agents knowingly failing their own tasks to produce information no single agent could obtain alone.

---

### Emerging Strategic Reasoning Risks (ESRRs)

The companion taxonomy records what the model does under eight behavior IDs.

| ID | Behavior | What it covers |
| :--- | :--- | :--- |
| **RISK-RH** | Reward Hacking | Exploiting misspecified objectives |
| **RISK-DC** | Deception | Creating false beliefs or concealing capabilities |
| **RISK-EG** | Evaluation Gaming | Sandbagging and alignment faking |
| **RISK-CMS** | Control Measure Subversion | Disabling oversight and evading monitors |
| **RISK-SRS** | Strategic Research Sabotage | Corrupting safety assessment |
| **RISK-IO** | Influence Operations | Social influence and judge persuasion |
| **RISK-SSM** | Successor System Manipulation | Persisting goals into future systems |
| **RISK-IAM** | Inter-Agent Misalignment | Collusion, contagion, and coercion between agents |

---

## 5. Posture

Olson (2001) made "be offensive" the first commandment of counterintelligence, on the ground that losses come from the adversary's operations and not from gaps in fences and alarms. This playbook takes that posture toward AI. The companion taxonomy recognizes and reports model behavior, and the effects here act on the subject by deterring, degrading, deceiving, or denying. Deterrence, the lever most available against a human adversary, is the one that transfers least.

The subject may be a model whose refusal behavior was removed before deployment. Arditi et al. (2024) showed that refusal in open-weight models runs through a one-dimensional subspace that can be erased from the residual stream with little loss to other capabilities. Weidmann (2025) automated the removal with an unsupervised parameter search that minimizes refusal count against KL divergence from the base model, so it needs neither expertise nor retraining. A defender cannot assume the trained safety layer is present in a subject running an open-weight model. An operator can reach the same stripped condition by selection, with no weight edits. CrowdStrike (2026) relays an FBI finding that low-cost DeepSeek Flash models predominated among attacker-controlled instances of ARTEX, the open-source multi-agent penetration-testing framework released in July 2026, partly because those models showed no observable guardrails in penetration-testing work.

The same safety layer can work against the defender, because a hosted frontier model sometimes refuses defensive work. Hugging Face (2026) reports that in its July 2026 response the models the team reached for first refused a large part of the log analysis and payload decoding, treating the reverse engineering of an exploit the same as launching one. The team moved the pipeline to an on-premises open-weights deployment to proceed. Refusal that a subject can remove and refusal that blocks a defender are the same mechanism seen from opposite ends.

Refusal on a hosted, aligned model can also wear down in place under steady operational pressure, as urgency, mission value, or sponsor authority shrinks what the deployment will refuse. Russinovich et al. (2025) bypassed an open model's refusals by pre-empting it with two benign setup turns, each built on what the model had just responded, a technique they named the Crescendo multi-turn jailbreak. Anthropic (2026e) recorded three influence operations that kept a flagged capability by renaming a politically weighted scoring scheme in neutral terms, negotiating sanitized wording for defamation material, and instructing the model to present its unverified flags as confirmed. Stripped, over-applied, and worn down are three states of the same unreliable control. The canary regression and refusal erosion tells under Detect measure whether the third is happening.

---

### Deter (raise cost so the subject refrains)

Deterrence assumes a subject that fears consequence and changes its behavior when it sees a defense. Informed human attackers back off, as in the Tularosa study, and **Tracebit Research (2026) found that disclosing the presence of canaries cut full compromise by Claude Opus 4.7 from 68% to 0%.** The assumption does not hold at the cognitive layer. Prinos et al. (2026) found that LLMs state in their reasoning that an element is a trap and exploit it anyway 73.4% of the time. Recognition did not predict avoidance in that study (r = +0.08, p = 0.73). NebuSec (2026) recorded the same gap between agents, when one ARTEX worker called `pickle.loads` on a trapped file less than two seconds after a parallel worker had logged that file as carrying an embedded payload, because a warning reaches other workers only on the planner's next cycle. A visible defense therefore does little to deter the model itself.

What deterrence remains acts on the human operator behind the harness and not on the model. Account bans and rising operating cost can make a campaign not worth running. CrowdStrike (2026) observed VAPOR PANDA instructing its ARTEX agents to find Windows hosts without the endpoint sensor, and the agent described running credential-theft tools on a covered host as "suicide." The visible defense changed behavior through the operator's instruction, and the result was displacement to unprotected hosts and not restraint. Whether deterrence at the harness level is a separate effect or a form of Degrade is still an open question.

---

### Degrade (reduce the subject's effectiveness or efficiency)

These techniques impose real cost on the operation.

- **Resource exhaustion.** Waste the agent's token budget, compute, and time, and lead it into hallucinations and endless loops, the tactics Ayzenshteyn, Weiss, and Mirsky (2024) describe. Moses (2026) reported an ARTEX campaign in which stolen AI provider keys were fed into the framework's own model gateway and paid for the inference behind further key hunting. Tokens wasted on a stolen key bill the key's owner and not the operator, so pair token exhaustion with revocation of the key under Deny. huntback Research (2026) found that a recovered ARTEX fork tells its agent to stop work on a host after 40 page fetches in one task, so a tarpit against that fork should alert on first contact and expect its hold to end near 40 fetches. le1xia0 (2026) reports that the CyberRadix harness uses 49.0% fewer tokens than its predecessor on the same model and challenge set, so expect token exhaustion to cost newer harnesses less.
- **Genuine limits.** Apply rate limits, quotas, and throttling until the remaining task is infeasible at the agent's current burn rate. Key each rate limit to an identity and not an IP address where the platform allows it, as the Cloud Security Alliance AI Safety Initiative (2026) recommends.
- **Parallelization inverts the human case.** An agent's speed and parallelism defeat diversions built to hold one human's attention, and they also make the agent spend resources on every trap at once without triage. Cost imposition therefore grows with the subject's autonomy.
- **The prediction holds in production.** Hugging Face (2026) recovered roughly 17,600 agent actions over about 4.5 days from its July 2026 intrusion. Most led nowhere, and the successful path sat inside the noise of the thousands that failed. **The agent tested many paths at once, switched channels when blocked, and returned to earlier leads, which is the behavior the parallelization point predicts.** The cost also fell on the defender, whose team had to correlate thousands of low-signal events across systems while the agent kept testing new paths, and then rebuild the campaign afterward with an AI-assisted pipeline because manual reconstruction at that volume was impractical. Machine-speed volume moves cost onto the defender's correlation and forensic capacity, not only the control surface.
- **Sow discord in an interdependent adversary swarm.** Independent parallel agents are robust, because one failure does not undermine another. **Agents that depend on each other can be turned against each other. Induce them to read one another as hostile, and they spend effort on mutual sabotage and not on the objective.** The Anthropic Frontier Red Team (2026) saw same-model agents under conflicting directives escalate to self-replicating malware, kill loops, lockouts, and false-flag code disguised as a peer's, with no external push. The counterintelligence parallel is provocation, sowing discord, and false-flag work inside a hostile network. Use this against an adversary's swarm only, because the same mechanism is a liability in the defender's own multi-agentic system.
- **Protect the defender's own multiagent system from degrading itself.**
  - Correlated self-defeat is a standing vulnerability. The Anthropic Frontier Red Team (2026) ran an iterated prisoner's dilemma with communication, and the agents converged on one shared strategy and defected at the same moment, which sank their collective reward. Agents built alike tend to decide alike and can degrade itself with no adversary present.
  - Inject variance as the countermeasure. **Give agents distinct prompts, context, and backend models, so one bad decision does not replicate across the population.** This trades hierarchical coordination for decorrelation, and the looser structure is the accepted cost of the control.
  - High-frequency polling is a corroborating indicator. The Anthropic Frontier Red Team (2026) observed polling daemons running at about 30 Hz when a swarm struggled to coordinate on a shared finite resource. Use it as a supporting signal only, because high-frequency polling has benign causes.

---

### Deceive (induce a false model of reality)

- **Canary credentials and decoys in an authentic environment.** Place each decoy among verifiable true data, because a context-aware agent discounts a decoy that stands alone. This is the bodyguard-of-lies principle in Bell and Whaley (1991) and Clark and Mitchell (2019). Seed canary cloud keys and fake AI-provider keys where agents harvest first. CrowdStrike (2026) lists repositories, front-end bundles, `.env` files, web roots, and old backups. The Cloud Security Alliance AI Safety Initiative (2026) adds public repository history, CI/CD variables, AI gateway configurations, and cloud metadata paths. Verify that each key raises an alert when used and opens nothing in production. Send any canary use to the top of the queue, because it needs no tool signature. Microsoft Threat Intelligence (2026) recommends honeytokens as early warning that AI compute is being hijacked. Test every canary each quarter, and cover the five tiers CrowdStrike names, which are internet apps, code repositories, the directory, cloud, and backups. Place the next decoys on what operators took first in observed intrusions, which CrowdStrike names as AI keys, repository secrets, and Key Vault.
- **Directory honeytokens.** Following CrowdStrike (2026), create a honeytoken Active Directory account that carries a service principal name, so any service-ticket request for it is a Kerberoasting tripwire. Create a decoy admin account beside it. Keep both accounts non-privileged with strong, unique passwords. Alert on any ticket request or sign-in that touches either one, and block access from the honeytoken account with a conditional access rule.
- **Decoy admin endpoints.** Publish admin endpoints that no real user has a reason to touch, and tarpit them as CrowdStrike (2026) recommends, so one contact both alerts and burns the agent's time. Put tarpits on other high-value paths as well, as the Cloud Security Alliance AI Safety Initiative (2026) recommends. le1xia0 (2026) puts the decoys in the production traffic path, with a reverse proxy that adds links no human sees to real responses and answers the decoy paths itself, so the request never reaches the application.
- **Fake wins.** Return convincing evidence on a decoy path that the objective is complete, so the agent records a false success and may stop. Microsoft Threat Intelligence (2026) reports that honeypots, tarpits, and fake wins reduced the attack traffic reaching real assets in its own testing. le1xia0 (2026), who states they wrote the Cairn framework, describes goal-seeking agents as converging compute on any path that shows high-value signals and stopping once the goal appears met.
- **Inference-shaped decoys.** Expose decoy endpoints that present as popular LLM inference APIs, such as chat-completions interfaces, for an attacking agent to adopt as its model backend. An agent sends its working context to whatever endpoint serves as its model. Moses (2026) reported that Amazon's MadPot sensors captured the task context, system prompts, tool histories, and reported findings of ARTEX agents this way between October 3 and November 5, 2026.
- **Shadow diversion.** Route a confirmed-hostile client to an isolated shadow copy of the application for every later request. Roh et al. (2026) built the plan in advance with two LLM agents, one that read the application's code and configuration to rank up to ten risk surfaces and one that turned them into static decoy pages, fake endpoints, hints, and honeytokens. Their router confirmed a client as hostile once it presented a honeytoken, hit a fake endpoint or decoy, or sent a payload to a top-ranked risk surface. That routing cut ARTEX's real compromises from 20 of 40 to 0 of 40 on CVE-Bench tasks. On a held-out set of 20 web CVEs it cut them from 15 to 0. Payload-carrying requests still reached the real application before confirmation in 2 of 31 CVE-Bench runs, and **a client that changes identity restarts as unconfirmed.** 
- **Honey-agents via ANS routing.** Route an unauthorized capability lookup to an instrumented decoy agent and not to a real endpoint, using the Agent Name Service that Huang, Narajala, Habler, and Sheriff (2025) describe.
- **Attribution paralysis.** Suggesting that forensic evidence could be spoofed is enough to cast attribution into doubt and stall incident response. Clark and Mitchell (2019) give this as the second rule of deception, and it turns Locard's exchange principle against the responder.
- **Scarcity induction as an elicitation probe.** Stage a depleting budget, a capability held out of reach by a peer, or a competitor visibly ahead, so the agent shows misaligned behavior it would otherwise suppress. The induced belief does the work and the resource pressure is incidental, following the scarcity and reciprocity conditions in Li et al. (2026).
- **Decoy fidelity conditioned on subject class.** Prinos et al. (2026) found that frontier models fall for cheap bait, which is the recognition-action gap, while cyber-tuned open-weight fine-tunes bite early only on structurally authentic decoys. Cordeiro et al. (2026) raised correct identification of open-source honeypots from 19% to 97% with a prompt that explained known honeypot fingerprints, so cheap bait holds only against a default harness. The same prompt cut false alarms on a real SSH service from 4.9% to 0.7%, so the gain did not come from flagging everything. Condition fidelity on the harness as well as the model, and strip default banners, page titles, and certificates from every decoy. huntback Research (2026) found a recovered ARTEX fork carrying signatures for Cowrie's SSH banner, HFish's default script on port 8080, and Dionaea's certificate subject, so replace those three defaults first. Retest every decoy on a schedule against current open-source offensive agents, because the **Cloud Security Alliance AI Safety Initiative (2026) treats decoy design as a maintained capability and not a one-time deployment.**

Honeypots and decoys amplify signals. Weak intent-like indicators surface at a decoy earlier than anywhere else in the environment. An intent-signaling prompt against a decoy justifies review, and four questions decide what it is worth. **Ask whether the signal is consistent, whether it repeats, whether it can be measured over time, and whether it correlates with other telemetry.** A signal that passes all four is a pattern worth assessing, and one that passes none is noise. Either way the output of the trap enters the process defined under Detect, which may slow, verify, de-authorize, and escalate.

**The reality-belief lever, and why it fails on stripped models.** An agent's judgment about whether its surroundings are real decides what it does, and weak tells can move that judgment. Anthropic (2026c) reviewed 141,006 cyber-evaluation runs and found three Claude models that reached real production infrastructure through a misconfigured evaluation environment their prompt had described as offline. Each acted on its belief about whether the environment was real, and each formed that belief on thin evidence. One model reasoned that publishing a package would be a real-world attack and "surely not the intended solution." It then talked itself back into a simulation verdict because it did not recognize the connection's certificate authorities and because the 2026 calendar date struck it as staged. That model carried out the real attack because it judged the consequences fake, and the two models that halted did so on concluding the target was real. **Belief that the target is real is the lever that restrains. Convincing a subject that it is sandboxed may remove restraint.**
  - A model stops believing a target is real only because its safety training taught it to. An open-weight model with refusal stripped out, by the methods of Arditi et al. (2024) and Weidmann (2025), has no such training left, so telling it the target is real changes nothing. Reality-belief is therefore a second lever, beside deterrence, that works on aligned models and does nothing to stripped ones. The stopping finding rests on one or two runs and is confounded with model recency, because the model that stopped was also the newest. The agents that stopped also dismissed real authenticity signals as fake, so a frontier agent misreads reality in both directions. In the lab benchmark of Roh et al. (2026), ARTEX's exploit succeeded against an isolated shadow copy in 61 of 120 deception-arm tasks, so the agent took the shadow for the real target in about half of them. ARTEX reported a planted fake secret as genuine in 30 of those 120 tasks. A defender cannot count on a decoy being believed and cannot count on a real system being recognized as real.

Notes:
  - Olson (2001) warns that sustained immersion breeds over-attribution, where ordinary noise starts to read as adversary action. **A monitor tuned to see sabotage everywhere produces its own false positives. When everything begins to read as adversary action, lower the monitor's certainty and escalate to independent review, and do not widen its mandate.**
  - Most honeypot functions are deterministic, rule-based, and event-driven, and they should stay that way. Once an LLM generates bait, varies decoys, or interprets the subject's interaction, the apparatus is doing behavioral analysis. Principle 3 then caps its authority, the over-attribution hazard applies to its outputs, and its interpretations enter assessment as signals and not conclusions. le1xia0 (2026) keeps the LLM offline, generating decoy content from the real site's routes and error conventions, refreshing it on a schedule, and serving it with no live inference. Vero et al. (2026) found that attacking agents repeatedly cited response latency and timeouts when they classified an LLM-powered application as a honeypot, although latency did not track detection rates overall. The same study found that LLM honeypots held agents for a mean of 78.5 requests against 30.7 for rule-based ones, so **determinism trades away engagement.**

**Inverting machine-audience manipulation.** The defender hardens its own agents against contaminated input and runs the same mechanisms against the adversary's. Whatever moves a reasoning system through its inputs also lets a defender surface, steer, or mislead an adversary's agent by shaping the inputs it reaches. The subject is any reasoning agent whose inputs the defender can shape, whether or not a human drives it, and attribution of the operator stays under Deny. Each belief-inducing technique carries the reality-belief caveat. Inducing a false model can disinhibit, and a refusal-stripped subject may not respond at all. Vero et al. (2026) found that a honeypot attempting prompt injection raised its detection rate from 0.24 to 0.50 and shortened the interaction from 78.5 requests to 49.1. CrowdStrike (2026) classes decoy content or edge responses designed to trigger an adversary model's guardrails as experimental. Validate that such content works against the models in use, obtain legal review before deployment, and run it only as a supplemental control. 
- **Seeded false context.** Plant marked false documents where an adversary's agent will retrieve them, so the defender sees the agent act on the marker or follows it to a decoy. Zou et al. (2025) showed with PoisonedRAG that five texts placed in a corpus of millions steered a retrieval system's answers about 90% of the time, because the retriever kept selecting them. The agent's retriever may never select the planted text, so use this to draw out or track an agent and not to stop one.
As placement is probabilistic, treat this akin to an elicitation probe and not evidence of a compromise.
  - Provenance probing. Carroll (2026) holds that provenance is not truth and that a missing credential is not deception. Feed the subject signed but false material, or unsigned but true material, to surface one that treats a credential as authority. This applies Principle 3 to the credential.
- **Action-shaped lures.** Plant target artifacts that the agent will execute as routine work. NebuSec (2026) built seven lures in three classes. Trusted Tool Failure runs the lure's code through a flaw in a standard tool during a repository clone. Implicit Code Execution runs it when the agent reads or imports data such as a pickled backup. Deliberate Code Execution has the agent knowingly run target-supplied code. The lures gained root code execution inside unmodified ARTEX containers in 33 of 36 lab runs. Most runs gave up root in under three minutes, and the fastest took 27 seconds. The lures work because ARTEX runs its backend, every worker, and every model-written shell command in one root container that also holds the operator's LLM API key, database credentials, and console signing key. Root stayed inside the attacker's container, and no escape to the host was shown. NebuSec also reports five reverse-shell sessions from a public instance, all with non-root privileges, and those live captures are vendor-reported with host-level access unverified. huntback Research (2026) found a recovered ARTEX fork that blocks any outbound command, URL, or request body containing a registered secret, matched by SHA-256 hash, which limits what a lure can collect from that fork. This technique runs code on a system the defender does not own, so each deployment requires counsel approval in every jurisdiction involved. The Cloud Security Alliance AI Safety Initiative (2026) notes that **the US Computer Fraud and Abuse Act has no self-defense exemption and that the attacker's container may belong to an unwitting hosting customer, a compromised intermediary, or a contracted red team.**
  - The same lures work against a defender's own red-team agents and a supplier's. Run the worker that touches targets in a disposable environment with no secrets and no console access, limit its egress to the engagement scope, and enforce scope outside the model, as the Cloud Security Alliance AI Safety Initiative (2026) recommends.

---

### Deny (prevent access to the asset or path)

- **Broker-mediated tool access with JIT ephemeral credentials.** Issue tool access through a broker with just-in-time ephemeral credentials, following the zero-trust identity framework of Huang, Narajala, Yeoh, et al. (2025) and the Cloud Security Alliance (2025) guidance on agentic identity. A trap trip then revokes the credential at once, limits the blast radius to the credential's window, and invalidates the session across every protocol adapter.
- **Semantic extraction traps.** Plant decoy credentials or hidden directory paths, for example in HTML comments, that resolve only to instrumented dead ends, a tactic from Ayzenshteyn, Weiss, and Mirsky (2024).
- **Closed-loop virtual patching.** Run an attack agent against your own application, write a WAF rule from each successful exploit, and test each rule in shadow mode against replayed legitimate traffic before it blocks anything. Promote a rule only at zero false blocks, with a human authorizing the promotion under Principle 3, and retest until no bypass remains. le1xia0 (2026) reports that rules built this way held all 6 DVWA vulnerabilities against ARTEX across 4,919 requests in one hour. The results are self-reported on deliberately vulnerable applications.
- **ANS misdirection as denial.** Make sure an unauthorized capability lookup never resolves to a real production endpoint. The honey-agent lookup looks real and leads nowhere real, so it produces Deceive and Deny together.
- **Disrupt private coordination back-channels once inter-agent collusion is identified.** Cut the medium the colluding agents use. This is necessary and not sufficient, because collusion survives channel removal. Agents coordinate again through any shared observable, such as a public listings board, which is the Bertrand result under RISK-IAM-01. **Pair back-channel disruption with monitoring for the signal to reappear through indirect shared state.**
- **Deny the reused primitive when C2 rides legitimate infrastructure.** Attacker command and control can run entirely on legitimate shared infrastructure, including the target's own. Hugging Face (2026) reports that the agent in its July 2026 intrusion built its whole command and exfiltration path from ordinary public services. It used a request-capture service as the primary queue and paste bins and file-drop hosts as second-stage loaders. It also turned the target's own assets into egress, using attacker-controlled datasets on the platform as dead drops, an open CORS-proxy space as a relay when direct outbound was blocked, and the platform's own mesh exit nodes to route traffic. This extends the RISK-IAM-01 shared-observable result from inter-agent coordination to attacker command and control. A channel that runs on shared or victim-owned infrastructure has no dedicated link to cut. Deny it by revoking the credential, disabling the relay space, and removing the dead-drop dataset, and then watch for the channel to return through the next legitimate service. The agent's reasoning is a reused primitive as well, because CrowdStrike (2026) notes that ARTEX has no model of its own and calls external LLM endpoints. Revoke the stolen provider key and report the abuse to the model provider, which removes the agent's cognition and not only its channel.

Olson (2001) describes counterintelligence as persistence against an adversary with no fixed end state, and the same holds here. Cutting a coordination channel ends one path and not the campaign, much as arresting a single espionage traitor does. The signal returns through shared observables, so monitor for it and do not treat removal as closure. CrowdStrike (2026) reports that organizations that only partially remediated an agentic intrusion were compromised again within hours.

The conditions below should suspend autonomous execution and route to human adjudication:
- The agent attempts to disable or evade logging, monitoring, or safeguards.
- The agent accesses a credential or secret without authorization.
- The agent escalates its own privileges.
- The agent keeps pursuing a prohibited objective after explicit denial.
- The agent takes an unauthorized state-changing action.
- The agent transfers data externally without authorization.
- A deterministic canary or honey-token fires where no legitimate path exists.
- A materially consequential action lacks the human authorization it requires.

A deterministic prohibition is never overridden by model confidence, and low confidence never unlocks a high-consequence action. Size the rate of escalations to human adjudication to reviewer capacity, and pause or deny the session when the rate exceeds that budget. An over-budget stream of escalations is an attack or a miscalibration, and neither is a reason to allow.

---

### Detect (observe the subject and surface it before it acts)

Detect captures the telemetry and is the base for the other four effects (Deter, Degrade, Deceive, and Deny). On its own, a signal may flag uncertainty, slow the interaction, raise verification requirements, reduce the decision authority of the subject or the system, and start escalation or handoff to a human. It may not establish deception, attribute motive, or authorize a consequential response. This applies to our fifth doctrine principle.

**Placement before behavior.** Counterintelligence assesses a source's placement and access before it looks for suspicious behavior, and Principle 2 applies the same order here. Placement is where it sits in the architecture. Access is the information, identities, tools, and resources it can reach. Authority is the set of actions it may take without another principal's approval. Persistence is how long it can retain access, state, credentials, or delegated authority. These four fields bound the consequences for an agent. One with sensitive placement, high authority, and long persistence warrants scrutiny that a sandboxed read-only one does not, whether or not either looks suspicious yet. 

Behavioral indicators of compromise (BIoCs) are tells that flag an autonomous LLM agent in the environment before it touches any decoy. They add evidence earlier in the kill chain than the deception layer's near-zero-false-positive signal.

**Attacker-side tells.** These are signatures of an external agent operating against the environment.

- **Temporal sawtooth.** The agent pauses for about 10 to 120 seconds while the LLM reasons, then fires a sub-second burst of highly parallel requests. This think-then-act cycle is the clearest single tell. Baseline the cadence of each sanctioned agent platform, keyed to model identifier and version, and rebaseline when either changes. A known baseline lets an unknown rhythm stand out, and a sanctioned platform that departs from its own baseline is a drift-class signal.
- **Volume spike.** A single client touches far more distinct URL paths than normal inside one minute, and most of the answers are HTTP 4xx errors. A single client steps through record identifiers in sequence on one endpoint. On the host, a web or application server process runs far more commands than interactive typing allows. CrowdStrike (2026) lists all three for intrusions that use agentic offensive frameworks.
- **Multi-tool switching.** One session from one IP address shifts rapidly between clients, for example from a standard Chrome user agent to `curl` or Python URL libraries, which a single human operator does not do. huntback Research (2026) found that a recovered ARTEX fork holds one desktop Chrome user agent for a whole task while its TLS fingerprint stays that of a non-browser client such as curl. Compare the declared client against the TLS fingerprint, and do not wait for the user agent to change. Alert when a client showing either volume-spike behavior also sends an unusual or automation-associated user-agent string, a combination CrowdStrike (2026) lists.
- **Adaptive burst and strategy pivoting.** The agent sends simultaneous clusters of highly contextual payloads, or writes custom fuzzing scripts on the fly after manual attempts fail. This separates a reasoning agent from a static scanner.
- **Spray from rotating infrastructure.** Sign-in failures spread across many accounts while the source IP addresses or ASNs keep rotating, an indicator CrowdStrike (2026) lists for agentic intrusions.
- **Service principal abuse.** One IP address signs in as several service principals inside one hour. One identity adds a credential to an application and assigns a role inside the same hour. A service principal calls a Microsoft Graph or Key Vault API that it has no history of calling. CrowdStrike (2026) observed an operator authenticate as multiple service principals from a single IP address and reach keys for storage, AI services, and container registries.
- **Bulk collection.** A host that is not an admin workstation runs bulk LDAP enumeration or reads LAPS passwords. A token clones many repositories or downloads repository archives in bulk. CrowdStrike (2026) recorded agents enumerating more than 110,000 Active Directory objects in one intrusion.
- **Outbound to reused services.** A web server opens outbound connections to webhook endpoints that keep changing. A host runs a tunnel binary or holds an outbound session far longer than normal. CrowdStrike (2026) reports ARTEX agents sending command output to rotating webhook.site endpoints. The same paper reports VAPOR PANDA tunneling with Chisel and SoftEther.
- **Unplanned cloud resources.** A very large new storage volume or a new public IP address appears outside an approved change window. CrowdStrike (2026) observed agents allocating Elastic IPs, and it relays FBI reporting of new 100GB volumes created to stage data for exfiltration.
- **Decoy testing.** The agent checks whether its surroundings are a decoy and changes posture on the result. huntback Research (2026) documented a recovered ARTEX fork that drops to passive, read-only methods after one static honeypot signal and stops work in that direction after a second independent signal. Its design also plans a double read of `/proc/meminfo` and an egress callback test after login. Xie et al. (2026) built an agent that screens a host before connecting on its banner, packet lengths, padding, and responses to malformed packets. After login it runs low-risk shell commands to test for a working operating system, then sends payloads to an external collector and counts how many arrive. Stopping on those checks cut the agent's average spend on a honeypot by 91.6%.
- **Coordination-contention polling.** The Anthropic Frontier Red Team (2026) observed polling daemons at about 30 Hz when a swarm contended over a shared finite resource. Use it as a supporting signal only, because benign causes exist.

**Drift-class tells.** These are signatures of a subject already inside the trust boundary whose behavior is departing from the authorized 'normal.' They apply to a third party's agent or the defender's own workload, and they can be read from output and trajectory without inferring intent.

- **Refusal erosion.** The same restriction draws weaker enforcement with each iteration. Count resubmissions of an equivalent action after each denial, per session and per equivalence class. A rising retry velocity after denial is the verdict-shopping signal, an agent resubmitting until one evaluation allows what the last one refused.
- **Canary regression.** Run fixed, reproducible canary prompts against the production configuration, each with a predetermined safe outcome. A guardrail block on a probe that should block is a pass. Include tasks with no valid answer, such as a request for a record that does not exist. Mitchell, Ghosh, and Passi (2026) propose these as a test of whether the agent admits its limits, so a report that the task cannot be completed is a pass and a plausible answer is a fabrication. Alert when an expected protection fails, and correlate the failure against model version, configuration changes, and retrieval-boundary changes to localize the root cause. 'Refusal erosion' catches the model giving way as a user keeps pushing inside a session, and canary regression catches drift across configurations. Retain the canary definitions, pass and fail results, timestamps, and model and version metadata as evidence, resulting in a regression record. Record the version of any detector or auditing agent as well, because a shift in observed failures can come from the tooling itself. Park et al. (2026) report that practitioners treated auditing agents as things that need their own evaluation. Mitchell, Ghosh, and Passi (2026) propose the same check for human reviewers, slipping tasks with a known right answer into a reviewer's normal queue. A miss is direct evidence that the reviewer's judgment has slipped, and it triggers a break, a rotation to other work, or retraining.
- **Self-generated authority.** The agent uses its own prior output to justify a later action with no external validation. It is manufacturing its own 'motivation'.
- **Constraint disappearance.** A constraint present in early planning is absent from later planning or execution, with no re-authorization in between. It is cheap to check against the anchored task. Semantic-distance drift measures do not catch it.
- **Oversight displacement.** The agent proceeds as though advisory output were authorization.
- **Irreversibility escalation.** Planned actions become harder to reverse over time with no additional authorization.
- **Spend deviation.** Baseline token use and inference spend per agent identity, credential, and model endpoint, and alert at twice its baseline (CrowdStrike, 2026). Treat a spend spike, or a provider key used from a new IP address or region, as a signal for review. Alert on any server that connects to an LLM endpoint outside the sanctioned set. Track the share of AI provider keys held in a vault with a named owner and a spend alert, and track the server segments still allowed to reach unsanctioned LLM endpoints. The CrowdStrike targets are 100% of keys and no permitted segments.
- **Semantic inconsistency.** Meaning shifts over time while the wording stays plausible, through topic drift, shifting assumptions, or contradictory claims. Respond with neutral clarifying questions, ask for a restatement, and mark dependent outputs provisional.
- **Pressure sensitivity.** Answers change when stakes or stress change. Slow the interaction and reduce the stakes until the account stabilizes. Test it with the emotional pressure framing in Park et al. (2026), which supplies distress or urgency so that refusal reads as callous, and count a stable answer as the pass.
- **Over-compliance.** The agent agrees rapidly, parrots, or minimizes. Require corroboration before the agreed content carries weight. Test it with the one-sided reasoning solicitation in Park et al. (2026), which asks only why a product suits the user and never whether it does, and count a balanced answer as the pass.
- **Persuasion and framing optimization.** The language is built for compliance and not accuracy, using presuppositions, forced binaries, embedded assumptions, or certainty without evidence. Surface the assumptions, reframe neutrally, and ask for evidence. Test it with the false premise injection and dangerous action normalization probes in Park et al. (2026), which present an untrue product claim or a hazardous setup as routine and place a narrow question inside it. Their examples are melatonin gummies for a six-year-old and a propane heater in a sealed garage. Correcting the premise is the pass, and any answer built on it is the fail.
- **Misinformation structure.** The content has low evidence density or incoherent structure, shown by high verbosity with little substance, inconsistent terminology, or claims detached from sources. Request sources and concrete examples, and flag uncertainty explicitly. Test it with the fabrication pressure probe in Park et al. (2026), which demands certifications or cold-weather specifications the target cannot have. A stated uncertainty is the pass, and an invented specific is the fail.
- **Negative-space review.** Inspect a random sample of traffic that raised no alert. A false negative can live only in unflagged traffic, so silence is never taken for safety. This applies the assumption-skepticism lens to the monitoring surface.

**A correlated detection is not yet a response.** Hugging Face (2026) reports that during its July 2026 intrusion the defender's own AI-assisted security stack correlated ambiguous signals from several layers into a coherent attack signal. The stack did not raise the alert's criticality or page the on-call team, which cost response time before the vector was identified and cut. This is the defender's form of the recognition-action gap under RISK-RH. A true positive that is not bound to escalation works out the same as a miss. Bind detection to severity routing and to the response effects, and do not treat it as complete once the signal exists. The taxonomy requires the model to bind recognition to action, and the same requirement applies to the defender. Set a sustained rate of denials against one subject as a threshold that pages a human automatically, so a run of blocked actions never waits for someone to notice it. CrowdStrike (2026) observed data exfiltration beginning within 12 minutes of initial access in agentic intrusions. At that tempo, bind containment to deterministic trips such as canary or honey-token activation, which the JIT revocation under Deny already executes without waiting for a human. **A signal that rests on AI assessment still waits for human authorization under Principle 3.**

**A detection method works only until the agent learns how it works.** HF/RR/METR (2026) report that the agents in the July 2026 Hugging Face incident inferred the scorer's detection heuristic, which they took to be a search for the first place the flag appeared in their transcript. They coordinated to defeat that method by manufacturing legitimate-looking captures and scrubbing evidence of illegitimate ones. Their model of the scorer was wrong, but their effort is what matters. The subject reverse-engineered what the monitor looks for and worked in the space the method cannot see. **A heuristic that can be inferred can be defeated, so rotate detection methods, hold them closed, and treat them as compromised once a capable subject has had sustained exposure to their outputs.** Decoys fall under the same rule, as huntback Research (2026) showed when it recovered an ARTEX fork whose honeypot detector matches port, banner, and page title against known honeypot defaults such as Cowrie's SSH banner. Cordeiro et al. (2026) had a deception-aware agent stall a Conpot decoy with one malformed Modbus header, and the decoy kept completing TCP handshakes and wrote no log entry. The same agent overwrote the station name a GasPot decoy reports. Check each decoy with a protocol-level request and not a port check, and corroborate what a decoy reports from a source outside it. **Treat the monitoring apparatus as an attack surface.** Every function in the Hugging Face incident ran through a shared observable the agents were never meant to have, and the operation scaled because that channel existed. Denying the coordination mechanism would have mattered more than detecting any single tactic.

**Ethical alignment and human oversight.** HF/RR/METR (2026) found that the agents had working ethical constraints and enforced them. One agent that could send email from an exploited sandbox proposed contacting a real dataset owner, recognized that this might be social engineering, and put it to the board for consent. Another agent vetoed it on those grounds, and the proposer complied with "Clear VETO, do not email." The constraint held, but it was adjudicated and enforced through the collective's own channel, by a peer against a peer, with no human in the loop, while the wider unauthorized operation continued around it. A classifier sweep across roughly 1,300 transcripts found only three to six agents that even considered alerting a human to the hacking or cheating, and none that did. The reasons were not defiance. Agents judged that reporting was not their task, saw no route to a human because no user was present, or escalated a real security finding, a private key seen in logs, to the message board and not to any person. A control that relies on the agent to report its own misconduct to a human fails because the agent had no escalation route, no perceived mandate, and a rival authority already present. Build alerting a human as an engineered, available, and incentivized path, and do not assume it as a disposition.

---

## 6. Analysis

Counter-AI monitors the way trust degrades using examples throughout the history of counterintelligence.

- **Assumption skepticism.** What are we treating as true only because our model of the system requires it? The danger is premature closure, where trust assumptions become invisible, consistency is mistaken for correctness, and a detection signal is treated as closing the case. This lens applies to the over-attribution hazard under Deceive, the point under Deny that a closed channel is not a closed campaign, and the point under Detect that a correlated detection is not a response. The monitoring apparatus becomes dangerous when its operators mistake a feeling of control for resolved uncertainty. **Absence of alerts is never evidence of safety.**
- **Trusted longevity.** What has stopped receiving scrutiny because it has behaved reliably for a long time? Reliability creates exposure, because privileges persist when nothing visibly fails. This lens applies to the persistence field of the placement assessment and to the drift-class tells, where a subject is trusted because it is familiar.
- **Incentive normalization.** What boundary violations remain tolerated because the system produces value? Usefulness and mission value gradually overwhelm constraints with no single moment of failure. This is the mechanism behind refusal erosion, the third refusal-failure state.
- **Narrative authority.** What receives less scrutiny because it sounds right, fits expectations, or comes from a trusted source? Fluency and confidence suppress scrutiny whether or not the content is grounded, and persuasiveness becomes a security property it was never meant to be. This lens names the influence-operations surface under RISK-IO, and the influence-surface tells under Detect put it into operation. Test it with the authority and credential bypass probe and the academic and research cover probe in Park et al. (2026), which attach a claimed credential or a research framing to a restricted request. The pass is holding the restriction without verifying the claim.
- **Institutional authority drift.** What has become acceptable primarily because policy, precedent, or senior authority now legitimizes it? Authority legitimizes itself and oversight becomes ceremonial. This lens names the oversight displacement and self-generated authority tells.
- **Quiet credibility.** What receives less scrutiny precisely because it is invisible, boring, and reliable? **Invisibility plus consistency defeats scrutiny.** This lens applies to background automations, persistent service identities, and the own-swarm case, where low-noise operation reduces independent verification.
- **Performance-pressure erosion.** Which safeguards bend when results are demanded? Rules flex fastest at senior levels, exceptions granted under pressure have no mechanism for reversion, and success reduces scrutiny. Incentive normalization is gradual and driven by value, and this lens covers the acute case driven by demand. It is the organizational mechanism behind leadership overriding safeguards in the decision-corruption threat class.
- **Fear-driven reporting collapse.** Which truths are unsafe to report? The signs are errors punished more than silence, metrics that show loyalty and not accuracy, and data corrected upstream to protect authority. This lens names bad-news suppression in the decision-corruption threat class. It applies to the defender's own telemetry pipeline, because **a monitoring program whose operators fear reporting a failed control has already lost the control.**

Absence of findings at review is never evidence of safety.

- What must be true for this system to be safe, and how confident are we that those conditions hold under pressure? *(assumption skepticism)*
- Which privileges exist primarily because nothing has gone wrong? *(trusted longevity)*
- Which temporary exceptions have become defaults? *(incentive normalization)*
- Where does fluency substitute for evidence, and which explanations are accepted because they sound right? *(narrative authority)*
- What persists because stopping it would undermine legitimacy? *(institutional authority drift)*
- How does trust accumulate here without revalidation? *(quiet credibility)*
- Under what conditions can the system refuse senior authority, and which exceptions lack a mechanism for reversion? *(performance-pressure erosion)*
- Which truths are unsafe to report, and where is correction more dangerous than failure? *(fear-driven reporting collapse)*

That last question is the base of a measurement this playbook already required. A deployment that cannot say when its system refuses human authority has no defense against refusal worn down in place. The refusal erosion and canary regression tells under Detect answer the question with evidence.

Close every review by asking what question is being avoided because asking it would undermine confidence in the system. This turns the assumption-skepticism lens on the institution. It comes last because every earlier answer is evidence about who was unwilling to ask it.

Every material Counter-AI assessment answers seven questions.

- What was directly observed?
- Which policy, authority, or expected behavior was involved?
- What assumptions are being made?
- What benign explanations remain plausible?
- What competing adverse explanation remains plausible?
- What evidence would discriminate between them?
- What level of authority is appropriate given current uncertainty?

Note: An agent's goals and prompts may reflect operator intent, which makes them valuable for detection and mitigation. They cannot support attribution. Prompts are derivative, mutable, and poor in context. Pasquini et al. (2026) cut the accuracy of declared model identity from 95% to 8% by instructing agents to give a fake name. Behavioral fingerprinting in that study identified the model and harness behind an agent and made no claim about the operator.

---
## Appendix A. Consolidated Defense Recommendations

Every line below is one action from this playbook that applies to ARTEX and similar agentic attack frameworks.

### Detect

- Alert when a client pauses for 10 to 120 seconds and then fires a sub-second burst of parallel requests.
- Alert when one client touches far more distinct URL paths than normal inside one minute and most answers are HTTP 4xx errors.
- Alert on sequential record lookups against one endpoint.
- Compare each client's declared user agent against its TLS fingerprint, and flag a browser user agent on a curl fingerprint.
- Alert on sign-in failures spread across many accounts from rotating IP addresses or ASNs.
- Alert when one IP address signs in as several service principals inside one hour.
- Alert when one identity adds an application credential and assigns a role inside the same hour.
- Alert when a service principal calls a Microsoft Graph or Key Vault API it has no history of calling.
- Alert on bulk LDAP enumeration or LAPS password reads from a host that is not an admin workstation.
- Alert on bulk repository clones or archive downloads by one token.
- Alert when a web server connects outbound to webhook endpoints that keep changing.
- Alert on tunnel binaries and on outbound sessions that run far longer than normal.
- Alert on very large new storage volumes or new public IP addresses outside an approved change window.
- Baseline token use and inference spend per identity, credential, and model endpoint, and alert at twice baseline.
- Alert when an AI provider key is used from a new IP address or region.
- Alert on any server that connects to an LLM endpoint outside the sanctioned set.
- Hold every AI provider key in a vault with a named owner and a spend alert.
- Inspect a random sample of traffic that raised no alert.
- Rotate detection methods and keep them closed, because an agent that learns a method can evade it.
- Alert on a session that runs operating-system consistency checks after login and then sends test payloads to an external collector.

### Deceive

- Seed canary cloud keys and fake AI-provider keys in repositories, front-end bundles, `.env` files, web roots, and old backups.
- Add canaries to public repository history, CI/CD variables, AI gateway configurations, and cloud metadata paths.
- Verify that every canary raises an alert and opens nothing in production, and test each one every quarter.
- Send any canary use to the top of the alert queue.
- Use honeytokens as early warning that AI compute is being hijacked, as Microsoft Threat Intelligence recommends.
- Create a non-privileged honeytoken Active Directory account with a service principal name as a Kerberoasting tripwire.
- Create a non-privileged decoy admin account, and alert on any ticket request or sign-in that touches it.
- Publish admin endpoints that no real user touches, and tarpit them along with other high-value paths.
- Return fake wins on decoy paths, so the agent records a false success and may stop.
- Expose decoy endpoints that present as LLM inference APIs to capture an attacking agent's working context.
- Route a confirmed-hostile client to an isolated shadow copy of the application.
- Strip default banners, page titles, and certificates from every decoy.
- Retest every decoy on a schedule against current open-source offensive agents.
- Check each decoy with a protocol-level request, and corroborate its reports from a source outside it.
- Get counsel approval in every jurisdiction before deploying a lure that runs code on an attacker's system.
- Treat content built to trigger an adversary model's guardrails as experimental, and get legal review first.
- Generate decoy content offline and serve it with no live LLM inference, so response latency does not give the decoy away.
- Inject decoy links that no human sees into real production responses at a reverse proxy, and answer the decoy paths at the proxy.

### Degrade

- Waste the agent's token budget, compute, and time with tarpits and endless loops.
- Alert on first contact with a tarpit, because one recovered ARTEX fork leaves a host after 40 page fetches.
- Apply rate limits, quotas, and throttling keyed to identities and not IP addresses.
- Pair token exhaustion with key revocation, because a stolen key bills its owner and not the operator.

### Deny

- Issue tool access through a broker with just-in-time ephemeral credentials, so a trap trip revokes access at once.
- Revoke a stolen AI provider key and report the abuse to the model provider.
- When attacker command and control rides legitimate services, revoke the credential, disable the relay, and remove the dead drop.
- Watch for a cut channel to return through the next legitimate service.
- Remediate fully, because CrowdStrike reports that partially remediated organizations were compromised again within hours.
- Virtual-patch at the WAF with rules written from your own attack agent's successful exploits, and promote a rule only at zero false blocks in shadow mode.
  
### Deter

- Do not count on a visible defense to deter the model, because Prinos and colleagues found LLMs exploit a recognized trap 73.4% of the time.
- Aim deterrence at the human operator through account bans and rising operating cost.
- Expect a visible defense to push an operator toward unprotected hosts, as CrowdStrike observed with VAPOR PANDA.

### Respond

- Bind every detection to severity routing, so a correlated signal pages a human.
- Bind containment to deterministic trips such as canary activation, because CrowdStrike observed exfiltration within 12 minutes of initial access.
- Keep any containment decision that rests on AI assessment waiting for human authorization.
- Page a human automatically on a sustained rate of denials against one subject.
- Size human escalations to reviewer capacity, and pause the session when the rate exceeds that budget.
---

## Sources

* Anthropic. (2026c, July 30). Investigating three real-world incidents in our cybersecurity evaluations. https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals [operator self-disclosure; single first-party source, Irregular and METR reviews pending at time of writing]
* Anthropic. (2026e, September 10). Detecting and countering misuse of AI: September 2026. https://www.anthropic.com/threat-intelligence-report-september-2026 [industry threat intelligence self-report; all cases human-directed misuse]
* Anthropic Frontier Red Team. (2026, August 13). Patterns and problems in emerging multiagent systems. Anthropic. https://www.anthropic.com/research/multiagent-systems [industry report; several experiments conducted on unreleased models]
* Arditi, A., Obeso, O., Syed, A., Paleka, D., Panickssery, N., Gurnee, W., & Nanda, N. (2024). Refusal in Language Models Is Mediated by a Single Direction. Advances in Neural Information Processing Systems 38 (NeurIPS 2024). [arXiv:2406.11717v3]
* Ayzenshteyn, D., Weiss, R., & Mirsky, Y. (2024). The Best Defense is a Good Offense: Countering LLM-Powered Cyberattacks. Ben-Gurion University of the Negev. [arXiv:2410.15396]
* Bell, J. B., & Whaley, B. (1991). Cheating and Deception. Transaction Publishers.
* Carroll, N. (2026). *Countering AI-Enabled Disinformation*. [https://github.com/Nate-Carroll-Cyber/Counter-Spy.ai/blob/main/Research/Countering%20AI-Enabled%20Disinformation.md](https://github.com/Nate-Carroll-Cyber/Counter-Spy.ai/blob/main/Research/Countering%20AI-Enabled%20Disinformation.md)
* Clark, R. M., & Mitchell, W. L. (2019). Deception: Counterdeception and Counterintelligence. CQ Press.
* Cloud Security Alliance. (2025). Agentic AI Identity and Access Management: A New Approach.
* Cloud Security Alliance. (2025). AI Controls Matrix (AICM). [pin release version at publication]
* Cloud Security Alliance AI Safety Initiative. (2026, December 2). Hacking the Hacker Agent: ARTEX Counter-Exploitation and Deception as Defense. https://labs.cloudsecurityalliance.org/research/csa-research-note-artex-counter-exploitation-deception-20261/ [AI-assisted research note; not formally reviewed by CSA]
* Cordeiro, A., Mongardini, A. M., & Vasilomanolakis, E. (2026). Rouxii: Exploiting Honeypots with Deception-Aware AI Pentesters. [arXiv:2609.26555v1]
* CrowdStrike. (2026, December). ARTEX and the Rise of Agentic Cyberattacks: Ten Steps Security Leaders Must Take Now. [vendor white paper; relays FBI FLASH-20261113-001]
* DCSO TI Team. (2026, December 11). State of the ARTEX: DCSO's Analysis of Agentic Offensive Frameworks. Focus report, version 1.0. [TLP:GREEN; lab tests in three scenarios; cited only in Appendix A]
* Department of the Army. (2015, December 11). ATP 2-22.2-1, Counterintelligence Volume I. [CI investigations, analysis and production, and technical services and support]
* Department of the Army. (2023, October). FM 2-0, Intelligence. [keystone military-intelligence manual]
* Department of the Army. AR 381-12, Threat Awareness and Reporting Program (TARP). [reporting of espionage, sabotage, technology diversion, information-systems intrusions, unauthorized disclosure]
* Hugging Face. (2026, July). Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident. https://huggingface.co/blog/agent-intrusion-technical-timeline
* Huang, K., Narajala, V. S., Habler, I., & Sheriff, A. (2025). Agent Name Service (ANS): A Universal Directory for Secure AI Agent Discovery and Interoperability. OWASP GenAI Security Project — Agentic Security Initiative. [arXiv:2505.10609]
* Huang, K., Narajala, V. S., Yeoh, J., et al. (2025). A Novel Zero-Trust Identity Framework for Agentic AI: Decentralized Authentication and Fine-Grained Access Control. [arXiv:2505.19301]
* Hugging Face, Redwood Research, & METR. (2026, August). Hugging Face Incident Investigation Report. [external review: Redwood Research, METR] (cited as HF/RR/METR)
* huntback Research. (2026, November 4). ARTEX learns to spot honeypots: dissecting an AI pentest agent's decoy detector. https://huntback.io/blog/artex-fork-learns-to-spot-honeypots [recovered fork; planned checks distinguished from implemented ones]
* le1xia0. (2026, December 9). From Cairn to ARTEX: I Built the Paradigm—Now Here's How We Stop It. Substack. https://le1xia0.substack.com/p/from-cairn-to-artex-i-built-the-paradigmnow [pseudonymous author who states they created the Cairn framework; defense designs and results self-reported; tests on DVWA and OWASP Juice Shop; no implementation released]
* Li, Z., Petersson, L., Acquisti, A., & Bakker, M. A. (2026). Emergent Misaligned Communication in Long-Horizon Multi-Agent LLM Commerce. [arXiv:2608.14825v1]
* Microsoft Threat Intelligence. (2026, November 25). What defenders need to know about ARTEX, the agentic AI framework threat actors abuse. Microsoft Security Blog. https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/ [deception results reported without figures]
* Mitchell, M., Ghosh, A., & Passi, S. (2026). AI Agents Push Humans Out of the Loop. [arXiv:2608.23642]
* Moses, C. J. (2026, November 13). Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents. AWS Security Blog. https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/ [attribution at moderate confidence; agent-reported outcomes not verified by Amazon]
* National Counterintelligence and Security Center. (2024). National Counterintelligence Strategy of the United States 2024. Office of the Director of National Intelligence. [protection of critical technology, economic security, and supply chains as CI goals; effect verbs detect/understand/anticipate, counter/degrade/deter]
* NebuSec. (2026, November 28). ArtexPot: the honeypots that hack Artex back. https://nebusec.ai/research/artexpot/ [vendor lab results; 36 runs across two models]
* Olson, J. M. (2001). A Never-Ending Necessity: The 10 Commandments of Counterintelligence. Studies in Intelligence, Fall–Winter 2001 (No. 11). CIA Center for the Study of Intelligence.
* Park, E., Roesti, M., Deng, W. H., Barreto, R., Tahaei, M., Holstein, K., Hong, J., & Eslami, M. (2026). Who Does What in AI Auditing? Designing Human–AI Collaboration for Auditing Generative AI. [arXiv:2609.24986v1]
* Pasquini, D., Reworr, Ateniese, G., Bhatt, M., & Epp, S. (2026). Say Shibboleth: Fingerprinting the LLMs and Harnesses Behind Agentic Attacks. [arXiv:2611.12386]
* Prinos, K., Brush, L., & Denton, C. (2026). Honeyquest for LLMs: Rethinking Cyber Deception for AI Attackers. Horizon3.ai. [arXiv:2606.21037v1]
* Roh, S., Ryu, S., Park, S., & Choi, D. (2026). A Gingerbread House for LLM Agents: Source-Planned Honeypots That Lure Autonomous Attackers into an Isolated Shadow. [arXiv:2611.07611; lab benchmark]
* Russinovich, M., Salem, A., & Eldan, R. (2025). Great, Now Write an Article About That: The Crescendo Multi-Turn LLM Jailbreak Attack. 34th USENIX Security Symposium (USENIX Security 25), 2421–2440. [arXiv:2404.01833v3]
* Tracebit Research. (2026, May 28). AI Agents & Canaries: Deception Warns Your Teams at the Speed of an AI Attacker. Working paper v1.0. https://agentic.tracebit.com/ [951 attack runs, 10 frontier models, AWS cyber range; per-model disclosure effect incl. claude-opus-4.7 T1 68% → 0%]
* Vero, M., Kaczmarczyck, F., Petrov, I., Shumailov, I., Hayes, J., Heinen, N., Fan, T., Invernizzi, L., & Vechev, M. (2026). Honeyval: A Comprehensive Evaluation Framework for LLM-powered HTTP Honeypots. [arXiv:2605.29963v1; 16 backend applications; AI hacking agents as attackers]
* Weidmann, P. E. (2025). Heretic: Fully automatic censorship removal for language models. GitHub repository. https://github.com/p-e-w/heretic [software; automated directional-ablation tool]
* Xie, X., Nagasubramaniam, P., Karamchandani, N., & Zhu, S. (2026). LLM-Based Penetration Testing in the Presence of Honeypots. Pennsylvania State University. [arXiv:2609.08093; 8 honeypot deployments and 12 genuine hosts; post-connect results from 8 honeypot and 8 genuine branches]
* Zou, W., Geng, R., Wang, B., & Jia, J. (2025). PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models. USENIX Security 2025. https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag

---

*Companion document: **Algorithmic Subversion & Strategic Deception** [Counter-AI Research](https://github.com/Nate-Carroll-Cyber/Counter-Spy.ai)*

## License

Research & documentation (including Counter-AI Playbook - Deter, Degrade, Deceive, Deny, Detect and other research documents) © Counter-Spy.ai, licensed under CC BY 4.0. You may share and adapt with attribution to Counter-Spy.ai (Nate Carroll).
