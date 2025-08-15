# 🌐 Task 1 – Web Scraping

## Objective
Use Python libraries like **BeautifulSoup** or **Scrapy** to extract data from websites, identify relevant datasets, and create a custom dataset for analysis.

## Project Description
In this task, we scraped data from the practice website [Quotes to Scrape](https://quotes.toscrape.com/), extracting quotes and their respective authors.

## Steps Performed
1. Sent an HTTP request to the website using `requests`.
2. Parsed HTML content with `BeautifulSoup`.
3. Extracted quotes (`<span class='text'>`) and authors (`<small class='author'>`).
4. Stored the data in a Pandas DataFrame for further analysis.

## Technologies Used
- Python
- requests
- BeautifulSoup
- pandas

## Sample Output
| Quote | Author |
|-------|--------|
| "The world as we have created it..." | Albert Einstein |
| "It is our choices, Harry..." | J.K. Rowling |
