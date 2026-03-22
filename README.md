# llm-theory-of-mind-finetuning-project
Fine-tuning a small language model to improve Theory of Mind reasoning tasks using QLoRA 

Theory of Mind refers to the ability to attribute beliefs, intentions, and knowledge to different agents and reason about situations where beliefs differ from reality.
The project has three main objectives:
1. Evaluate baseline Theory of Mind performance of several LLMs.
2. Fine-tune a small LLM using QLoRA on a Theory of Mind dataset.
3. Measure performance improvements after fine-tuning.
## Dataset
We use the **MindGames dataset**, based on dynamic epistemic logic problems, which requires reasoning about beliefs and knowledge states of different agents.
Example task:
"Sally puts a marble in her box and leaves the room. Ann moves the marble to her box. Where will Sally look for the marble?"

This requires reasoning about **belief vs reality**.

## Models Tested (Baseline)
- Phi-3-mini
- LLaMA 3.2 3B
- LLaMA 3.2 8B

Baseline performance was close to random for most models, showing that Theory of Mind is not a native capability of most LLMs.

## Fine-Tuning Method
We fine-tuned **Phi-3-mini** using **QLoRA**:
- 4-bit quantization
- LoRA adapters on attention and MLP layers
- Only 0.75% of parameters trained
- Binary classification task (entailment vs not entailment)
- 5,000 training examples
- 2 epochs
- AdamW optimizer

- Baseline accuracy: ~50%
- Fine-tuned accuracy: **92%**
- Training accuracy: 96%

Fine-tuning significantly improves Theory of Mind reasoning on epistemic logic tasks.


Raoul Croonenberghs
