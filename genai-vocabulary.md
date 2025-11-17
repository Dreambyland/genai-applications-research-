# Generative AI Vocabulary Dictionary

## Core Concepts

### Large Language Models (LLMs)
Neural networks trained on massive text corpora that learn statistical patterns and relationships in language. These models predict the next token in a sequence and can be prompted to perform various tasks like text generation, question answering, and reasoning. The "large" refers to both parameter count (billions) and training data scale (terabytes).

### Hallucination
The phenomenon where generative models confidently produce false or nonsensical information that appears plausible. This occurs because models optimize for coherent output based on patterns rather than verifiable truth, lacking true understanding or access to factual databases.

### Fine-Tuning
The process of adapting a pre-trained model to specific tasks or domains by continuing training on a smaller, specialized dataset. This transfers general knowledge to particular use cases while requiring significantly less computational resources than training from scratch.

### Context Window
The maximum amount of text (measured in tokens) that a language model can process at once. This determines how much conversation history, document content, or instructions the model can consider when generating responses. Larger context windows enable better understanding but require more computational resources.

### Prompt Engineering
The practice of carefully crafting input instructions to guide model behavior and output quality. Effective prompting includes clear instructions, relevant examples, structured formatting, and iterative refinement based on model responses.

### Token
The fundamental unit of text processing in language models, typically representing words, subwords, or characters. Models break input text into tokens, process them numerically, and generate output token by token. One token roughly equals 4 characters in English.

## Technical Architectures

### Diffusion Models
Generative models that learn to gradually denoise random noise into coherent outputs (typically images). Training involves adding increasing levels of noise to real data, then learning the reverse process. During generation, the model iteratively refines random noise into structured content.

### Generative Adversarial Networks (GANs)
A training framework where two neural networks compete: a generator creates synthetic data while a discriminator distinguishes real from generated samples. The adversarial training process improves both networks, ultimately producing high-quality synthetic outputs.

### Transformer Architecture
The foundational neural network design underlying most modern language models. Uses self-attention mechanisms to process input sequences in parallel, weighing the relevance of different parts to each other. This enables efficient training and effective long-range dependency modeling.

### Multimodal Models
AI systems that process and generate multiple types of data (text, images, audio, video) within a unified architecture. These models learn cross-modal representations, enabling tasks like image captioning, visual question answering, and text-to-image generation.

### Embeddings
Dense vector representations of data (words, sentences, images) in high-dimensional space where semantic similarity corresponds to geometric proximity. These numerical encodings capture meaning and enable mathematical operations on semantic content.

## Training and Deployment

### Pre-training
The initial phase of model development where networks learn general patterns from massive unlabeled datasets. This creates foundation models with broad capabilities that can be adapted to specific tasks through fine-tuning or prompting.

### Inference
The process of using a trained model to generate outputs from new inputs. Inference latency (response time) and throughput (requests per second) are critical performance metrics for production deployments.

### Reinforcement Learning from Human Feedback (RLHF)
A training technique where human evaluators rank model outputs, and these preferences train a reward model that guides further model optimization. This aligns model behavior with human values and improves output quality.

### Model Compression
Techniques to reduce model size and computational requirements while preserving performance, including quantization (reducing numerical precision), pruning (removing unnecessary parameters), and distillation (training smaller models to mimic larger ones).

### Temperature
A sampling parameter controlling output randomness during generation. Lower temperatures produce more deterministic and focused outputs, while higher temperatures increase creativity and diversity but may reduce coherence.

## Application Patterns

### Retrieval-Augmented Generation (RAG)
An architectural pattern that combines language models with external knowledge retrieval. The system searches relevant documents before generation, grounding outputs in retrieved information to reduce hallucinations and enable access to updated knowledge.

### Few-Shot Learning
The ability of models to perform new tasks given only a small number of examples in the prompt. This emergent capability allows rapid task adaptation without retraining or fine-tuning.

### Chain-of-Thought Prompting
A prompting technique that encourages models to produce step-by-step reasoning before final answers. This improves performance on complex reasoning tasks by making intermediate steps explicit.

### Synthetic Data
Artificially generated data that mimics statistical properties of real data while preserving privacy or augmenting limited datasets. Quality synthetic data must maintain correlations, distributions, and patterns meaningful for downstream applications.

## Quality and Safety

### Adversarial Prompts
Inputs intentionally designed to manipulate model behavior, bypass safety guardrails, or expose vulnerabilities. Also called "jailbreaking" when attempting to circumvent usage policies.

### Bias Amplification
The tendency for models to reinforce or exaggerate biases present in training data. Can manifest as stereotypical associations, unfair treatment of demographic groups, or underrepresentation of minority perspectives.

### Model Alignment
The practice of ensuring AI systems behave according to human values, intentions, and safety requirements. Involves technical methods (RLHF, red-teaming) and organizational practices (safety policies, evaluation protocols).

### Explainability
The ability to understand and interpret why a model produces specific outputs. Critical for trust, debugging, and regulatory compliance, but challenging for large neural networks due to their complexity.

## Domain-Specific Terms

### Optical Character Recognition (OCR)
Technology converting images of text (scans, photos, PDFs) into machine-readable text. Modern OCR combines computer vision with language models to improve accuracy, handle complex layouts, and understand context.

### Phenomics
The comprehensive study of phenotypes (observable characteristics) of organisms, particularly cellular responses to genetic or chemical perturbations. In drug discovery, AI analyzes phenomic data to identify therapeutic targets.

### Differential Diagnosis
The systematic process of distinguishing a particular disease from others presenting similar symptoms. AI assists by analyzing patient data against vast medical knowledge to suggest and rank possible conditions.

### Test Assertion
A statement in automated testing that verifies expected behavior or output. AI-generated tests must include meaningful assertions beyond simple execution to validate correctness.

---

**Note:** This vocabulary represents foundational concepts for understanding generative AI applications. The field evolves rapidly, and continuous learning is essential for maintaining SME-level knowledge.
