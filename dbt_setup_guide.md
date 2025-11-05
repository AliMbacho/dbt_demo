# Complete dbt Setup Guide: From Virtual Environment to BigQuery

This guide walks you through setting up dbt from scratch, including virtual environment creation, package installation, and BigQuery configuration.

## Prerequisites

- Python 3.8+ installed on your system
- Access to a Google Cloud Platform (GCP) project with BigQuery enabled
- Terminal/Command line access

## Step 1: Create Virtual Environment

```bash
# Create a virtual environment named dbt_env
python3 -m venv dbt_env

# Verify the environment was created
ls -la
# You should see a dbt_env/ directory
```

## Step 2: Activate Virtual Environment

```bash
# Activate the virtual environment
source dbt_env/bin/activate

# You should see (dbt_env) at the beginning of your terminal prompt
```

## Step 3: Install dbt Packages

### For BigQuery (Primary Option)
```bash
# Install dbt-core and BigQuery adapter
pip install dbt-core dbt-bigquery
```

### For Local Development (Alternative Option)
```bash
# Install dbt-core and DuckDB adapter (no cloud setup required)
pip install dbt-core dbt-duckdb
```

## Step 4: Verify Installation

```bash
# Check dbt version and available adapters
dbt --version
```

Expected output for BigQuery:
```
Core:
  - installed: 1.10.13
  - latest:    1.10.13 - Up to date!

Plugins:
  - bigquery: 1.10.2 - Up to date!
```

## Step 5: Initialize dbt Project

```bash
# Initialize a new dbt project
dbt init

# Follow the prompts:
# 1. Enter project name (e.g., "my_dbt_project")
# 2. Select database adapter number for BigQuery (usually 1)
```

### BigQuery Configuration Prompts

When initializing with BigQuery, you'll be asked for:

1. **Authentication method**: 
   - Enter `1` for OAuth (recommended for development)
   - Enter `2` for Service Account (for production)

2. **Project ID**: 
   - Enter your GCP project ID (e.g., `my-bigquery-project-123456`)
   - Find this in Google Cloud Console

3. **Dataset**: 
   - Enter dataset name (e.g., `dbt_demo`, `analytics`, `dbt_dev`)
   - This will be created if it doesn't exist

4. **Threads**: 
   - Enter `4` (good default for most cases)
   - Controls parallel execution

5. **Job execution timeout**: 
   - Press Enter for default `300` seconds
   - Increase if you have long-running queries

6. **Location**: 
   - Enter `1` for US multi-region (most common)
   - Enter `2` for EU multi-region
   - Choose based on your data location requirements

## Step 6: Navigate to Project Directory

```bash
# Navigate to your newly created project
cd your_project_name

# Verify dbt_project.yml exists
ls -la
# You should see dbt_project.yml file
```

## Step 7: Test Configuration

```bash
# Test your dbt setup and BigQuery connection
dbt debug
```

### Successful Output Should Show:
```
Configuration:
  profiles.yml file [OK found and valid]
  dbt_project.yml file [OK found and valid]
Required dependencies:
  - git [OK found]
Connection:
  method: oauth
  database: your-project-id
  schema: your_dataset
  location: US
  Connection test: [OK connection ok]

All checks passed!
```

## Step 8: Run Your First dbt Commands

```bash
# Run the example models
dbt run

# Run tests
dbt test

# Generate documentation
dbt docs generate

# Serve documentation (optional)
dbt docs serve
```

## Troubleshooting Common Issues

### Issue 1: "dbt command not found"
**Solution**: Make sure your virtual environment is activated
```bash
source dbt_env/bin/activate
```

### Issue 2: "dbt_project.yml file not found"
**Solution**: Make sure you're in the correct project directory
```bash
cd your_project_name
```

### Issue 3: BigQuery Permission Errors
**Error**: `User does not have bigquery.jobs.create permission`

**Solutions**:
1. **Use your own GCP project**: Create a new project in Google Cloud Console
2. **Get permissions**: Ask project owner for BigQuery Job User role
3. **Switch to DuckDB**: For local development without cloud setup

### Issue 4: Wrong dbt Version Running
**Problem**: Global dbt installation conflicts with virtual environment

**Solution**: Use full path to virtual environment dbt
```bash
# Instead of: dbt run
# Use: 
../dbt_env/bin/dbt run
```

## Alternative: DuckDB Setup (No Cloud Required)

If you want to avoid cloud setup, use DuckDB instead:

### Create DuckDB Profile
```bash
# Create profiles directory
mkdir -p ~/.dbt

# Create profiles.yml for DuckDB
cat > ~/.dbt/profiles.yml << EOF
your_project_name:
  outputs:
    dev:
      type: duckdb
      path: './your_project.duckdb'
      threads: 4
  target: dev
EOF
```

### Test DuckDB Setup
```bash
dbt debug
# Should show: Connection test: [OK connection ok]

dbt run
# Should successfully create models in local DuckDB file
```

## BigQuery Profile Configuration

Your `~/.dbt/profiles.yml` file for BigQuery should look like:

```yaml
your_project_name:
  outputs:
    dev:
      type: bigquery
      method: oauth
      project: your-gcp-project-id
      dataset: your_dataset_name
      threads: 4
      timeout_seconds: 300
      location: US
      job_execution_timeout_seconds: 300
  target: dev
```

## Next Steps

1. **Explore the generated project structure**:
   - `models/` - Your SQL transformations
   - `tests/` - Data quality tests
   - `macros/` - Reusable SQL code
   - `seeds/` - CSV files to load

2. **Create your first custom model**:
   - Add `.sql` files to `models/` directory
   - Use `{{ ref('model_name') }}` to reference other models

3. **Learn dbt commands**:
   - `dbt run` - Execute models
   - `dbt test` - Run data tests
   - `dbt docs generate && dbt docs serve` - Generate and view documentation

4. **Set up version control**:
   ```bash
   git init
   git add .
   git commit -m "Initial dbt project setup"
   ```

## Useful Commands Reference

```bash
# Virtual Environment
source dbt_env/bin/activate          # Activate environment
deactivate                           # Deactivate environment

# dbt Commands
dbt debug                           # Test configuration
dbt run                             # Run all models
dbt run --select model_name         # Run specific model
dbt test                            # Run all tests
dbt docs generate                   # Generate documentation
dbt docs serve                      # Serve docs locally
dbt clean                           # Clean target directory
```

## File Structure After Setup

```
your_project/
├── dbt_project.yml                 # Project configuration
├── profiles.yml                    # Database connection (in ~/.dbt/)
├── models/                         # SQL model files
│   └── example/
├── tests/                          # Custom data tests
├── macros/                         # Reusable SQL macros
├── seeds/                          # CSV files to load
├── snapshots/                      # Snapshot configurations
└── target/                         # Compiled SQL and artifacts
```

---

**Success Indicators:**
- ✅ Virtual environment activated: `(dbt_env)` in terminal prompt
- ✅ dbt installed: `dbt --version` shows version info
- ✅ Project created: `dbt_project.yml` file exists
- ✅ Connection working: `dbt debug` shows "All checks passed!"
- ✅ Models running: `dbt run` completes successfully

You're now ready to start building data transformations with dbt! 🚀