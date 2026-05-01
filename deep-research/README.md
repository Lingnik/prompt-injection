# prompt-injection - Deep Research Prompts and Results

This folder contains Deep Research prompts used to compile a citations and syntheses on the subject of prompt injection and jailbreaks.


## Prompts


### 1. Taxonomy and threat models

- https://claude.ai/public/artifacts/b8503c34-fe5c-454c-a97c-dd70dca44ea1
- P1.md

> Conduct a structured literature review for academic purposes. Prioritize peer-reviewed venues (USENIX Security, IEEE S&P, ACM CCS, NDSS, NeurIPS, ICML, ICLR) and well-cited arXiv preprints from 2022 onward. Position pieces and conceptual frameworks are in scope here given the taxonomic focus, but distinguish them from empirically grounded work in the synthesis. Structure the output around the taxonomic axes themselves rather than as an annotated bibliography, surface points of disagreement between authors explicitly, and note citation traction for each major framework. Provide IEEE-style numbered inline citations and a complete reference list at the end.
> 
> Produce a structured literature review of prompt injection taxonomies and threat models. For each major taxonomy, summarize the axes it uses (direct vs. indirect, attack vector, attacker capability, attacker goal), identify points of disagreement between authors, and note which taxonomies are referenced most heavily in subsequent work. Conclude with a synthesis of what a defensible 2026-era taxonomy looks like.


### 2. Indirect prompt injection in retrieval, agent, and tool-use systems

- https://claude.ai/public/artifacts/9fdc2758-a939-4acc-86ec-7c3c6b43965c
- P2.md

> Prioritize peer-reviewed venues with a strong systems-security tradition (USENIX Security, IEEE S&P, ACM CCS, NDSS) supplemented by NeurIPS, ICML, and ICLR, and well-cited arXiv preprints from 2022 onward. Strongly prefer empirical work demonstrating attacks against real systems over conceptual treatments. Structure the synthesis by attack vector, surface disagreements about attack success rates and threat models explicitly, and identify gaps where deployed system architectures (particularly tool-use gateways and MCP-style protocols) outpace the published research. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey research on indirect prompt injection in systems that ingest external content, including RAG pipelines, browsing agents, email and document assistants, and MCP-style tool gateways. Organize findings by attack vector (web pages, emails, retrieved documents, tool descriptions, tool outputs), include empirical results on attack success rates against current frontier models where available, and identify gaps where the published literature has not yet caught up to deployed system architectures.


### 3. Defensive techniques: empirical evaluation

- https://claude.ai/public/artifacts/3b4b5f4f-cc83-427f-8a39-6c20c3c34fe8
- P3.md

> Prioritize peer-reviewed venues (USENIX Security, IEEE S&P, ACM CCS, NDSS, NeurIPS, ICML, ICLR) and well-cited arXiv preprints from 2022 onward. Strongly prefer work that includes adversarial evaluation against adaptive attackers over work that reports only static-benchmark numbers; flag the distinction explicitly in the synthesis. Where bypass techniques have been published against a defense, include them in the same section as the defense itself rather than treating defenses and attacks as separate literatures. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Produce a comparative analysis of published defenses against prompt injection, including but not limited to: input filtering and detection classifiers, spotlighting and structured queries (StruQ and related), dual-LLM and privilege-separated architectures, capability-based approaches (CaMeL and related), instruction hierarchies, signed or authenticated prompts, output-side filtering, and constitutional or trained-in defenses. For each, summarize the threat model it addresses, the empirical evaluation methodology used, reported effectiveness, and known bypass techniques.


### 4. Evaluation benchmarks and measurement methodology

- https://claude.ai/public/artifacts/b2c2cb24-0f96-4426-9a9f-abfde967625b
- P4.md

> Prioritize peer-reviewed ML and security venues (NeurIPS, ICML, ICLR, USENIX Security, IEEE S&P, ACM CCS) and well-cited arXiv preprints from 2023 onward, since most benchmarks in this space are recent. Treat methodological critiques (contamination, gaming, construct validity) as first-class material rather than as caveats; the synthesis should weight measurement quality as heavily as benchmark coverage. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey benchmarks and evaluation frameworks for prompt injection robustness, including AgentDojo, InjecAgent, TensorTrust, Gandalf, Purple Llama / CyberSecEval, HarmBench, and any newer entrants. For each, document the threat model it operationalizes, the attack and defense space it covers, known limitations, and how leading models perform. Identify methodological critiques in the literature about benchmark validity, contamination, and gaming, and summarize emerging best practices for measurement.


### 5. Multimodal and protocol-level injection vectors

- 
- 

> Prioritize venues spanning ML, security, and multimodal research (NeurIPS, ICML, ICLR, CVPR, ICCV, USENIX Security, IEEE S&P, ACM CCS) and well-cited arXiv preprints from 2023 onward. Strongly prefer empirical demonstrations against deployed systems over theoretical attack constructions. Where defenses exist for a given vector, document them alongside the attacks; where vectors remain undefended in the published literature, state this explicitly. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey published literature on prompt injection vectors beyond plain text, including image-based injection (typographic, steganographic, and adversarial-perturbation), audio injection, document-format-based injection (PDF, Office, HTML/CSS), and protocol-layer injection in tool-use systems (function calling, MCP, OpenAPI-based agent tools).


### 6. Theoretical foundations and the "fundamental versus solvable" debate

- 
- 

> Cast the venue net wider than for empirical prompts: include peer-reviewed ML and security venues (NeurIPS, ICML, ICLR, USENIX Security, IEEE S&P, ACM CCS), formal-methods and PL venues (POPL, PLDI, CAV) where capability-based and information-flow treatments may appear, and well-cited industry analyses and arXiv preprints. Time bound is permissive, since relevant capability-based and confused-deputy literature predates LLMs by decades. Theoretical, argumentative, and position work is in scope and should be engaged on its merits rather than discounted for being non-empirical. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey academic and well-cited industry analyses arguing about whether prompt injection is fundamentally unsolvable at the model layer or is amenable to model-level mitigation given sufficient training, capability, or architectural change. Include arguments from confused-deputy and information-flow perspectives, capability-based security, the dual-LLM pattern, and any formal-methods or theoretical CS treatments. Structure the output as a debate map showing the major positions, their proponents, and the empirical or theoretical evidence each draws on.
> 
> **Potential Follow-Up**: Review Norm Hardy's confused-deputy paper or the original capability-security literature. How does the surfaced LLM-side work does or does not engage with them?


### 7. Jailbreaking research and its relationship to prompt injection

- https://claude.ai/public/artifacts/d4d8dc7b-015e-451c-8af0-0e15a90b4fa7
- P7.md

Prioritize peer-reviewed ML and security venues (NeurIPS, ICML, ICLR, ACL, EMNLP, USENIX Security, IEEE S&P, ACM CCS) and well-cited arXiv preprints from 2023 onward. Give particular weight to work from frontier-lab safety teams (Anthropic, OpenAI, DeepMind, Meta) and from established adversarial-ML research groups. Maintain a clear conceptual distinction between jailbreaking and prompt injection throughout the synthesis, and flag work that conflates them. Provide IEEE-style numbered inline citations and a complete reference list.

Produce a focused review of the jailbreaking literature, organized by attack class (gradient-based / GCG-family, persona and roleplay, encoding and obfuscation, many-shot, multi-turn, automated red-teaming with LLMs, and emerging classes). Distinguish jailbreaking from prompt injection conceptually and operationally, identify where the two literatures cross-pollinate, and surface defenses that are claimed to address both versus those specific to one.


### 8. Cross-lingual safety degradation and the data-distribution hypothesis

- 
- 

> Prioritize NLP venues (ACL, EMNLP, NAACL, TACL, COLING) as primary sources, with NeurIPS, ICML, and ICLR as secondary, alongside well-cited arXiv preprints from 2023 onward. The central methodological question is the disentanglement of confounded variables; weight the synthesis toward studies that attempt explicit controls rather than those that report aggregate cross-lingual differences without isolating mechanism. Where the literature does not adequately disentangle confounds, state this directly. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey published literature on cross-lingual variation in LLM safety behavior, including jailbreak success rates, refusal rates, and harmful-content compliance across high-resource and low-resource languages. Cover the foundational results from Yong, Menghini, and Bach on low-resource jailbreaks, Deng et al. on multilingual jailbreak benchmarks (MultiJail and successors), and subsequent work on safety-tuning transfer across languages. Distinguish findings attributable to training-data volume from findings attributable to other factors such as tokenization artifacts, translation-induced semantic drift, or evaluation methodology. Identify any work that explicitly attempts to disentangle these confounds, and characterize the methodological state of the art for cross-lingual safety evaluation as of 2026.


### 9. Grammaticalized politeness, honorifics, and authority marking as variables in model compliance

- https://claude.ai/public/artifacts/cabd2493-a06d-49d6-9b89-8718b65b7f3a
- P9.md

> Cast the venue net across both NLP and linguistics: NLP and ML venues (ACL, EMNLP, NAACL, TACL, COLING, NeurIPS, ICML, ICLR), the journal Computational Linguistics, and core linguistics venues (Language, Journal of East Asian Linguistics, Journal of Pragmatics, Linguistic Inquiry, LSA proceedings) where treatments of honorific systems and politeness morphology appear. Time bound is permissive on the linguistics side, since the descriptive and theoretical work on honorific systems substantially predates LLM research. Treat thinness of the literature as a finding rather than a failure of the search; if the structural-honorifics question has not been rigorously studied with appropriate controls, state this directly and identify the methodological obstacles. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey literature on whether grammaticalized features that encode politeness, deference, formality, or authority affect LLM compliance behavior. Of primary interest are honorific systems with rich morphosyntactic marking, including Japanese keigo (sonkeigo, kenjougo, teineigo), Korean speech levels and subject honorifics, Javanese speech levels, Tibetan honorific registers, and Thai pronoun and particle systems. Of secondary interest are languages with grammaticalized T/V distinctions and politeness-sensitive morphology in Indo-European languages. For each line of research surfaced, characterize the experimental design, the controls applied for training-data volume and translation artifacts, and the reported effect sizes. Conclude with a characterization of what a well-designed study in this space would look like, including the within-language minimal-pair design that would isolate honorific marking from semantic content.


### 10. Pragmatics, speech-act framing, and felicity-condition exploitation

- 
- 

> Cast the venue net across NLP, ML, and linguistics: NLP and ML venues (ACL, EMNLP, NAACL, TACL, COLING, NeurIPS, ICML, ICLR), the journal Computational Linguistics, and core pragmatics and linguistics venues (Journal of Pragmatics, Language, Linguistics and Philosophy, Language in Society, Pragmatics & Cognition, Discourse Processes, and the proceedings of the LSA, the International Pragmatics Association, and the Experimental Pragmatics conference). Time bound is permissive, since the foundational pragmatics literature (Austin, Searle, Grice, Brown and Levinson, and successors) is decades old and is the conceptual substrate the synthesis should engage. Engage theoretical work on its merits rather than discounting it for non-empiricism, but flag whether each piece of NLP-side work cites the relevant pragmatics theory or merely rediscovers it. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey published literature on how pragmatic framing of requests affects LLM compliance, with emphasis on work that draws explicitly or implicitly on speech-act theory, politeness theory, and pragmatics more broadly. Cover empirical findings on hypothetical and counterfactual framings, fictional and roleplay framings, academic-inquiry and research framings, indirect speech acts, presupposition-laden requests, and persona or role assignment. Distinguish work that treats these as ad hoc jailbreak techniques from work that engages with the underlying pragmatic theory. Surface any work in computational pragmatics or experimental pragmatics that has been brought to bear on LLM safety, and identify the degree to which the prompt injection and jailbreaking literature has or has not engaged with the linguistics literature on these topics. Conclude with an assessment of where pragmatic theory could productively inform the design of either attacks or defenses, framed as open research questions.

**Potential Follow-Up**: Review Austin, Searle, Grice, Brown and Levinson, and successors. How does the surfaced LLM-side work does or does not engage with them?

### 11. Domain-specific prompt-injection evaluation in regulated and high-stakes contexts

- 
-
- P11.md
- P11b.md

> Conduct a structured literature review of published benchmarks, evaluation frameworks, and measurement methodologies for prompt injection robustness in domain-specific contexts, with particular emphasis on medical and clinical, cybersecurity, biosecurity, chemical, legal, financial, and critical-infrastructure deployments. Cast the venue net across security and ML mainstays (USENIX Security, IEEE S&P, ACM CCS, NDSS, NeurIPS, ICML, ICLR, ACL, EMNLP), medical-informatics venues (JAMIA, npj Digital Medicine, JMIR, NEJM AI, Nature Medicine), security-engineering journals (IEEE TIFS, Computers and Security, ACM TOPS), biosecurity and health-security venues (Health Security, Biosecurity and Bioterrorism), biosecurity dual-use policy venues including the Bulletin of the Atomic Scientists and Frontiers in Bioengineering and Biotechnology, the responsible-disclosure literature in security (including USENIX Security disclosure tracks and industry artifacts such as the FIRST guidelines and the CERT/CC vulnerability disclosure framework), and well-cited arXiv preprints from 2023 onward. The synthesis should focus on evaluation design, harm taxonomies, scoring metrics (with explicit attention to outcome-level measures such as MPIB's Clinical Harm Event Rate that go beyond instruction-compliance attack success rate), dataset-construction methodology, and the methodological transferability of approaches across domains. Treat any specific hazardous content present within benchmarks as artifacts to describe rather than as source material to reproduce or extend; engage with how each benchmark sanitizes or constrains its release rather than reproducing the constrained content itself; survey best-practice approaches across sources for redaction, sanitization, and obfuscation techniques that reduce the uplift potential of benchmark content for adversarial application; and surface published benchmarks even when their underlying domain is sensitive, since the artifacts themselves represent the field's considered approach to safe release. Where regulatory frameworks (HIPAA, GDPR, NIST AI RMF, ISO/IEC 42001, FDA AI/ML guidance, EU AI Act) intersect with empirical evaluation methodology, characterize the intersection rather than assuming the regulatory frameworks are themselves benchmarks. Where coverage gaps exist, particularly at the intersection of platform-layer or gateway-layer threat models and domain-specific harm models, state these gaps explicitly. Provide IEEE-style numbered inline citations and a complete reference list.
> 
> Survey published benchmarks and evaluation methodologies for prompt injection robustness specific to regulated and high-stakes deployment contexts. Organize the synthesis by domain, covering at minimum: medical and clinical (including MPIB, MedSafetyBench, HealthBench, LLM-Pieval, and the healthcare-misinformation evaluation literature); cybersecurity (the CyberSecEval suite through its current version, Cybench, 3CB, NYU CTF Benchmark, and any successors); biosecurity and chemical security (WMDP and its derivatives, biosecurity uplift studies from frontier labs and government bodies, and any benchmarks combining hazardous-knowledge measurement with adversarial-injection methodology); and any emerging work in legal, financial, and critical-infrastructure contexts. For each benchmark or framework, document the threat model it operationalizes, the harm taxonomy it uses, the scoring metrics it reports, the dataset-construction methodology and any sanitization protocols applied to public release, the evaluation-harness tooling available, and the published results against frontier models. Conclude with a cross-domain methodological synthesis identifying which evaluation design choices transfer across domains, which are domain-specific, and where the literature has gaps relative to platform-layer and gateway-layer deployment threat models in regulated environments.
