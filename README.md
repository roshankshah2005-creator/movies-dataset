# Movies Genre Analysis App

This Streamlit application provides an interactive platform to analyze and visualize box office performance across different movie genres based on data from [The Movie Database (TMDB)](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata).

## Features

*   **Dynamic Filtering:** Easily select multiple movie genres to compare.
*   **Time Range Selection:** Use the slider to focus on specific time periods (1986–2016).
*   **Data Table View:** A structured, sortable view of gross earnings per genre and year.
*   **Interactive Visualization:** View trends in gross earnings using an integrated, responsive line chart.
*   **Spider-Man Theme:** The UI is stylized with a Spider-Man inspired aesthetic (Red/Blue/Gold).

## Requirements

*   `streamlit`
*   `pandas`

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone (https://github.com/roshankshah2005-creator)
    cd (https://github.com/roshankshah2005-creator/movies-dataset-1)
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the application:**
    ```bash
    streamlit run app.py
    ```

## Data Source

The application utilizes a CSV file (`data/movies_genres_summary.csv`) containing summarized gross earnings by genre and year.
