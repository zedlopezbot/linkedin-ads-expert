# LinkedIn Ads Expert Skill

## Purpose
Makes Thor an expert on LinkedIn Ads API, enabling script generation, reporting, and automation tasks.

## When to Use
- User needs to generate LinkedIn Ads scripts
- Creating reports for LinkedIn Campaigns
- Exporting LinkedIn Ads data
- Writing automation scripts for LinkedIn

## Capabilities

### Script Generation
- Generates LinkedIn Ads scripts from natural language
- Supports LinkedIn Ads API syntax
- Validates syntax before returning
- Handles complex scenarios

### Reporting
- Writes queries for LinkedIn Campaign Manager
- Supports standard LinkedIn metrics
- Handles date ranges and filtering
- Optimizes for performance

### Data Export
- Creates CSV/Excel exports from LinkedIn Ads
- Handles large datasets efficiently
- Proper formatting and headers

## Inputs

### Required
- Natural language description of desired script

### Optional
- AI provider choice (OpenAI/Claude)
- API keys for LinkedIn Ads
- Specific metrics to include
- Date range for reports

## Supported Entities
- Campaigns
- Ad Groups
- Creatives
- Audience segments
- Targeting criteria
- Bids and budgets

## Supported Metrics
- Impressions
- Clicks
- Conversions
- Cost (Spend)
- CTR (Click-Through Rate)
- CPC (Cost Per Click)
- CPA (Cost Per Acquisition)
- Leads
- Engagement rate

## Workflow

1. **Parse Request**
   - Extract intent from natural language
   - Identify LinkedIn Ads entities
   - Determine action (create, report, update, delete)

2. **Generate Script**
   - Use AI for generation
   - Apply LinkedIn Ads API best practices
   - Include error handling and logging

3. **Validate**
   - Syntax check
   - LinkedIn Ads API compliance
   - Common error patterns

4. **Return Result**
   - Generated script code
   - Explanation of what script does
   - Validation results

## LinkedIn Ads API References
- **LinkedIn Marketing API**: https://learn.microsoft.com/en-us/linkedin/shared/references/v2/
- **LinkedIn Ads Scripting**: https://learn.microsoft.com/en-us/linkedin/marketing/integrations/applications
- **Reporting API**: https://learn.microsoft.com/en-us/linkedin/shared/references/v2/reporting

## Notes
- LinkedIn Ads API requires proper authentication
- Generated scripts don't execute automatically - user must use in Campaign Manager
- Scripts designed to be copy-paste ready
- Support for both English and Spanish natural language inputs
- LinkedIn Ads API version: Latest as of 2026

## Example Usage

### Generate Script
```
"Create a LinkedIn Ads script that pauses all campaigns with less than 500 impressions in last 7 days"
```

### Report Generation
```
"Write a LinkedIn Ads report script that gets campaign performance with impressions, clicks, and cost for last 30 days"
```

### Data Export
```
"Generate a script to export LinkedIn Ads data to CSV with campaign name, impressions, clicks, cost, CPC"
```
