<H3>ENTER YOUR NAME: LOGESH.N.A</H3>
<H3>ENTER YOUR REGISTER NO: 212223240078</H3>
<H3>EX. NO.7</H3>
<H3>DATE: 27.08.2026</H3>
<H1 ALIGN =CENTER>Implementation of Text  Summarization</H1>
<H3>Aim: to perform automatic text summarization using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
1. Import the required Python libraries.<br>
2. Read the input text and split it into sentences.<br>
3. Find the frequency of each word, excluding common words.<br>
4. Calculate a score for each sentence using word frequencies.<br>
5. Select the three highest-scoring sentences.<br>
6. Display the selected sentences as the summary.<br>
      
## Program:
```
import re
from collections import Counter

text = """Artificial Intelligence is changing the world.
It helps machines perform tasks that normally require human intelligence.
Machine learning is an important part of artificial intelligence.
It allows computers to learn from data.
AI is used in healthcare, education and transportation."""

sentences = re.findall(r'[^.!?]+[.!?]?', text)
stop = {'the', 'is', 'a', 'an', 'it', 'to', 'of', 'in', 'and', 'from'}
words = re.findall(r'\b\w+\b', text.lower())
freq = Counter(w for w in words if w not in stop)

scores = []
for s in sentences:
    w = re.findall(r'\b\w+\b', s.lower())
    scores.append(sum(freq[x] for x in w if x not in stop))

top = sorted(range(len(sentences)), key=lambda i: scores[i], reverse=True)[:3]

print("Summary:")
for i in sorted(top):
    print(sentences[i].strip())
```
## Output:
<img width="1164" height="583" alt="image" src="https://github.com/user-attachments/assets/79381b46-0485-4ceb-9577-9419e2a23829" />




## Result:
Thus ,the program to perform the Text summarization is executed sucessfully.


