# Quickstart Guide: GitHub Analytics ETL Pipeline

## Prerequisites

### System Requirements
- Python 3.11 or higher
- Git (for cloning repositories)
- 1GB free disk space (for SQLite database and output files)

### GitHub API Access
1. Create a GitHub Personal Access Token:
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate new token with `public_repo` scope
   - Save the token securely (you'll need it for configuration)

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd github-analytics-etl
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Initialize Database
```bash
python -m github_analytics init-db
```

## Configuration

### 1. Create Configuration File
Create `config.yaml` in the project root:

```yaml
# GitHub API Configuration
github:
  token: "your_github_token_here"
  base_url: "https://api.github.com"
  rate_limit_delay: 1  # seconds between requests

# ETL Pipeline Configuration
pipeline:
  batch_size: 10  # repositories per batch
  retry_attempts: 3
  output_format: "csv"  # csv, json, or parquet

# Database Configuration
database:
  path: "data/analytics.db"
  backup_enabled: true
  backup_retention_days: 30

# Output Configuration
output:
  directory: "output"
  include_metadata: true
  compress_files: false
```

### 2. Create Repository List
Create `repositories.yaml`:

```yaml
# Repository Lists
lists:
  popular_repos:
    name: "Popular Open Source Repositories"
    description: "High-profile open source projects"
    repositories:
      - owner: "microsoft"
        name: "vscode"
      - owner: "facebook"
        name: "react"
      - owner: "google"
        name: "tensorflow"
      - owner: "microsoft"
        name: "typescript"
      - owner: "facebook"
        name: "react-native"

  my_projects:
    name: "My Projects"
    description: "Personal repositories to track"
    repositories:
      - owner: "your-username"
        name: "your-repo"
```

## Basic Usage

### 1. Run Complete ETL Pipeline
```bash
# Process all repositories in a list
python -m github_analytics run-batch \
  --list popular_repos \
  --start-date 2024-01-01 \
  --end-date 2024-12-19 \
  --output results.csv
```

### 2. Extract Metrics Only
```bash
# Extract metrics without calculating growth rates
python -m github_analytics extract \
  --list popular_repos \
  --date 2024-12-19 \
  --output metrics.json
```

### 3. Calculate Growth Rates
```bash
# Calculate growth rates from existing metrics
python -m github_analytics transform \
  --input metrics.json \
  --periods daily weekly \
  --output growth_rates.csv
```

### 4. Load Data to Database
```bash
# Load metrics and growth rates to database
python -m github_analytics load \
  --metrics metrics.json \
  --growth-rates growth_rates.csv \
  --batch-id 1
```

## Advanced Usage

### 1. Incremental Updates
```bash
# Update only repositories that have changed
python -m github_analytics run-batch \
  --list popular_repos \
  --incremental \
  --since 2024-12-18
```

### 2. Custom Date Range
```bash
# Process specific date range
python -m github_analytics run-batch \
  --list popular_repos \
  --start-date 2024-01-01 \
  --end-date 2024-01-31 \
  --output january_2024.csv
```

### 3. Parallel Processing
```bash
# Process multiple repository lists in parallel
python -m github_analytics run-batch \
  --list popular_repos my_projects \
  --parallel \
  --workers 4
```

## Output Files

### CSV Output Format
```csv
repository,metric_type,date,value,growth_rate_daily,growth_rate_weekly
microsoft/vscode,stargazers,2024-12-19,150000,0.5,2.1
microsoft/vscode,forks,2024-12-19,25000,0.2,1.8
microsoft/vscode,pull_requests,2024-12-19,1200,5.0,15.2
```

### JSON Output Format
```json
{
  "batch_run_id": 1,
  "timestamp": "2024-12-19T10:30:00Z",
  "repositories_processed": 5,
  "repositories_failed": 0,
  "data": [
    {
      "repository": "microsoft/vscode",
      "metrics": {
        "stargazers": {
          "value": 150000,
          "growth_rate_daily": 0.5,
          "growth_rate_weekly": 2.1
        },
        "forks": {
          "value": 25000,
          "growth_rate_daily": 0.2,
          "growth_rate_weekly": 1.8
        }
      }
    }
  ]
}
```

## Database Queries

### 1. Connect to Database
```bash
sqlite3 data/analytics.db
```

### 2. View Repository Metrics
```sql
-- Get latest metrics for a repository
SELECT * FROM Metric 
WHERE repository_id = 1 
ORDER BY date DESC 
LIMIT 10;

-- Get growth rates for stargazers
SELECT * FROM GrowthRate 
WHERE metric_type = 'stargazers' 
AND period_type = 'daily' 
ORDER BY date DESC;
```

### 3. Analyze Trends
```sql
-- Find repositories with highest growth
SELECT r.full_name, gr.growth_rate, gr.date
FROM GrowthRate gr
JOIN Repository r ON gr.repository_id = r.id
WHERE gr.metric_type = 'stargazers'
AND gr.period_type = 'weekly'
ORDER BY gr.growth_rate DESC
LIMIT 10;
```

## Troubleshooting

### Common Issues

#### 1. Rate Limit Exceeded
```
Error: GitHub API rate limit exceeded
Solution: Increase rate_limit_delay in config.yaml or wait for rate limit reset
```

#### 2. Repository Not Found
```
Error: Repository 'owner/repo' not found
Solution: Verify repository name and ensure it's public
```

#### 3. Database Locked
```
Error: Database is locked
Solution: Ensure no other processes are using the database
```

#### 4. Insufficient Disk Space
```
Error: No space left on device
Solution: Clean up old output files or increase disk space
```

### Debug Mode
```bash
# Run with verbose logging
python -m github_analytics run-batch \
  --list popular_repos \
  --debug \
  --log-level DEBUG
```

### Health Check
```bash
# Verify system is working correctly
python -m github_analytics health-check
```

## Performance Tips

### 1. Optimize Batch Size
- Start with batch_size: 10
- Increase to 20-50 for faster processing
- Monitor rate limits and adjust accordingly

### 2. Use Incremental Updates
- Only process repositories that have changed
- Reduces API calls and processing time

### 3. Parallel Processing
- Use multiple workers for large repository lists
- Balance between speed and rate limits

### 4. Database Maintenance
```bash
# Optimize database periodically
python -m github_analytics optimize-db

# Clean up old data
python -m github_analytics cleanup --older-than 90
```

## Next Steps

1. **Set up automated runs**: Use cron jobs or GitHub Actions
2. **Create dashboards**: Use the CSV/JSON output with visualization tools
3. **Add custom metrics**: Extend the pipeline for additional GitHub data
4. **Scale up**: Consider using PostgreSQL for larger datasets
5. **Monitor performance**: Set up logging and alerting for pipeline health

## Support

- **Documentation**: See `/docs` directory for detailed documentation
- **Issues**: Report bugs and feature requests on GitHub Issues
- **Community**: Join discussions in GitHub Discussions
- **Examples**: Check `/examples` directory for sample configurations
