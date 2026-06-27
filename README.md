# base15
import requests
from bs4 import BeautifulSoup

url = "https://basescan.org/txs"

headers = {
    "User-Agent": "Mozilla/5.0"
}

response = requests.get(url, headers=headers)
response.raise_for_status()

soup = BeautifulSoup(response.text, "html.parser")

text = soup.get_text()

for line in text.splitlines():
    if "transactions found" in line.lower():
        print(line.strip())
        break
