# Question
Your LLM bill suddenly jumps from $4K to $40K because someone added a retry system that resends failed requests 10 times with full context. 
How would you build cost guardrails into an LLM-powered product?

# Anwer:
I would first add proper usage limits like rate limits, token limits, and daily/monthly budget caps so costs cannot grow uncontrollably. 

Then I would fix the retry system by limiting retries and avoiding sending the full context again and again. I’d also track token usage, API costs, latency, and model usage for every request so we can quickly detect abnormal spikes. 

Another important step is using smaller and cheaper models for simple tasks, while reserving larger models only for complex reasoning. 

I would also optimize prompts by trimming unnecessary chat history, summarizing conversations, and caching repeated responses. 

Finally, I’d set up real-time monitoring and alerts for unusual traffic or retry storms. 

In my opinion, building LLM products is not only about accuracy, it’s also about reliability, observability, and cost efficiency.