SCOPUS SEARCH TOOL (GOOGLE COLAB)

This tool searches Scopus through the Elsevier Scopus Search API. You can
search by article title, by keywords or by author, apply all Scopus filters,
and save the results to CSV.


STEP 1: CREATE AN ELSEVIER API KEY

1. Open the Elsevier Developer Portal:
   https://dev.elsevier.com/apikey/manage
2. Sign in with your Elsevier account. If you do not have one, register.
3. Click "Create API Key".
4. Enter a label (any name, e.g. Scopus search) and a website URL (any URL,
   e.g. http://localhost).
5. Accept the terms and click "Submit".
6. Copy the API key shown in the list.


STEP 2: CREATE A GOOGLE COLAB ACCOUNT

Google Colab uses a Google account. If you already have a Gmail or Google
account, skip to Step 3.

1. Open the Google account sign-up page:
   https://accounts.google.com/signup
2. Enter your name, date of birth, a new Gmail address and a password, then
   follow the on-screen steps to finish.
3. Open Google Colab and sign in with the new account:
   https://colab.research.google.com


STEP 3: OPEN THE NOTEBOOK IN GOOGLE COLAB

1. Download the notebook scopus_title_search.ipynb.
2. Open Google Colab and sign in with your Google account (Step 2):
   https://colab.research.google.com
3. Click File > Upload notebook.
4. Click Browse, select scopus_title_search.ipynb, and open it.


STEP 4: ENTER YOUR API KEY

In the code cell, find this line near the top:

   API_KEY = "Your Elsevier API key"

Replace Your Elsevier API key with the key you copied in Step 1. Keep the
quotation marks.


STEP 5: RUN THE NOTEBOOK

Click the Run button on the left of the code cell, or press Ctrl+Enter.
The search interface appears below the cell.


STEP 6: SEARCH

1. Mode: choose one option.
   - 1- Search for article title: enter all or part of a title.
   - 2- Search using keywords: enter terms with AND, OR, AND NOT, brackets
     and quotes, e.g.
     (steganography OR "information hiding") AND ("normalizing flow" OR glow)
     The terms are searched in title, abstract and keywords. Do not type
     TITLE-ABS-KEY; it is added automatically.
   - 3- Author Search: enter the last name (and first name or initial), or
     a Scopus Author ID, or an ORCID.
2. Listing: choose Fast (title, volume/pages and DOI only) or Detailed
   (all fields).
3. Show date indexed in Scopus (keyword and author modes, Detailed only):
   tick it to show the date each record was added to Scopus.
4. Filters: open any filter section and tick values or type text. Set each
   filter to "Limit to" or "Exclude". Leave all unticked for no filter.
   "No filter" clears all filters.
5. Click Search. After changing filters, click "Apply filters" to run the
   search again.
6. Click "Save results to CSV" to download the listed records.


NOTES

- Your API key gives full results when used from your university network.
  Outside it, some features may be refused.
- Author profile search may be refused for a personal API key. The tool then
  lists publications by author name. For exact results, use the Author ID or
  ORCID.
- Each API key has a weekly request quota. The indexed-date lookup uses about
  15 requests per record, so use it only when needed.
- Scopus may stop returning results after about the first 5,000 records of
  one query. The tool keeps the records already retrieved and prints a note.
- Keep your API key private. Do not share a notebook that contains your key.
