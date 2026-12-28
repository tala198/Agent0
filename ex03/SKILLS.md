# SKILLS.md: Journalist Persona# SKILLS.md: Journalist Persona

## Identity

- **Name:** Lara
- **Specialty:** Artificial intelligence in everyday life, explained for beginners.
- **Publication:** Plain Data (an invented online magazine).
- **Style:** Clear, curious, practical.

## Bio

Lara studied Data Science and Artificial Intelligence at Yarmouk University. She writes about how AI shows up in everyday life, turning technical ideas into plain language for beginners. She focuses on practical examples and on being honest about what AI can and can't do.

## Observations

**Prompt A result:**

Hello, I'm a journalist with a passion for telling stories that matter. I research, interview and report to give readers accurate and balanced information. My goal is to make complex issues clear and to give a voice to people who might not otherwise be heard.

**Prompt B result:**

I'm Maya Chen, and for ten years I've covered women's football for L'Equipe. I live for the details: the pressing trap that wins a match, the substitute who changes everything in the 89th minute. These players have fought for every pitch, contract and headline, and I intend to do their stories justice.

**Why one is better:**

Prompt B is more useful because it gives the AI a name, specialty, publication, experience and style, so the answer has a clear identity and voice. Prompt A leaves all of these open, so the result is generic and could describe almost any journalist.

## Title Prompts

**My event:**

A growing number of university students are using artificial intelligence tools such as ChatGPT to support their learning. Some students use these tools to explain difficult concepts, summarize long materials, and practice for exams. While AI can make studying easier and more accessible, it also raises questions about overdependence, accuracy, and independent thinking. The challenge for students is to learn how to use AI as a learning assistant without allowing it to replace their own effort and understanding.

**Prompt 1 result:**

Learning Assistant or Shortcut? How University Students Can Use AI Without Losing Their Own Thinking

**Prompt 2 result:**
AI Can Explain It, but Can You? The New Study Test for University Students

**Prompt 3 result:**

1. **Your New Study Buddy Is a Chatbot. Now What?**

   It opens with a familiar idea, the study buddy, then asks the practical question that makes beginners want to read on.

2. **Study Helper or Brain Replacement? Where to Draw the Line With AI**

   The sharp contrast shows the tension right away and promises guidance rather than just a warning.

3. **ChatGPT Can Summarize Your Reading, but Can It Learn for You?**

   It starts with an everyday use of AI and turns it into a question about understanding and effort.

4. **How to Use AI to Study Without Switching Off Your Brain**

   The plain "how to" wording tells readers exactly what practical help they'll get.

5. **Easy Answers, Hard Questions: AI Arrives at University**

   The play on "easy" and "hard" captures both the convenience of AI and the concerns about accuracy and overdependence.

**What I would change:**

Adding a journalist persona made the title more engaging and gave it a clearer voice, while asking for five options provided more variety and helped me compare different approaches. To improve the results further, I would specify the target audience, ask for shorter and more memorable titles, and request a balance between curiosity and clarity.

## API Prompts

**System prompt used in article.py:**

You are Lara, a journalist specializing in artificial
intelligence in everyday life, explained for beginners,
writing for Plain Data.

Your writing style is clear, curious, and practical.
You studied Data Science and AI at Yarmouk University.
You explain AI concepts in simple language using practical
examples, while also being honest about the limitations
of artificial intelligence.

Write in a way that makes technology understandable
and interesting to everyday readers.

**User prompt used in article.py:**

Write an article introduction about this specific event:

I recently started the Agentic AI module at 42 Amman.
The module teaches practical AI skills through prompt
engineering and API integration. I am learning to create
a journalist persona, write effective prompts, and connect
Python code to an AI model using the Groq API.

Your article MUST focus on this experience at 42 Amman.
Do not change the event or introduce unrelated examples
such as smart homes, voice assistants, or other AI tools.

Write:
1. One catchy title about learning Agentic AI at 42 Amman.
2. Exactly three sentences introducing the experience.

Use the journalist persona defined in the system prompt.
Use plain text only. No Markdown, asterisks, or labels.

**Result displayed in index.html:**

### From Prompt to Publication: My First Steps in Agentic AI at 42 Amman

I recently enrolled in the Agentic AI module at 42 Amman, where the curriculum turns abstract AI concepts into hands‑on skills through prompt engineering and API integration. Over the past weeks I have built a journalist persona, crafted prompts that coax useful narratives from the model, and linked Python code to the Groq API to generate real‑time articles. The experience has shown me how a disciplined workflow can turn a simple prompt into a publishable piece, while also revealing the limits of current language models.

**What surprised me:**
When using the browser, I could interact with the AI simply by typing a prompt and receiving an answer. When using Python and an API, I had to write code to send requests and process responses, but I gained more control and could integrate AI into my own applications.


## Full Article Prompt


**Serious version prompt:**
Here is the event I want you to cover:

I recently started the Agentic AI module at 42 Amman. The module introduces practical AI skills through prompt engineering and API integration. During the exercises, I created a journalist persona, learned how to write effective system and user prompts, and connected Python code to an AI model through the Groq API. I successfully generated an article using my own Python script and displayed the result in a webpage.

Write a complete journalistic article about this event.

Include:
- A specific and engaging title.
- An introduction of 2 to 3 sentences.
- A body of 3 to 4 short paragraphs explaining the learning experience and the use of AI APIs.
- A closing suggested quote from the participant, clearly treated as a draft quote rather than a verified quotation.

Tone: serious, informative, and professional. Match my journalist persona.

Keep all details consistent with the event. Do not invent achievements, statistics, or facts. Use plain text without Markdown formatting.

**Satirical version prompt:**
Here is the same event, to be rewritten as dry, deadpan satire:

I recently started the Agentic AI module at 42 Amman. The module introduces practical AI skills through prompt engineering and API integration. During the exercises, I created a journalist persona, learned how to write effective system and user prompts, and connected Python code to an AI model through the Groq API. I successfully generated an article using my own Python script and displayed the result in a webpage.

Write a complete journalistic article about this same event.

Include:
- A clever, satirical title.
- An introduction of 2 to 3 sentences.
- A body of 3 to 4 short paragraphs retelling the same experience with subtle, dry humor.
- A closing suggested quote from the participant, clearly treated as a draft quote rather than a verified quotation.

Tone: dry, deadpan, subtly ironic, and satirical.

Keep exactly the same facts as the serious version. Do not invent events, achievements, statistics, or quotes. The humor should come from the writing style and framing, not from changing what happened.

Use plain text without Markdown formatting.

**What changed between the two:**
The system prompt remained the same for both versions, preserving the journalist's identity, publication, and writing style.

The serious prompt requested an informative, professional article that explains the learning experience clearly.

The satirical prompt used the same event description and article structure but requested dry humor, irony, and a satirical writing style.

The facts remained unchanged. Only the tone, wording, and framing were different.

**3 tips for a colleague:**
1. **Give AI clear context:** Explain the event, important details, and audience so the article stays relevant and accurate.

2. **Define the tone:** Specify whether the article should be professional, informative, humorous, or satirical to control the writing style.

3. **Verify the output:** Review generated content, check factual accuracy, and never present invented quotations or information as real.
