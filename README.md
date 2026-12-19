# BDMA Assignment 2 — Hotel Booking Analytics
**Radhika Agarwal | Roll No. 075098 | Individual assignment**

## Business questions
1. Which booking segments have the highest cancellation/no-show rate, and which account for the most cancellations? Revenue and reservations manager; July 2015–August 2017 arrivals; valid bookings; ranking floor 500 bookings.
2. Which months and hotels generated the greatest estimated room revenue during 2016? Revenue and operations manager; valid, noncancelled checkouts with positive nights and nonnegative ADR; arrivals in complete calendar year 2016.

## Data and permission
Antonio, N., de Almeida, A., and Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126 (open-access CC BY article; anonymized public data). TidyTuesday source: https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11 . Original CSV:
https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv

Raw file is reproducibly downloaded; data/source_sha256.txt identifies the version used. Cleaned CSV is derived, not synthetic. One source row is a booking. Prepared data retains 119,390 rows (39 fields); country Unknown replaces missing, codes/nulls retained, calendar dates and flags derived. Identical rows cannot establish duplicate bookings without an original ID; retained. See cleaning log and full dictionary.

## Run in Google Colab
Open the included notebook in Google Colab. Run cells in order. Paste your Atlas URI only into the hidden password prompt. The notebook creates hotel_booking_db.hotel_bookings on first insertion. If a pre-existing collection contains different data, choose a fresh collection name at the prompt (do not delete your old data). Follow the output and reconciliation checks; then download generated results ZIP. Never publish credentials.

## Run locally
Install requirements: pip install -r requirements.txt
Run: python run_mongodb.py
Enter URI in the hidden prompt (or set MONGODB_URI securely outside Git). Script downloads original CSV if no --source is given; use --source /path/to/hotels.csv for a copy of the same original. Use --collection hotel_bookings_assignment2 if your existing collection differs.

Alternatively select the imported collection in Atlas/Compass aggregation text editor and paste either complete JSON array from queries/. For mongosh run queries/run_in_mongosh.js after connecting; edit collection name if different. Query 1 groups segments and ranks only large, identified ones; query 2 computes ADR × nights, groups by hotel/arrival month, sorts chronologically.

## Outputs (verified)
Actual pipelines executed on a temporary local MongoDB Community 7.0.24 instance; CSVs and source-vs-MongoDB reconciliation in results/. No private Atlas access was used.
- Documents: 119,390.
- Q1: 119,210 valid bookings and 44,199 cancellations/no-shows (37.08%). Groups 61.11%; Online TA 20,735 cancellations, 46.91% of all flagged cancellations.
- Q2: 35,929 checkouts, 119,390 room nights and 11,666,705.28 estimated room revenue (source currency, assumed EUR). City Hotel: 6,855,611.85; Resort Hotel: 4,811,093.43. Both peak August 2016.
- All group-level counts, rates and revenue match independent Pandas calculations; see reconciliation.json. Local proof is not proof that your own Atlas cluster was updated.

## Model and limitations
One self-contained booking document per row in one collection. _id equals booking_id (1-based source row ID); hotel and category attributes are not foreign keys. No customer identifier or separate dimensions. Indexes support filters by validity/segment and eligibility/year/hotel/month, not guaranteed performance gains. ADR × nights estimates room revenue, not net revenue or cash receipts. Revenue assigned to arrival month, not nights consumed by date. No-show and canceled statuses both map to 1; rate is not causal. One historic year cannot establish future seasonality. Capacities, costs, channel commissions and refunds unavailable. 500-booking floor is a descriptive screen, not significance test.

## Submission
Upload entire assignment2/ folder alongside existing assignment1/ in personal GitHub repository. Submit repository link through LMS. A dashboard is not required for Assignment 2. Review report and explain each query.
Course instructions: https://adityadua.com/BDMA/assignments.html

AI disclosure: ChatGPT assisted with data preparation, MongoDB query design and execution, reconciliation, report drafting and reproducibility checks. The student should independently verify the outputs and be prepared to explain the methods.
