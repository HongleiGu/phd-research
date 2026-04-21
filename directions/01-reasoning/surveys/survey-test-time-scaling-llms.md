# A Survey on Test-Time Scaling in LLMs

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2503.24235

**Why it matters here**: Focused on test-time compute specifically — sequential vs. parallel, verifier-based vs. verifier-free scaling. Core for §1.

- 8.1 More Scaling is the Frontier: 
	- Parallel Scaling: generate N pick 1
		- Smart Coverage Expansion: Instead of naive best-of-N sampling, a model could intelligently generate diverse reasoning paths, ensuring each sampled response explores a meaningfully different approach;
		- Verifier-Augmented Parallel Scaling: Integrating real-time verification mechanisms could allow parallel samples to be filtered dynamically.
	- Sequential Scaling: try to avoid diminishing returns and  reinforce incorrect steps
		- Structured Self-Refinement: Rather than blindly refining the entire response, models could learn to target specific parts of their reasoning that require adjustment.
		- Verification-Enhanced Iterative Scaling: Introducing real-time validation steps within the sequential reasoning process could prevent models from propagating early mistakes
	- Hybrid Scaling. Hybrid scaling blends parallel and sequential methods
		- Generalized Hybrid Scaling Architectures: research should focus on unifying test-time scaling mechanisms into a single framework that dynamically chooses the best strategy for different query types.
		- Multi-Agent & Interactive Scaling: Expanding hybrid scaling beyond a single-agent reasoning process couldallow multiple model instances to engage in structured debate, argumentation, or negotiation, improving solution reliability. While current hybrid scaling is mostly studied in controlled benchmarks, future work must consider its role in real-world applications.
	- Internal Scaling: 
		- Effective Compute Allocation
		- Stability and Consistency
		- Interpretability and Controllability