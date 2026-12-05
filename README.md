# Sentiment Analysis on a Website

Scrapes article text from a list of URLs with Selenium and computes sentiment and readability metrics for each article with NLTK and pandas, writing the results to `output.csv`.

## What it does

For every `URL_ID, URL` row in an Excel input file, the pipeline:

1. Opens the URL in Chrome (Selenium) and extracts the article title and body text (paragraphs, list items, `h2` headings) using hard-coded XPaths.
2. Saves the text to `extracted_text_files/<URL_ID>.txt`.
3. Cleans and tokenizes the text, then computes the metrics below and appends one row to `output.csv`. If no text could be extracted, the row is filled with `NaN`.

### Metrics computed (see `analysis.py`)

- Positive score, negative score (matches against a positive/negative master dictionary)
- Polarity score and subjectivity score
- Average sentence length, average number of words per sentence
- Percentage of complex words (more than 2 syllables), complex word count, Gunning Fog index
- Word count (stopwords removed), syllables per word, average word length
- Personal pronoun count

Syllables are counted with a heuristic `sylco()` function in `helpers/syllables_count.py`.

## Tech stack

Python, Selenium (Chrome), NLTK, pandas, openpyxl.

## Project structure

```
main.py                    # Entry point: orchestrates extraction and analysis
data_extractor.py          # Extractor: Selenium scraping, stopword/dictionary/URL loading
analysis.py                # Analyser: sentiment and readability metrics
constants.py               # Folder and file names used by the scripts
helpers/
  create_file.py           # Creates output.csv header from "Output Data Structure.xlsx"
  syllables_count.py       # Heuristic syllable counter
```

## Prerequisites

- Python 3 and Google Chrome with a matching [chromedriver](https://googlechromelabs.github.io/chrome-for-testing/#stable)
- NLTK tokenizer data (`punkt`); run `python -c "import nltk; nltk.download('punkt')"` if not already installed
- Input data (not included in this repo; the original project links them on Google Drive: <https://drive.google.com/drive/folders/16zZO-UD-6iqN-BT9S88aJ0Qe4rMZydwS>). Place these in the repo root, matching `constants.py`:
  - `Input.txt`: an Excel (`.xlsx`) file with `URL_ID` and `URL` columns (read with `pandas.read_excel`)
  - `StopWords/`: stopword list files
  - `MasterDictionary/`: exactly two files, positive words first and negative words second (as listed by `os.listdir`)
  - `Output Data Structure.xlsx`: its column headers define the columns of `output.csv`

## Installation

```bash
pip install selenium nltk pandas openpyxl
```

(The previous README listed pinned versions, e.g. `selenium==4.16.0`, `nltk==3.8.1`, `pandas==2.2.0rc0`, `openpyxl==3.2.0b1`; use those if you need to reproduce the original environment.)

## Usage

```bash
python main.py
```

Results are written to `output.csv`, and the scraped article texts to `extracted_text_files/`.

## Notes and limitations

- Scraping relies on absolute XPaths for two specific page layouts, so it will only work for pages with that structure.
- `DRIVER_FOLDER_PATH` in `constants.py` is appended to `PATH`; make sure chromedriver is reachable (Selenium Manager may also resolve it automatically).
- The `MasterDictionary` file order and the input file name (`Input.txt` containing Excel data) are assumptions baked into the code.
