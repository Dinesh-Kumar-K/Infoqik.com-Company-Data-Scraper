```markdown
# Infoqik.com Company Data Scraper

This notebook outlines a Python script designed to scrape company data from the infoqik.com website. It leverages libraries like `requests`, `BeautifulSoup`, `pandas`, and `asyncio` for efficient web scraping and data processing.

## 1. Setup and Imports

This section imports all necessary libraries and applies some configurations for asynchronous operations and progress bar display.

```python
#import
import requests
from bs4 import BeautifulSoup
import pandas as pd
import re
from concurrent.futures import ThreadPoolExecutor
from tqdm import tqdm
import time
from io import StringIO
import urllib
import json
import math
import unicodedata

import aiohttp
from aiohttp import ClientSession
import asyncio
import nest_asyncio
import plotly.express as px

# Apply nest_asyncio to allow nested asyncio event loops
nest_asyncio.apply()

# Enable pandas progress bar integration with tqdm
tqdm.pandas()

import datetime

def date_time():
    """Returns the current date and time in a specific format."""
    return datetime.datetime.now(datetime.timezone(datetime.timedelta(hours=5, minutes=30))).strftime("%Y-%m-%d_%H:%M:%S")

print("Libraries imported and configurations applied.")
```

## 2. Input Data Loading

The script starts by loading input data from an Excel file. This file is expected to contain URLs and associated state information for the companies to be scraped.

```python
# Load input data from an Excel file
input_df =  pd.read_excel('/content/drive/MyDrive/Company Projects/nfoqik.com/data/infoqik- input file need to harvest 13-12-2024.xlsx')
print("Input data loaded.")
```

## 3. Data Preparation

The `state` is extracted from the provided URLs, and the relevant columns (`number_of_page` and `state`) are prepared for further processing.

```python
# Extract 'state' from the 'urls' column
input_df['state'] = input_df['urls'].apply(lambda x: x.split('/')[-2])

# Display the DataFrame with the new 'state' column
input_df

# Prepare the input data for scraping: number of pages and state
input_urls = input_df[['number_of_page','state']].values

# Display the first entry of the prepared input data
input_urls[0]
```

The following commented-out lines suggest that there might have been an alternative or previous method for calculating `number_of_page` based on `number_comapny` and a page capacity of 25.

```python
# input_df['number_comapny'] = input_df['card-text'].apply(lambda x: int(x.split(' ')[0].replace(',','')))
# input_df['number_of_page'] = input_df['number_comapny'].apply(lambda x: math.ceil(x/25))
```

## 4. Asynchronous Web Scraping Functions

This section defines asynchronous functions to handle the fetching of web page content and the compilation of multiple requests.

```python
async def fetch(url, session):
    """
    Asynchronously fetches content from a given URL.

    Args:
        url (str): The URL to fetch.
        session (aiohttp.ClientSession): The aiohttp client session.

    Returns:
        tuple: A tuple containing the BeautifulSoup object of the parsed HTML
               and the original URL, or ('None', url) if an error occurs.
    """
    async with session.get(url) as response:
        try:
              res_text  = await response.text()
              soup = BeautifulSoup(res_text, 'html.parser')
              return soup, url
        except Exception as e:
              print(f"Error fetching {url}: {e}")
              return 'None', url

async def compile(urls):
    """
    Compiles and executes asynchronous fetch requests for a list of URLs.

    Args:
        urls (list): A list of URLs to fetch.

    Returns:
        list: A list of responses from the fetch function.
    """
    print(f"Compiling {len(urls)} requests. Starting with: {urls[0]}")
    async with aiohttp.ClientSession() as session:
        tasks = []
        for url in urls:
            task = asyncio.ensure_future(fetch(url, session))
            tasks.append(task)

        responses = await asyncio.gather(*tasks)
        return responses
```

## 5. Parsing Functions

These functions are responsible for extracting specific data points from the scraped HTML content.

```python
def page_parse(soup_data):
    """
    Parses the HTML content (BeautifulSoup object) to extract company details.

    Args:
        soup_data (tuple): A tuple containing the BeautifulSoup object and the URL.

    Returns:
        list: A list of tuples, where each tuple contains company name, CIN,
              company URL, and the state URL. Returns an empty list if no data is found.
    """
    try:
        soup = soup_data[0]
        url = soup_data[1]
        table_rows = soup.find('table', class_="table").find_all('tr')
        data = [(a.text, small.text, a.get('href'), url)
                for row in table_rows
                if (a := row.find('a')) and (small := row.find('small'))]
        return data
    except Exception as e:
        print(f"Error parsing page: {e}")
        return []
```

## 6. Orchestrating the Scraping Process

The following asynchronous functions orchestrate the entire scraping process, from making calls to `compile` to gathering all the results.

```python
async def call_compile(data_item):
    """
    Generates URLs for all pages for a given company and initiates the compilation process.

    Args:
        data_item (list): A list containing [number_of_page, state].

    Returns:
        list: A list of responses from the compile function for all pages of a company.
    """
    num_pages, state = data_item
    urls = [f'https://www.infoqik.com/companies/{state}/registered-list-{d+1}.html' for d in range(num_pages)]
    print(f"Fetching data for state: {state}, starting from page: {urls[0]}")
    data = await compile(urls)
    return data

async def main(data_list):
    """
    The main asynchronous function to process all input data and gather results.

    Args:
        data_list (list): A list of [number_of_page, state] entries.

    Returns:
        list: A nested list containing all scraped responses.
    """
    print(f"Starting main process for {len(data_list)} entries.")
    tasks = [call_compile(d) for d in data_list]
    responses = await asyncio.gather(*tasks)
    return responses
```

## 7. Executing the Scraper

This section demonstrates how to execute the asynchronous `main` function with the prepared input data and then process the collected results.

```python
# Display a sample input entry
input_urls[3]

# Execute the main asynchronous function
# Note: In a Jupyter notebook, you need to use `await` at the top level for async functions.
# If running this in a script, you would use `asyncio.run(main(input_urls))`
print("Executing the scraping process...")
result = await main(input_urls)
print("Scraping process finished.")

# Flatten the list of results
collect_result = [item for sublist in result for item in sublist]

# Display the total number of collected results
print(f"Total items collected: {len(collect_result)}")

# Convert the collected results into a pandas DataFrame
test_out = pd.DataFrame(collect_result, columns=['soup','url'])

# Parse the soup content to extract company details
out_resul_res = test_out[['soup', 'url']].apply(page_parse, axis=1)

# Explode the list of parsed data into individual rows
out_resul_res = out_resul_res.explode()

# Convert the exploded series into a DataFrame and reset index
final_hout = out_resul_res.apply(pd.Series).reset_index(drop=True)
final_hout.columns = ['cmp_name','Cin','url','state_url']

# Extract the state from the state_url
final_hout['state'] = final_hout['state_url'].apply(lambda x: x.split('/')[-2])

# Display the final DataFrame
final_hout
```

## 8. Saving the Output

Finally, the processed and cleaned data is saved to an Excel file with a timestamp in its name.

```python
# Save the final DataFrame to an Excel file
output_filename = f'/content/drive/MyDrive/Company Projects/nfoqik.com/data/All Companies Details Harvested from the infoqik.com Output {date_time()}.xlsx'
final_hout.to_excel(output_filename, index=False)
print(f"Output saved to: {output_filename}")
```
```

---

```md
# Web Scraping Data from infoqik.com

This document outlines the process of scraping company registration data from `infoqik.com` using Python.

## 1. Setup and Imports

First, we import all the necessary libraries. This includes libraries for web scraping, data manipulation, asynchronous operations, and date/time formatting.

```python
#import
import requests
from bs4 import BeautifulSoup
import pandas as pd
import re
from concurrent.futures import ThreadPoolExecutor
from tqdm import tqdm
import time
from io import StringIO
import urllib
import json
import math
import unicodedata

import aiohttp
from aiohttp import ClientSession
import asyncio
import nest_asyncio
import plotly.express as px

nest_asyncio.apply()
tqdm.pandas()

import datetime
def date_time():return datetime.datetime.now(datetime.timezone(datetime.timedelta(hours=5, minutes=30))).strftime("%Y-%m-%d_%H:%M:%S")
```

## 2. Loading Input Data

We load the input data from an Excel file. This file is expected to contain a list of URLs and associated information.

```python
input_df =  pd.read_excel('/content/drive/MyDrive/Company Projects/nfoqik.com/data/infoqik- input file need to harvest 13-12-2024.xlsx')
```

## 3. Extracting State Information

From the 'urls' column in the input DataFrame, we extract the 'state' by splitting the URL.

```python
input_df['state'] = input_df['urls'].apply(lambda x: x.split('/')[-2])
```

## 4. Displaying Input Data

The modified input DataFrame, now including the 'state' column, is displayed.

```python
input_df
```

## 5. Preparing Input for Scraping

We prepare the input data for the scraping process by selecting the 'number_of_page' and 'state' columns and converting them into a NumPy array.

```python
input_urls = input_df[['number_of_page','state']].values
```

## 6. Previewing Input Data

A single entry from `input_urls` is shown to verify the structure.

```python
input_urls[0]
```

## 7. Commented-out Code for Page Number Calculation

The following code blocks were commented out, suggesting they were either not needed for the current execution or were part of an alternative approach for calculating the number of pages.

```python
# input_df['number_comapny'] = input_df['card-text'].apply(lambda x: int(x.split(' ')[0].replace(',','')))
```

```python
# input_df['number_of_page'] = input_df['number_comapny'].apply(lambda x: math.ceil(x/25))
```

## 8. Asynchronous Fetching Function

This asynchronous function `fetch` is responsible for making HTTP GET requests to a given URL using `aiohttp` and parsing the response with `BeautifulSoup`. It returns the parsed `BeautifulSoup` object and the original URL, or 'None' and the URL in case of an error.

```python
async def fetch(url, session):
    async with session.get(url) as response:
        try:
              res_text  = await response.text()
              soup = BeautifulSoup(res_text, 'html.parser')
              # return soup
              return soup, url
        except:
              return 'None', url
```

## 9. Asynchronous Compilation Function

The `compile` function takes a list of URLs and concurrently fetches them using the `fetch` function. It utilizes `asyncio.gather` to run multiple fetch operations in parallel.

```python
async def compile(urls):
    print(urls)
    async with aiohttp.ClientSession() as session:
        tasks = []
        for url in urls:
            task = asyncio.ensure_future(fetch(url, session))
            tasks.append(task)

        responses = await asyncio.gather(*tasks)
        return responses
```

## 10. Page Parsing Function

The `page_parse` function takes a `BeautifulSoup` object (and its associated URL) and extracts specific data from an HTML table with the class "table". It looks for table rows (`<tr>`) and extracts company name, CIN, and URL.

```python
def page_parse(soup):
    try:
        table_rows = soup[0].find('table', class_="table").find_all('tr')
        data = [(a.text, small.text, a.get('href'),soup[1])
                for row in table_rows
                if (a := row.find('a')) and (small := row.find('small'))]
        return data
    except:
        return []
```

## 11. Asynchronous Compilation by State

This function `call_compile` takes data for a specific state (number of pages and state name) and generates a list of URLs to scrape for each page. It then calls the `compile` function to fetch these URLs concurrently.

```python
async def call_compile(data):
    urls = [f'https://www.infoqik.com/companies/{data[1]}/registered-list-{d+1}.html' for d in range(data[0])]
    print(urls[0])
    data = await compile(urls)
    return data
```

## 12. Main Asynchronous Execution Function

The `main` function orchestrates the entire scraping process. It takes the list of input data (each item containing number of pages and state) and creates tasks for each state to be processed by `call_compile`. It then uses `asyncio.gather` to execute these tasks concurrently.

```python
async def main(data):
    tasks = [call_compile(d) for d in data]
    responses = await asyncio.gather(*tasks)
    return responses
```

## 13. Previewing Input Data (Again)

A specific entry from `input_urls` is shown again for reference.

```python
input_urls[3]
```

## 14. Executing the Scraping Process

This line initiates the asynchronous scraping process by calling the `main` function with the prepared `input_urls`. The results are stored in the `result` variable.

```python
result = await main(input_urls)
```

## 15. Flattening the Results

The `result` variable, which is a list of lists of scraped data, is flattened into a single list called `collect_result`.

```python
collect_result = [item for sublist in result for item in sublist]
```

## 16. Checking the Number of Collected Items

The total number of scraped items is printed.

```python
len(collect_result)
```

## 17. Creating an Intermediate DataFrame

The `collect_result` is converted into a pandas DataFrame with columns 'soup' and 'url'.

```python
test_out = pd.DataFrame(collect_result, columns=['soup','url'])
```

## 18. Parsing the Scraped Data

The `page_parse` function is applied to each row of the `test_out` DataFrame to extract structured data from the HTML.

```python
out_resul_res = test_out[['soup', 'url']].apply(page_parse, axis=1)
```

## 19. Exploding the Results

The `out_resul_res` Series, which might contain lists of parsed data per row, is "exploded" to ensure each parsed item becomes a separate row.

```python
out_resul_res = out_resul_res.explode()
```

## 20. Finalizing the Output DataFrame

The exploded results are converted into a DataFrame (`final_hout`), columns are renamed to 'cmp_name', 'Cin', 'url', and 'state_url'.

```python
final_hout = out_resul_res.apply(pd.Series).reset_index(drop=True)
final_hout.columns = ['cmp_name','Cin','url','state_url']
```

## 21. Extracting State from URL

The 'state' is extracted from the 'state_url' column and added to the `final_hout` DataFrame.

```python
final_hout['state'] = final_hout['state_url'].apply(lambda x: x.split('/')[-2])
```

## 22. Commented-out Output to Excel

This line is commented out, indicating that saving to 'output.xlsx' was not performed in this execution.

```python
# final_hout.to_excel('output.xlsx', index=False)
```

## 23. Displaying Final Output DataFrame

The final DataFrame containing all the scraped company details is displayed.

```python
final_hout
```

## 24. Saving the Final Output

The `final_hout` DataFrame is saved to an Excel file with a timestamped filename in the specified directory.

```python
final_hout.to_excel(f'/content/drive/MyDrive/Company Projects/nfoqik.com/data/All Companies Details Harvested from the infoqik.com Output {date_time()}.xlsx', index=False)
```
```