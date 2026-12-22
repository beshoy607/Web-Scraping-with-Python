# Web Scraping with Python

A university data acquisition project: collect iPhone-related content from Wikinews and Wikipedia in three ways, then explore product data with charts and networks.

![The desktop app showing Wikinews results and a network graph](screenshots/wikinews-search.png)

## What is in it

| File | Contents |
|---|---|
| `phase_1/phase_1.ipynb` | Collecting data by parsing HTML, calling the Wikipedia API and driving a browser with Selenium |
| `phase_1/wikipedia_selenium.py` | The Selenium scraper as a script |
| `phase_2/phase_2.ipynb` | Building the product tables, a price heatmap and network analysis |
| `phase_2/product_networks.py` | Networks of iPhone models and accessories |
| `Final_project.ipynb` | A Tkinter desktop app in the first cell, followed by the project's scraping and analysis code |

The desktop app searches Wikinews and Wikipedia, finds images, and draws charts and NetworkX graphs.

## Run it

```bash
git clone https://github.com/beshoy607/Web-Scraping-with-Python.git
cd Web-Scraping-with-Python
pip install -r requirements.txt
jupyter notebook Final_project.ipynb
```

Run the first cell to open the desktop app. The Selenium parts also need Google Chrome.

## Good to know

- The price and rating charts in the app use randomly generated numbers, and the prices and links between products were entered by hand. They demonstrate the methods; they are not market data.
- Wikipedia allows only a few requests a minute. Cells that make many requests wait when it asks them to, so they can take a minute or two.

## Author

Beshoy Nader, Data Science and AI student at Zewail City
