**Generative AI**: Artificial Intelligent systems that can create **new content** rather than just analyzing existing data. 

## Traditional vs Generative AI

**Traditional**: Might be used to classify emails as spam or not spam 

- Analyzes and categorizes existing data

**Generative AI**: Can write a completely new email for you 

- Creates something new that didn't exist before

- *Ex.)* Anthropics Large Language Model Claude

	- LLMs are built on the structure of being trained to predict human language

	- LLMs are large because they contain billions of parameters (mathematical values that determine how the model processes information)


## The Path to Generative AI

**1.)** **Algorithms**: Algorithmic and architectural breakthroughs that changed how AI systems learn 

- Neural networks have some background  on this 

- **Transformers are newer technologies**

	- Transformers is an architecture that excels in processing sequences of text while maintaining relationships between words and long passages

**2.)** **Data**: Huge amounts of data provided the raw material for training 

- LLMs like Claude learn from raw data found in articles, websites, and code repositories that represent human communication 

**3**) **Computational Power**: There have been massive increases in computation that made it possible to train complex LLMs like Claude

- GPUs (Graphical Processing Units) and TPUs (Tensor Processing units) helped out

- Distributed computing networks (Computing clusters)

## Scaling Laws

The combination of the three factors that led to Generative AI create the Scaling Laws.

*As models grow larger and use more computing and data, their performance improves in predictable ways.*

- New capabilities that weren't previously programmed also came into fruition 

## Behind the Scenes of LLMs: Pre-Training

**During Pre-training**: 

- LLMs like Claude analyze patterns across billions of text data examples

- At this stage, the model builds a map of complex language and knowledge 

- *Showing the model text and asking it to predict what comes next?*

	- Through many and many iterations, the model gradually refines its predictions 

	- Throughout the process, the model begins to learn the patterns of what makes language coherent and meaningful

![[Screenshot 2026-07-28 at 10.50.11 PM.png]]

## Behind the Scenes of LLMs: Fine-Tuning


**During Fine-Tuning**: 

- Models **follow instructions and provide helpful responses** this is where models learn to avoid generating harmful content

- Human feedback is used here to help improve the models performance

- **Reinforcement Learning**: Using rewards and penalties to help shape the behaviour of the model so that it is more (Anthropics Goals): 

	- Helpful

	- Honest

	- Harmless

![[Screenshot 2026-07-28 at 10.59.34 PM.png]]

**Once models are trained, they are deployed for use**

*Ex.)* When you use Claude, you are providing a prompt that the model will read and analyze based on training and provide a response

## AI Context Window (Working Memory of AI)

**There is a practical limit to how much information an LLM can consider at once**

Includes:

**1.)** Prompts 

**2.)** AI responses

**3.)** Any other information you have shared

The AI context window exists to remind us how AI does not have unlimited access to information and cant use content beyond its current context window

## What Makes Generative AI Powerful?

**1.)** The ability of AI to process vast information during training and learn complex patterns

**2.)** In Context Learning: LLMs adapt to new tasks based on instructions in your prompt 

**3.)** Emerging capabilities that arise from scale

- Models learn new things that might not have even been with them during design 

