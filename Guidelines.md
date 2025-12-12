**Prompting Principles**

- **Principle 1: Write clear and specific instructions**
- **Principle 2: Give the model time to “think”**

### Tactics

##### Tactic 1: Use delimiters to clearly indicate distinct parts of the input

- Delimiters can be anything like: ```, """, < >, `<tag> </tag>`, `:`, ---

##### Tactic 2: Ask for a structured output

- JSON, HTML

##### Tactic 3: Ask the model to check whether conditions are satisfied

##### Tactic 4: "Few-shot" prompting

### Principle 2: Give the model time to “think”

##### Tactic 1:

- Specify the steps required to complete a task
- Ask for output in a specified format

Tactic 2: Instruct the model to work out its own solution before rushing to a conclusion

```
text = f"""In a quiet village near Bagan, there lived a boy named Talin. Every morning, he woke before the roosters, climbed the small hill behind his home, and watched the sunrise paint the old temples gold.

But Talin had one question he could never answer:
“Who built all these temples?”

One day, while exploring a small, half-hidden temple, he met an old gardener sweeping fallen leaves. The man’s hair was white, but his eyes were bright like candle flames.

“You’re curious,” the gardener said with a smile.
“Do you want to know who built Bagan?”

Talin nodded eagerly.

The gardener pointed to the temples across the plain, glowing under the morning light.

“Kings built some,” he said. “Monks built some. Rich men, poor men, travelers… but there’s one thing they all had in common.”

“What’s that?” Talin asked.

“They built them with wishes,” the gardener whispered.

Talin frowned. “Wishes?”

“Yes. Every brick held a wish—some wished for peace, some for wisdom, some for a better life for their children. Thousands of people placed their hopes into the earth, and the temples grew from those hopes.”

Talin sat in silence, letting the thought settle inside him like warm sunlight.

“So the temples are made of dreams,” he finally said.

“Exactly,” the gardener replied. “That’s why they still shine.”

The old man finished sweeping and walked away down the path. Talin turned to thank him—
but the gardener was gone.

The temple was empty.

Only the broom leaned against the wall.

Talin stepped outside and looked at the sea of temples stretching across the land. They didn’t just look old anymore. They looked alive.

And when the sun rose the next day, and the next, and the next, Talin felt as if the temples were whispering back to him:

“Dreams don’t disappear. They simply become stronger with time.”"""

prompt = f"""
You will be provided with text delimited by triple quotes. \
Your task is to perform the following actions. \
Use the following format:
Q: Question
A: Answer

The question are:
- Who are speaking in the story? \
- What is the intention of building temple (describe only one word)?
- Determine correct or not if the temple is built by English?
- What do you learn from the story?
\"\"\"{text}\"\"\"
"""
response = get_completion(prompt)
print(response)
```
