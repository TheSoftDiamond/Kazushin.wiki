# TL;DR

The short answer is that it depends on how factors such as: how many people use it, how often your AI is ran, and any in place cooldowns that you have set, whether or not you need more context, how much conversations you want the bot to remember, and whether or not you need more recent info (GPT 4). See below for my attempt to breakdown this complicated subject and why I can't give a straight answer on how much it costs.

As for the the long answer, it still varies on the cost from instance to instance, and is impossible for me to calculate. we must first understand what a token is and how it is calculated. For that, a token is described as a piece of a word. A token generally corresponds to around 4 text characters for common English text. I.e. 1000 tokens equals around 750 words. OpenAI calculates their prices for their models by the 1000 tokens. Please note that this is only an estimate as token counts can vary, even with the same amount of characters of text in an input/output. 

## Things to note
* GPT-3.5-turbo-1106 costs: $0.0010/1K tokens (Input), $0.0020/1K tokens (Output)
* GPT-4-1106-preview costs: $0.01/1K tokens (Input), $0.03/1K tokens (Output)

* Prompts can be as long as 4095 tokens (gpt-3.5-turbo-1106, gpt-4-1106-preview).

## How the bot runs
As the bot is ran, the following will happen per user when they use the bot:
1. The prompt is passed, with it wrapped in `[{'role': 'system', 'content': ""},`, which is about 12 tokens.
2. The user's prompt gets wrapped in the content: `{'role': 'user', 'content': 'USERNAME said: INPUT'},` (~12 tokens), and then the bot's fetched response is wrapped inside of the content: `{'role': 'assistant', 'content': "OUTPUT"}]` (~11 tokens).
3. Repeat steps 2 every time a user sends a message to the bot. (Clearing the user's last input message and bot last response if the amount of conversations is more than the specified limit of conversations)

# GPT 3.5
## Example Prerequisites
For the GPT 3.5 model example, we will assume the maximum amount of tokens are being passed through input and output, where we assume the following settings in the bot:
* We are using the GPT-3.5-1106 model.
* User's inputs are limited to 500 characters of text (Twitch's Max Character count per message). This will average around 145 tokens.
* Bot's outputs are limited to 210 tokens of text (Default in chat.py)
* Username is USERNAME.
* 10 Conversations as the memory limit.
* We will be using the following prompt, which contains 218 tokens/728 characters:
```
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam lacus leo, luctus quis ipsum ut, ultricies posuere lacus. Aenean pulvinar felis non finibus suscipit. Nam laoreet velit eu convallis blandit. Sed nulla ex, bibendum consequat tortor sed, vulputate blandit nisi. Proin vel sollicitudin arcu, et ullamcorper turpis. Fusce quis quam ut ligula dapibus iaculis. Praesent faucibus, ex nec luctus volutpat, lorem purus cursus felis, vitae euismod leo elit nec felis. Nullam iaculis massa at tempor hendrerit. Nunc euismod fermentum porta. Donec vulputate suscipit eleifend. Duis tincidunt imperdiet diam, vitae pharetra dui. Morbi egestas condimentum sollicitudin. Mauris aliquam nisl erat, in congue mauris finibus accumsan.
```

## The Cost (Estimate)

Input Costs: **Prompt Token Amount @ .0010/1K tokens** + **(~12 Tokens + Input Token Amount for **every** input message @ .0010/1K tokens** + **(~11 Tokens + Bot's Output Message Token Amount) for **every** generated response message @ .0010/1K tokens** (The exception to the output token here is the first time the bot is used, as it won't have retained any output messages yet).
* This is because we feed the prompt, user's inputs, and bot's outputs back into the bot so it retains some basic memory for the user, and then this gets sent to the API every time a user sends a API call.

Output Costs: **Bots Outputted Message Token amount at @ .0020/1K tokens**.
* Even though the bot's outputs will be stored after the first usage, we also have to generate its response from the API every time a user generates a response.

As you can see, describing the bot's costs is a very complicated matter and depends on the several factors listed above at the beginning of this page.

So assuming the bot is ran once (assuming a hypothetical maximum for the input and outputs given our example):
218 Prompt at input costs + (145 Input + 12 tokens) at input costs + (210 tokens for a max output @ output costs), we should expect a cost of about $0.0008 (~$0.01 per GPT4).

As the bot starts to fill its conversation limits (again assuming a hypothetical maximum for the input and outputs given our example):
218 Prompt at input costs + 5 * (145 Input + 12 tokens) at input costs + 5 * (210 Stored Output Message tokens + 11 Tokens) + 5 * (210 tokens for a max output @ output costs), should yield around $0.0042 ($0.0526 for GPT4).

***

So all in all, it's not easy to calculate, and I'm sure I may have messed up my calculations trying to calculate an impossible task. But generally speaking, expect anywhere from a few cents to a few dollars per month, as it depends on your exact setup and limits set in your OpenAI account.





