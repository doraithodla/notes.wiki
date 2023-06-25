Is this turning into a learn log?

Did a little bit of work but mostly reading. Lots of reading to be left. Two things I learned are [[Context Free Grammars]] and  [Probability based context free grammars]]. Need to study more in lot of detail. But a general picture is emerging as to how the text is turning into knowledge. 

Here is my understanding.

1. Text is tokenized
2. Text/tokens are parsed based on rules driven by CFGs and PCFGs.
3. A parse tree is constructed
4. The parsing process depends on prior tagged data which helps in tagging the elements of the tree.
5. The original text is tagged as POS (parts of speech) tagging

There must be a way to verify the accuracy of the tagged data thus. How is it done. Usual supervised machine technique? Human verification.

The roule of deep learning
- Automatic feature extraction 
- Prioritization of features

[[Feature Extraction]] can benefit from removing irrlevant (to the domain) information like punctuation, stopword removal and case folding.

[[Todo - Step by step conversion of raw text to POS tagged text.]]
[[Todo - Step by step conversion of POS tagged text to Named Entities and Relationships]]
[[Question - How is the relationship extracted? Vectorization?]]
[[Todo: Spacy parsers both CFGs and PCFGs]]

