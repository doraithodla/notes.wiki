From PySkills

To build a custom Named Entity Recognizer (NER), you can follow the below steps:

1. Collect and label training data: As a first step, you need to collect and label your training data. You can do this manually, or by using tools such as Prodigy, Brat, or Doccano.

2. Prepare the data: Once you have labeled data, you need to prepare it for training. This involves converting the data into a format that can be consumed by a machine learning algorithm such as spaCy. This may involve converting the data into spaCy's training format, which is JSONL.

3. Train the model: After preparing your data, you can train your custom NER model using spaCy. You will need to define the entity labels you want to extract, such as PERSON, LOCATION, ORGANIZATION, etc. and train the model on your labeled data.

4. Evaluate the model: Once you have trained your model, you need to evaluate its performance. For that, you can use spaCy's built-in evaluation functions.

5. Test the model: Finally, you can test the model on new data to see how well it performs.

Here's some sample code to get started:

```
import spacy
from spacy.util import minibatch, compounding

# Load the training data
train_data = [...]

# Load a spaCy pipeline with a blank "en" model
nlp = spacy.blank("en")

# Add the entity recognizer to the pipeline
ner = nlp.create_pipe("ner")
nlp.add_pipe(ner, last=True)

# Add your custom entity labels
ner.add_label("CUSTOM_LABEL_1")
ner.add_label("CUSTOM_LABEL_2")
...

# Train the model
other_pipes = [pipe for pipe in nlp.pipe_names if pipe != 'ner']

with nlp.disable_pipes(*other_pipes):
    optimizer = nlp.begin_training()
    for epoch in range(10):
        random.shuffle(train_data)
        losses = {}
        batches = minibatch(train_data, size=compounding(4.0, 32.0, 1.001))
        for batch in batches:
            texts, annotations = zip(*batch)
            nlp.update(
                texts,  # Batch of texts
                annotations,  # Batch of annotations
                sgd=optimizer,  # Use Adam optimizer
                drop=0.35,  # Dropout rate to prevent overfitting
                losses=losses)
        print("Epoch:", epoch, "Losses:", losses)

# Test the model on new data
doc = nlp("Your text")
for ent in doc.ents:
    print(ent.label_, ent.text)
```
11 Apr, 3:56 pm
