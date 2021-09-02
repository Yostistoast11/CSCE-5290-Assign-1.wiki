Welcome to the CSCE-5290-Assign-1 wiki!

#ICE 1
## Caleb Yost, Micheal Moore, Ashlyn Woodward, Taylor King, Jibril Moalim

`
#import libs
from bs4 import BeautifulSoup
import urllib.request
import nltk
from nltk.corpus import stopwords

#parse webpage and create tokens
response = urllib.request.urlopen(/'https://en.wikipedia.org/wiki/SpaceX/')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
#remove stop words
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
#creat freq distrobutions 
freq = nltk.FreqDist(clean_tokens)
`