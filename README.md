# Simple-Data-Scraper
import requests
from bs4 import BeautifulSoup

def scrape_website(url):
    """Scrapes titles and links from a given URL."""
    try:
        response = requests.get(url)
        response.raise_for_status()  # Raise an HTTPError for bad responses

        soup = BeautifulSoup(response.text, 'html.parser')
        
        # This is a generic example. You'll need to inspect the target site's HTML.
        titles = soup.find_all('h2')
        links = soup.find_all('a', href=True)

        print(f"Found {len(titles)} titles and {len(links)} links on {url}")
        
        # Example of printing the first few items
        print("\n--- Titles ---")
        for title in titles[:5]:
            print(title.get_text(strip=True))

    except requests.exceptions.RequestException as e:
        print(f"Error during web request: {e}")

if __name__ == "__main__":
    target_url = "https://example.com"  # Replace with the URL you want to scrape
    scrape_website(target_url)
