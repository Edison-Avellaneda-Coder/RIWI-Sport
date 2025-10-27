# analisis_RIWI_Sport_Edison-Avellaneda.ipynb — Sales Analysis Project

This repository contains all the necessary files for performing a complete sales data analysis using PostgreSQL and Python.  
The notebook `analisis_RIWI_Sport_Edison-Avellaneda.ipynb` demonstrates the full analytical workflow: database connection, data extraction, descriptive statistics, visualizations, and business insights.

---

## 📁 Project Structure

```
├── RiwiSport.sql
├── .env                  # Not uploaded to GitHub (must be created manually)
├── analisis_RIWI_Sport_Edison-Avellaneda.ipynb
├── informe_RIWI_Sport.pdf
└── requirements.txt
```

- **`RiwiSport.sql`** — SQL dump file used to recreate the PostgreSQL database.  
- **`.env`** — Environment variables file for database credentials (you must create it manually).  
- **`analisis_RIWI_Sport_Edison-Avellaneda.ipynb`** — Main Jupyter Notebook containing the full analysis.  
- **`informe_RIWI_Sport.pdf`** — PDF report summarizing findings, metrics, and recommendations.  
- **`requirements.txt`** — List of dependencies required to run the project.

> **Note:** The `.env` file is **not included** in the repository for security reasons. You must create it manually as shown below.

---

## 🎯 Project Objective

The objective of this project is to perform a descriptive and business analysis of sales data stored in a PostgreSQL database.  
It includes:
- Data extraction from tables (orders, products, customers, categories, etc.).
- Building analytical datasets for orders and customers.
- Statistical calculations (mean, median, variance, std deviation, IQR).
- Visualizations to identify trends and top performers.
- Business insights and improvement strategies.

---

## 🧩 Dependencies and Environment Setup

It is recommended to use a virtual environment (`venv` or Conda). Example using `venv` on Linux:

```bash
# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Required Dependencies

| Library | Description |
|----------|-------------|
| `pandas` | Data manipulation and analysis |
| `numpy` | Numerical and statistical computations |
| `sqlalchemy` | Database connection and ORM |
| `psycopg2-binary` | PostgreSQL database adapter |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical visualization |
| `python-dotenv` | Environment variable management |

You can also install them manually:

```bash
pip install pandas numpy sqlalchemy psycopg2-binary matplotlib seaborn python-dotenv
```

---

## 🗄️ Database Configuration

The notebook connects to PostgreSQL using environment variables stored in a `.env` file.  
This file must be **created manually** in the root directory of the project.

### Example `.env` file template:

```
DB_USER=your_postgres_username
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database_name
```

> Replace each field with your actual database configuration.  
> Example: if your database name is `riwi_sport`, set `DB_NAME=riwi_sport`.

---

## ⚙️ Connection Setup Example (from the Notebook)

Below is the exact connection code used in the notebook to load environment variables and establish the connection safely:

```python
# Load environment variables (credentials)
load_dotenv()
print("▶️ Starting connection and verification...")

# Initialize the engine to None
engine = None 

try:
    # Read Credentials 
    DB_USER = os.getenv("DB_USER")
    DB_PASSWORD = os.getenv("DB_PASSWORD")
    DB_HOST = os.getenv("DB_HOST")
    DB_PORT = os.getenv("DB_PORT")
    DB_NAME = os.getenv("DB_NAME")

    # Basic credential verification
    if not all([DB_USER, DB_PASSWORD, DB_HOST, DB_NAME]):
        raise ValueError("❌ Error: Missing environment variables. Did you load the .env file correctly?")

    # Create connection engine
    DATABASE_URL = f"postgresql+psycopg2://{DB_USER}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_NAME}"
    engine = create_engine(DATABASE_URL)
    print("✅ Connection established successfully!")

except Exception as e:
    print(f"❌ Connection failed: {e}")
```

---

## 🧱 Restoring the Database

Follow these steps to set up your PostgreSQL database:

1. Ensure PostgreSQL is installed and running.
2. Create a new database:

```bash
createdb -U postgres riwi_sport
```

3. Load the SQL dump into the database:

```bash
psql -U postgres -d riwi_sport -f "RiwiSport.sql"
```

If you prefer using a graphical tool like **pgAdmin**, **DBeaver**, or **Navicat**, open `RiwiSport.sql` and execute it directly within the target database.

---

## 🚀 Running the Notebook

Open `analisis_RIWI_Sport_Edison-Avellaneda.ipynb` in **Jupyter Notebook**, **JupyterLab**, or **VSCode**.

### Important:
- The **first cell** establishes the PostgreSQL connection using environment variables from `.env`.  
- Run the notebook **cell by cell** in order — each step depends on the previous one.
- The analysis includes:
  1. Database connection and table verification.
  2. SQL data extraction and DataFrame creation.
  3. Statistical calculations and KPIs (mean, median, mode, variance, std, IQR).
  4. Visualizations using `matplotlib` and `seaborn` (histograms, boxplots, bar charts).
  5. Business insights and recommendations based on results.

---

## 📊 Outputs and Deliverables

- **Visualizations:** Spending by category, top customers, and product performance.
- **Statistical KPIs:** Central tendency and dispersion measures for orders and customers.
- **Business Insights:** Key findings and actionable recommendations.
- **`informe_RIWI_Sport.pdf`:** Final report summarizing all the analysis and insights.

---

## 🧾 Useful Commands Summary

```bash
# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create and load PostgreSQL database
createdb -U postgres riwi_sport
psql -U postgres -d riwi_sport -f "RiwiSport.sql"
```

---

## 🧾 License

© 2025 Edison Avellaneda.  

