### Teammates
Alejandro Munoz, Kevin Raj, Rafael Alves Moreira, Robert Linhart

# Document for questions
[https://github.com/Alejm16/CSCE-5290-4290/blob/main/ICE-1/QuestionsLab1.docx](Answers)
# Code
### I put everything down below since I wasn't sure what exactly we needed. 
### Link to Code
[https://github.com/Alejm16/CSCE-5290-4290/blob/main/ICE-1/Stoppers.py](Stopper.py)

`import urllib.request
import nltk
nltk.download('stopwords')
from nltk.corpus import stopwords
from bs4 import BeautifulSoup

response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html, "html5lib")
text = soup.get_text(strip=True)

tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')

for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)

freq = nltk.FreqDist(clean_tokens)

for key, val in freq.items():
    if val > 5:
        print(str(key) + ':' + str(val))

freq.plot(10,cumulative =False)
#freq.tabulate(10)`

# Tabulated Data
![Tabulated](https://github.com/Alejm16/CSCE-5290-4290/blob/main/ICE-1/Tabulate.PNG?raw=true)

# Plot 
![Plot Diagram](https://github.com/Alejm16/CSCE-5290-4290/blob/main/ICE-1/Stopper.png?raw=true)

#