**Trade Evolution Analysis**

This project analyzes the international trade of steel in Iran using BACI trade data. The code is modular and flexible, allowing analysis for other countries, products, and time periods. It provides data cleaning, visualization, and network analysis of trade flows, as well as cross-country comparison over time.

Features
**Data Input**
Data

Please download and extract the CSV files from the BACI project:

https://www.cepii.fr/DATA_DOWNLOAD/baci/data/BACI_HS92_V202401b.zip


Multiple CSV files represent trade flows between countries across years.

Users can select a year within the study period (1995–2005).

Default focus is Iran and Iron or steel (other than cast iron): seamless casing, tubing, and drill pipe used in oil/gas drilling).

Country codes are merged with names for readable visualization.

**Data Cleaning**

Handles NaN values where trade quantities are missing.

Converts trade quantity strings to numeric values for node sizing.

Steps: identify non-convertible rows → drop invalid rows → reset index → create numeric column.

**Visualization**
Bar Chart

Displays a quick overview of trade flows.

Uses Seaborn for improved aesthetics.

**Network Graph**

Visualizes trade flows to the selected country as a network:

Nodes = countries

Edges = trade flows

Node size = import quantity (default size for import-only countries)

Layout is chosen to reduce overlap, and a fixed seed ensures reproducibility.

Provides insight into the import patterns of the selected product.

**Cross-Country Comparison**

Compares export quantities for the same product between Iran and Turkey over a user-defined time period.

Includes validation of input years and ensures start year < end year.

Filters data during loading to optimize memory usage.

Time series plots highlight trade trends, including the impact of sanctions on Iran in 2010, indicated by a vertical line (optional based on selection).
