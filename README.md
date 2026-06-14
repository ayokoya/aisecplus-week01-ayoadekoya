# aisecplus-week01-ayoadekoya
**The Project:** **Map the Threat** - Researching a real-world AI security incident and sharing insights on it.
## Incident Name  
Samsung employees leaking source code into ChatGPT (2023)
## What happened?   
Employees leaked confidential data in under a month by pasting it as input for ChatGPT.
## How did the attack work?   
1. The Samsung data leaks happened because the consumer version of ChatGPT automatically saves everything you type to train its AI model.
2. One engineer uploaded proprietary source code into ChatGPT with the aim of trying to debug an error and optimise the code.
3. Another employee uploaded the recording of a meeting inorder to generate a summary. 
4. Then a third employee uploaded chip manufacturing measurements to get yield calculations.
5. Because Samsung was using the free, public version of ChatGPT, they had no corporate privacy agreements or security controls in place to prevent their data from being stored in OpenAI's servers.
## Threat mapping   
1. **NIST FAMILY Control Family 15 - Personally Identifiable Information Processing and Transparency** which helps protect sensitive data by emphasising privacy and consent.
2. **OWASP LLM02 - Sensitive Information Disclosure** which involves a model revealing data it shouldn'y because it has memeorized and can now reproduce the sensitive data from it's training set.
## What was the impact?   
Proprietary and sensitive Samsung information was stored on an OpenAI server because OpenAI’s terms of service clearly stated that the system saves user chats to train future versions of the AI.
## How could it be prevented?   
1. Employees should be trained on AI data leakage risks
2. Companies should purchase enterprise versions of AI Assistants that include data processing agreements that prohibit training use and limit retention.
## Sources
1. AI Data Leakage - https://ransomleak.com/blog/ai-data-leakage-employees/
2. Whoops, Samsung workers accidentally leaked trade secrets via ChatGPT - https://mashable.com/article/samsung-chatgpt-leak-details
3. OWASP Top 10 for LLM Applications - https://ransomleak.com/blog/owasp-llm-top-10/
4. Samsung Accidentally Leaks Data on ChatGPT- https://www.youtube.com/watch?v=aLzkesBfYWM


