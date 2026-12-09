# Workflow 3: Debugging a Production Incident

## Input
> **User:** "Users are getting 500 errors on the checkout page. Payment service is down."

## Multi-Agent Debugging Flow

### 1. Orchestrator Decomposes
- Gather logs and error traces (`debugger`)
- Review recent code changes (`code_reviewer`)
- Check infrastructure health (`devops_reviewer`)
- Review payment service code (`developer_agent`)
- Analyze performance (`performance_analyst`)
- Security check (`security_auditor`)

### 2. Debugger — Root Cause Analysis
- Identifies payment service crash due to unhandled null in webhook handler
- Provides minimal fix and regression test

### 3. DevOps Reviewer — Infrastructure
- Identifies missing circuit breaker in payment service mesh
- Recommends health check improvements

### 4. Code Reviewer — Validates Fix
- Ensures fix doesn't introduce new bugs
- Suggests additional error handling

### 5. Orchestrator — Synthesizes
- Merges findings into post-mortem report
- Prioritizes fixes by severity
- Creates action items for the team

## Output
- Root cause analysis report
- Minimal code fix with tests
- Infrastructure recommendations
- Post-mortem document
- Prevention action items