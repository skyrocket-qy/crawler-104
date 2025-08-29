# 104 Job Scraper & Analyzer

## Introduction

This project is a powerful and automated job scraping tool designed to collect, process, and store job postings from [104.com.tw](https://www.104.com.tw/), one of the largest job portals in Taiwan. The system is built to run daily, ensuring that you always have the most up-to-date information on the job market.

The scraped data is meticulously processed and structured, making it ideal for a variety of applications, from data analysis and market research to powering a custom job board.

## Key Features

- **Daily Automated Scraping:** The core functionality of the project is to automatically scrape new job postings from 104.com.tw every day.
- **Comprehensive Data Collection:** It gathers a wide range of data for each job posting, including job titles, company information, job descriptions, required qualifications, and more.
- **Data Processing and Structuring:** The raw scraped data is processed and converted into a structured format, ready for database insertion.
- **Database Integration:** The processed data is seamlessly inserted into a database, allowing for easy querying and analysis.
- **Major-Specific Filtering:** The tool includes functionality to filter and categorize jobs based on academic majors, using a predefined dictionary.
- **Database Initialization:** The project provides scripts to initialize the necessary database tables, making setup a breeze.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies:**
    This project requires Python 3 and the following Python libraries:
    - `requests`
    - `mysql-connector-python`

    You can install them using pip:
    ```bash
    pip install requests mysql-connector-python
    ```

3.  **Database Setup:**
    - Ensure you have a MySQL server running.
    - Create a new database for this project.
    - Use the `.txt` files in the `src/init_table` directory to create and populate the initial tables. The exact schema will depend on your specific database setup, but the text files provide the necessary data for tables like `Applicant`, `corp`, `major`, etc.

## Usage

1.  **Configuration:**
    - In `src/daliyCrawler/main.py`, you need to configure the `data_path` variable to point to a directory where the scraped data will be temporarily stored.
    - The `mjPath` variable in `src/daliyCrawler/main.py` has a hardcoded path. You should update this to the correct path of `majorDict.json` in your project.
    - You will also need to configure the database connection details in the files that interact with the database (e.g., `src/daliyCrawler/insertJob.py`).

2.  **Running the Scraper:**
    To start the daily scraping process, run the `main.py` script:
    ```bash
    python src/daliyCrawler/main.py
    ```
    This will initiate the scraper, which will then retrieve the data, process it, and insert it into your database.

## Project Structure

```
.
├── LICENSE
├── README.md
├── majorDict.json
└── src
    ├── daliyCrawler
    │   ├── crawler.py        # Main web scraping logic
    │   ├── insertJob.py      # Inserts processed data into the database
    │   ├── main.py           # Main script to run the daily cron job
    │   ├── majorDict.json    # Dictionary of majors for job filtering
    │   ├── retrieve.py       # Retrieves and processes scraped data
    │   └── secRetrieve.py    # Secondary data processing and SQL conversion
    ├── init_table
    │   ├── Applicant.txt     # Data for the Applicant table
    │   ├── corp.txt          # Data for the Corporation table
    │   └── ...               # Other table initialization files
    └── temp.py
```

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue if you have any suggestions or find any bugs.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
