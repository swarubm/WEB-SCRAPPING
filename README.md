# Web Scraping with Python

A collection of Jupyter notebooks that demonstrate web scraping with `requests` and `BeautifulSoup`. The examples collect quote and book data from public demo websites and save the results as CSV files.

## Examples

| Notebook | Description |
| --- | --- |
| `001.ipynb` | Downloads the Quotes to Scrape homepage and saves it as `main.html`. |
| `002scrapingquotes.ipynb` | Parses quote text from Quotes to Scrape. |
| `003scraping quoutes with author.ipynb` | Extracts quote text, authors, author links, and tags. |
| `004.ipynb` | Scrapes quotes across ten pages and creates `Quotes4.csv`. |
| `005.ipynb` | Extracts book data from the first page of Books to Scrape. |
| `006.ipynb` | Scrapes all 50 book catalogue pages and creates `books.csv`. |
| `007.ipynb` | An alternative full-catalogue scrape that creates `books7.csv`. |
| `008.ipynb` | Uses `books.csv` to collect category and detailed price information. |
| `009.ipynb` | Joins the book and detail datasets into `final.csv9`. |
| `010wikipedia.ipynb` | Loads the Mahatma Gandhi Wikipedia page with `requests` and `BeautifulSoup`. |

## Data Files

- `Quotes.csv` - collected quote data.
- `Quotes4.csv` - quote data scraped across ten pages.
- `books.csv` - title, rating, price, stock, and link data for 1000 books.
- `books7.csv` - a second copy of the scraped book catalogue.
- `main.html` - saved HTML from the initial requests example.

The `008.ipynb` and `009.ipynb` notebooks also generate `data.csv` and `final.csv9` locally.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- The following Python packages:
  - `requests`
  - `beautifulsoup4`
  - `pandas`
  - `tqdm`

Install the dependencies:

```bash
pip install jupyter requests beautifulsoup4 pandas tqdm
```

## Getting Started

Clone the repository and start Jupyter:

```bash
git clone https://github.com/swarubm/WEB-SCRAPPING.git
cd WEB-SCRAPPING
jupyter notebook
```

Open the notebooks in numerical order to follow the examples from a basic HTTP request to progressively more complete datasets.

Run each notebook from the repository root so relative CSV and HTML paths resolve correctly. The source websites are public demo sites for scraping practice.

## Responsible Use

Review a website's terms and robots policy before scraping it. Use modest request rates, avoid bypassing access controls, and do not collect personal or sensitive data.