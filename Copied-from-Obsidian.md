## Progressive Summarization
-
With LangChain, it is not difficult to summarize text of any length. To summarize text with a LLM, there are a few strategies.  
  
If the whole text fits in the context window, then you can simply feed the raw data and get the result. LangChain refers to that strategy as the “stuff“ chain type. Often, the number of tokens contained in the text is larger than the LLM's maximum capacity. A typical strategy is to break down the data into multiple chunks, summarize each chunk, and summarize the concatenated summaries in a final "combine" step. LangChain refers to this strategy as “map-reduce“.  
  
Another strategy is to begin the summary with the first chunk and refine it little by little with each of the following chunks. LangChain refers to this as “refine“. For example here is the prompt template used by LangChain for the Refine step:
8/16 - Must be having this stuff around in many places with many names. But this is easy. 

### Todo: Write the code using the technique above.

## Idea - Interview Agent
Inspired by https://community.openai.com/t/interviewer-agent-rather-than-q-a-agent/320527/2 but more of a job interview agent.

## How is LLaMa possible? 
A paper on my reading list. I keep coming across it but seeing Andre J''s tweet made me moge it up the list. 


## How to get the best out of a hackathon
1. Network. You may meet some cool people during hackathons. 
2. Have a diverse team. Hve a good designer on the team.
3. Don't attend all the talks unless they are going to help you in your hackathon project
4. Good hackathons have plenty of food and snacks. Take your own snacks, just in case
5. Wear comfortable clothes since hackathons involve sitting long hours. 
6. Help others
7. Become part of the hacker community
## The Generative AI Brief 12

## Interview Bot
Retrieval-augmented generation (“RAG”) models combine the powers of pretrained dense retrieval (DPR) and sequence-to-sequence models. RAG models retrieve documents, pass them to a seq2seq model, then marginalize to generate outputs. The retriever and seq2seq modules are initialized from pretrained models, and fine-tuned jointly, allowing both retrieval and generation to adapt to downstream tasks.
https://community.openai.com/t/interviewer-agent-rather-than-q-a-agent/320527

