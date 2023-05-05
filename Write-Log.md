## Code Snippets
5/5
``import requests`
`from bs4 import BeautifulSoup`
`import spacy`
`import sys`
`from readability import Document`

`data_urls = ["https://www.digital-science.com/blog/2020/09/nlp-series-ai-and-peer-review/",`
             `"https://www.digital-science.com/blog/2020/04/nlp-series-nlp-in-academic-writing/",`
             `"https://www.digital-science.com/blog/2020/03/nlp-series-what-is-natural-language-processing/",`
             `"https://www.digital-science.com/blog/2020/04/nlp-series-ai-in-science-promise-challenge-risk/",`
             `"https://www.digital-science.com/news/from-machine-learning-to-improving-publishing-workflows-2020-catalyst-grant-winners/"`
             `]`
             
`headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36'}`

`def get_documents(urls):`
  `documents = []`
  `for url in urls:`
    `response = requests.get(url,headers=headers)`
    `doc = Document(response.content)`
    `text = str(doc.title()) + "\n" + str(BeautifulSoup(doc.summary()).text)`
    `documents.append(text)`
  `return documents`

`# Get documents from the web`
`documents = get_documents(data_urls)`

`def get_documents(urls):`
  `documents = []`
  `for url in urls:`
    `response = requests.get(url,headers=headers)`
    `doc = Document(response.content)`
    `text = str(doc.title()) + "\n" + str(BeautifulSoup(doc.summary()).text)`
    `documents.append(text)`
  `return documents`

`documents = get_documents(data_urls)`

`# Extract NER from documents (Get only people and ORGs)`

`wanted = ['PERSON','ORG']`

`for d in documents:`

    `nlp = spacy.load("en_core_web_sm")`
    `doc = nlp(d)`

    `for ent in doc.ents:`
        `if ent.label_ in wanted:`
            `print(ent.text, ent.label_)`
        `else:`
            `pass`

```

## Potential Blog Posts (or series)
- [[Techie Marketer]]
- 4/11: LinkedIn post - Get started with a small useful app. 
- [My Linkedin Posts](https://www.linkedin.com/company/14404788/admin/notifications/all/)
