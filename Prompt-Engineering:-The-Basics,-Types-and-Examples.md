#Table of Contents

1. [Summary](#summary)
2. [Prompt Engineering: The What and Why](#prompt-engineering-the-what-and-why)
3. [What is Prompt Engineering](#what-is-prompt-engineering)
4. [Why is it relevant](#why-is-it-relevant)
5. [Prompt Engineering: Examples](#prompt-engineering-examples)
6. [Bad and Good Prompting](#bad-and-good-prompting)
7. [Prompt Engineering: The How](#prompt-engineering-the-how)
8. [Prompt Engineering: The Types of Prompts](#prompt-engineering-the-types-of-prompts)
9. [Prompt Engineering: Final Thoughts](#prompt-engineering-final-thoughts)

## Summary
The following article provides a basic overview of important topics such as the what, why and how of prompt engineering, cites examples from real-time interactions with a Gen AI model, and provides links to further reading materials. The article has been divided into clear sections for ease of reading.

## Prompt Engineering: The What and Why

### What is Prompt Engineering?
This refers to the practice of creating specific, contextual, and relevant inputs or prompts to derive tailored responses from a large language model (LLM). Well-crafted and detailed prompts help the LLMs deliver equally detailed and accurate responses.

### Why is it Relevant?
Gen AI's capabilities are huge but to reap the benefits, it's integral to ask the right questions in a right format. Prompts help any Gen AI tool understand the ask and navigate through the vast knowledge base and training data to generate a specific answer. Inaccurate, scanty or misaligned prompts often confuse the model and force it to provide irrelevant or completely incorrect responses.

## Prompt Engineering: Examples
### Bad and Good Prompting
Let's begin with an example of a scanty prompt and analyse the generated response.

"Give me a list of vegetarian restaurants in Bengaluru."

The response is generic, vast and not attuned to the actual needs:

<img width="250" height="500" alt="PE image" src="https://github.com/123-Abcd-rgb/Sample-Documentation_Test/blob/main/PE_image%201.png"/>

(_Image representing a scanty prompt and the model's response to it_)

As opposed to this, a prompt with a context, examples, specific details such as area, type of cuisine or budgetary restrictions lead to a more streamlined response.

<img width="250" height="500" alt="PE image" src="https://github.com/123-Abcd-rgb/Sample-Documentation_Test/blob/main/PE_image%202.png"/>

(_Image representing a detailed prompt and the model's response to it_)

| **Note**| 
--- |
| The prompt also specifies the format of the answer (a bullet list), which further helps in streamlining the response.|  

## Prompt Engineering: The How

### How to create a good prompt?
Before creating any prompt:
* Understand the context and why the desired output is needed
* Prepare examples to provide to the gen AI model if the ask is complicated
* Finalize the type of output (text, image, video, audio, and so on)
* Understand that reiteration of the prompts might be needed to refine the response

A good prompt consists of:
* Specific details: Unambiguous prompts lead to specific responses.
* The context: The what, why and how of the prompt.
* Simple instructions: The easier the prompt language and instructions, the clearer the output.
* Clarity of thought: The more direct the prompt is, the better the output is.
* Examples: Prompts substantiated with examples lead to better responses.
_Prompts with examples guide the model to provide responses according to the provided example_

## Prompt Engineering: The Types of Prompts
While prompt engineering can be done following various methods, this article focuses on the two most relevant and effective techniques.

**Perspective/role-based Prompting**

This refers to the method of asking any Gen AI model to enact the role of any particular person/line of profession while generating the response. This helps understand the perspective of the person, with respect to the topic.

**A sample prompt**- Act as a historian specializing in South-Asian history and provide a critical analysis of the Indus Valley Civilization. Focus on the rise and decline of the civilization, the factors that were involved, and how modern historians should interpret this. Structure your response into- an introduction, analysis in three paragraphs, and a conclusion. The word limit is 500 words. Include further reading links as well.

**Chain-of-thought (CoT) Prompting**

This refers to the method of guiding a Gen AI model by providing a step-by-step breakdown of the tasks to be performed. This provides a glimpse into the model's reasoning process and solves complex problems that involve mathematical calculations, logical reasoning, and so on.

**Sample prompts**- 
1. _Prompt 1:_ Alice has 3 pencils and Natasha has 5 pencils. John has 2 pens. If Natasha lends 2 pencils to Alice, how many will Alice have?
2. _Prompt 2:_ Now that Alice has 5 pencils, she decides to lend 3 to John. How many pens do John have now?
3. _Prompt 3:_ Natasha gives the rest of her pencils to Alice. John gives 1 pen to Natasha. How many pens do Alice have now?


## Prompt Engineering: Final Thoughts

Prompting is an art, the kind that develops and improves with practice. It's a fun exercise and leads to accurate results, when done in the correct way. While details are necessary in the prompts, too much can confuse the model or force it to hallucinate. The key is to strike a balance and reiterate the prompts if needed.

For further readings, refer to the following:

https://platform.openai.com/docs/guides/prompt-engineering/prompt-engineering

https://claude.ai/public/artifacts/d3981927-4a8c-4e95-bc61-12c64cc10132

