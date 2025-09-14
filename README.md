## Fine-tuning on Chats

I made a small attempt to fine-tune a language model (Llama 3.2 1B Instruct) on my chats. I tried to tune the model to emulate my responses, given some previous back-and-forth messages as context.

I am not sure if I followed all the best practices regarding LoRA parameters or how the training data should have been structured. However, I did make a stark observation:

**Don't add emojis to the training data.**

I think because of a few bursts of tokens repeating after every other message, the model gets confused. Once it responds with an emoji, it continues to generate them. Anyway, I think the model performed better overall than I expected, and it can be improved by playing around with the hyperparameter knobs.

To be clear, I did not write the original code. It is a collection of bits and pieces from various guides and tutorials that I found interesting, along with tips from the good folks of stack overflow when I ran into something I didn't understand.

***

The files are structured in the following manner (pun intended):

*   `fine-tuning.ipynb` has the main code to run the fine-tuning process.
*   `running-fine-tuned-model.ipynb` has the code to run the fine-tuned model.
*   `./data/input.txt` stores the training chat data.
*   `./data/chat.txt` stores the context for inference.

Chats for both training and inference are structured in the following manner:

```text
you: how are you?
me: I am good
me: what about you?
....
....
....
```

***

PS: Please ping me if you have any suggestions on how to improve this or if I made any mistakes 🤞🤞.