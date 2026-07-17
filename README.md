# Snowflake – GitLab Integration Guide

## Purpose
This document outlines the complete workflow for integrating Snowflake with GitLab using Snowflake-native Git repository support and automated CI/CD pipelines. It is designed for Data Team engineers who understand Snowflake fundamentals and need controlled Git access for development and deployment workflows.

## Prerequisites

- Snowflake account with Git integration feature enabled
- Access to a GitLab repository with maintainer permissions
- A GitLab technical user (service account) with appropriate repository access
- Snowflake role with sufficient privileges for integration setup
- Snowflake CLI or SnowSQL installed for local development
- Docker image with Snowflake CLI pre-installed for CI/CD (recommended)

---

## Phase 1: Snowflake Repository Setup

### Step 1: Select Database and Schema
Define the target database and schema where secrets and Git objects will reside. This scopes Git-related objects for better management.

```sql
USE DATABASE SYSTEM;
USE SCHEMA PNL;
```

### Step 2: Create a Secret
Create a Snowflake SECRET to securely store GitLab credentials.

```sql
CREATE OR REPLACE SECRET gitlab_project_secret
  TYPE = password
  USERNAME = 'gitlab_service_user'
  PASSWORD = 'your_gitlab_pat_token';
```

**Key points:**
- Credentials are encrypted and stored securely inside Snowflake
- Eliminates hardcoding credentials in code or tools
- This secret will be referenced by both the API integration and Git repository

### Step 3: Verify the Secret
Validate successful creation before proceeding.

```sql
SHOW SECRETS LIKE 'gitlab_project_secret';
```

### Step 4: Create API Integration
Create an API integration that permits Snowflake to communicate with GitLab over HTTPS.

```sql
CREATE OR REPLACE API INTEGRATION gitlab_api_integration
  API_PROVIDER = git_https_api
  API_ALLOWED_PREFIXES = ('https://gitlab.scania.com.cn')
  ALLOWED_AUTHENTICATION_SECRETS = (gitlab_project_secret)
  ENABLED = TRUE;
```

**Key concepts:**
- Restricts outbound access using `API_ALLOWED_PREFIXES` for security
- Explicitly links allowed authentication secrets
- Acts as a security boundary for external communication

### Step 5: Verify API Integration
Confirm the integration is enabled and correctly configured.

```sql
SHOW API INTEGRATIONS LIKE 'gitlab_api_integration';
```

### Step 6: Create Git Repository Object
Create a GIT REPOSITORY object in Snowflake.

```sql
CREATE OR REPLACE GIT REPOSITORY mona_gitlab_repo
  API_INTEGRATION = gitlab_api_integration
  GIT_CREDENTIALS = gitlab_project_secret
  ORIGIN = 'https://gitlab.scania.com.cn/your-group/your-repo.git';
```

**Capabilities:**
- Uses the API integration for outbound HTTPS access
- Uses the secret for authentication
- Points to the GitLab repository URL
- Allows Snowflake to read from and write to the Git repository

### Step 7: Verify Git Repository
Confirm successful creation and connectivity to GitLab.

```sql
SHOW GIT REPOSITORIES;
```

---

## Phase 2: Role & Permission Configuration

### Step 8: Grant Required Permissions
Grant the necessary permissions to the DevOps or Data Team role.

```sql
USE ROLE ACCOUNTADMIN;

-- Grant to the target role (e.g., DEMO_EXE_TASK_ROLE)
GRANT READ ON GIT REPOSITORY mona_gitlab_repo TO ROLE DEMO_EXE_TASK_ROLE;
GRANT WRITE ON GIT REPOSITORY mona_gitlab_repo TO ROLE DEMO_EXE_TASK_ROLE;
GRANT READ ON SECRET gitlab_project_secret TO ROLE DEMO_EXE_TASK_ROLE;
GRANT USAGE ON SECRET gitlab_project_secret TO ROLE DEMO_EXE_TASK_ROLE;
GRANT CREATE GIT REPOSITORY ON SCHEMA SYSTEM.PNL TO ROLE DEMO_EXE_TASK_ROLE;
```

### Step 9: Configure Service User for CI/CD
Create a dedicated Snowflake service user with programmatic access for CI/CD pipelines. **This user should be used for automation, not personal development.**

```sql
-- Create the service user & Grant necessary permissions to manage PATs for this user. Because later you need to create the PAT for this user.
CREATE USER DEMO_SF_SERVICE_USER
  PASSWORD = 'temporary_password_rotate_later'
  DEFAULT_ROLE = DEMO_EXE_TASK_ROLE
  MUST_CHANGE_PASSWORD = FALSE
  COMMENT = 'Service account for GitLab CI/CD integration';
```
```sql
-- Create a Programmatic Access Token (PAT) for the service user
ALTER USER DEMO_SF_SERVICE_USER ADD PAT DEMO_mona_token
  ROLE_RESTRICTION = 'DEMO_EXE_TASK_ROLE'
  DAYS_TO_EXPIRY = 365
  COMMENT = 'CI/CD token for GitLab integration';
```

**Important:** The PAT token value is displayed only once after creation. Copy and store it securely in your GitLab CI/CD variables.

### Step 10: Grant Warehouse Access
Grant the service user's role access to the required warehouse.

```sql
GRANT USAGE ON WAREHOUSE DEMO_DEMO_EXE_TASK_WH TO ROLE DEMO_EXE_TASK_ROLE;
```

### Step 11: Verify Role Permissions
Verify all grants are properly configured.

```sql
SHOW GRANTS TO ROLE DEMO_EXE_TASK_ROLE;
SHOW GRANTS ON USER DEMO_SF_SERVICE_USER;
```

---

## Phase 3: GitLab CI/CD Configuration

### Step 12: Set Up GitLab CI/CD Variables
Add the following masked/protected variables to your GitLab project CI/CD settings:

| Variable Name | Value | Masked | Protected |
|--------------|-------|--------|-----------|
| `SNOWFLAKE_ACCOUNT` | `SCANIA-SCANIA_BI_DEV` | ❌ No | ❌ No |
| `SNOWFLAKE_HOST` | `SCANIA-SCANIA_BI_DEV.snowflakecomputing.cn` | ❌ No | ❌ No |
| `SNOWFLAKE_USER` | `DEMO_SF_SERVICE_USER` | ❌ No | ❌ No |
| `SNOWFLAKE_PASSWORD` | **PAT token value** | ✅ Yes | ✅ Yes |
| `SNOWFLAKE_ROLE` | `DEMO_EXE_TASK_ROLE` | ❌ No | ❌ No |
| `SNOWFLAKE_WAREHOUSE` | `DEMO_DEMO_EXE_TASK_WH` | ❌ No | ❌ No |
| `SNOWFLAKE_DATABASE` | `SYSTEM` | ❌ No | ❌ No |
| `SNOWFLAKE_SCHEMA` | `PNL` | ❌ No | ❌ No |
| `ENV` | `DEV` | ❌ No | ❌ No |

### Step 13: Create GitLab CI/CD Pipeline
Create a `.gitlab-ci.yml` file in your repository:

```yaml
stages:
  - deploy

variables:
  SNOWFLAKE_HOME: "$CI_PROJECT_DIR/.snowflake"

deploy:
  stage: deploy
  image: registry.gitlab.yourdomain.com.cn/pnl/mona:snowdbt  # Pre-built image with Snowflake CLI, you need to built your own image that contains snow-cli. As this image is located in my private repo.
  
  before_script:
    - |
      echo "🔧 Configuring Snowflake connection..."
      mkdir -p ~/.snowflake
      cat > ~/.snowflake/config.toml <<EOF
      default_connection_name = "myconnection"
      
      [connections.myconnection]
      account = "$SNOWFLAKE_ACCOUNT"
      host = "$SNOWFLAKE_HOST" 
      user = "$SNOWFLAKE_USER"
      password = "$SNOWFLAKE_PASSWORD"
      role = "$SNOWFLAKE_ROLE"
      warehouse = "$SNOWFLAKE_WAREHOUSE"
      database = "$SNOWFLAKE_DATABASE"
      schema = "$SNOWFLAKE_SCHEMA"
      EOF
      
    - chmod 0600 ~/.snowflake/config.toml
    - snow connection test  # Validates authentication before proceeding

  script:
    - echo "🚀 Fetching Git repository..."
    - snow git fetch mona_gitlab_repo
    
  rules:
    - if: $CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == "dev"
    - if: $CI_PIPELINE_SOURCE == "schedule"
```

---

## Troubleshooting Common Issues

| Issue | Error Message | Solution |
|-------|--------------|----------|
| **Variable not expanding** | Config contains `$SNOWFLAKE_PASSWORD` literal | Use `<<EOF` not `<<'EOF'` in heredoc |
| **Warehouse not found** | `Object does not exist` | Grant `USAGE ON WAREHOUSE` to the role |
| **Insufficient privileges** | `MODIFY PROGRAMMATIC AUTHENTICATION METHODS` | Grant permissions on the service user |
| **Token expired** | Token invalid | Check expiry: `SHOW USER PROGRAMMATIC ACCESS TOKENS` |
| **Repository fetch fails** | `Authentication failed` | Verify secret has correct credentials |
| **API integration not enabled** | `Invalid API integration` | Run `ALTER API INTEGRATION gitlab_api_integration ENABLED = TRUE;` |

---

## Security Notes

- **Secrets must never be shared outside Snowflake**
- **API integrations should be restricted to required domains only** (e.g., `https://gitlab.scania.com.cn`)
- **Access should be granted to roles, not individual users**
- **Programmatic Access Tokens expire by default** (max 365 days); set calendar reminders for rotation
- **Always use service accounts for CI/CD pipelines**, never personal accounts
- **Never hardcode tokens in repository**; use GitLab CI/CD masked variables
- **Rotate PATs periodically** using the `ALTER USER ... ROTATE PAT` command

---

## Summary: Key Components

| Component | Purpose |
|-----------|---------|
| **SECRET** | Stores GitLab credentials securely |
| **API INTEGRATION** | Allows Snowflake to communicate with GitLab |
| **GIT REPOSITORY** | Defines the Git repository connection |
| **Service User** | Dedicated user for CI/CD automation & PAT|
| **GitLab CI/CD Variables** | Securely store Snowflake credentials |
| **.gitlab-ci.yml** | Defines the CI/CD pipeline |


**Last Updated:** 2026-07-08
```
