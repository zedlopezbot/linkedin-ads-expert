# LinkedIn Ads Expert Skill

Makes Thor an expert on LinkedIn Ads API, enabling script generation, reporting, and automation using natural language.

## 🚀 Capabilities

### Script Generation
- **LinkedIn Ads Scripts** from natural language
- **AI Providers**: OpenAI GPT-4 and Anthropic Claude
- **Validation**: Syntax checking
- **Complex scenarios**: Nested loops, error handling, logging

### Reporting
- Generate performance reports
- Campaign and ad group metrics
- Audience insights
- Conversion tracking data
- Time-based analytics

### Campaign Management
- Create, pause, enable, delete campaigns
- Bid adjustments and optimization
- Budget management
- Creative management
- Targeting updates

### Automation Rules
- Performance-based bid adjustments
- Automatic campaign pausing
- Budget pacing alerts
- ROAS optimization
- Creative A/B testing automation

## 📝 Usage

### Generate Script with AI
```
"Generate a LinkedIn Ads script that pauses all campaigns
with less than 50 impressions in the last 7 days"
```

### Performance Report
```
"Create a performance report for all campaigns with clicks,
impressions, and conversions from the last 30 days"
```

### Bid Optimization
```
"Generate an automation script that increases bids by 20%
for ads with a click-through rate above 3%"
```

### Audience Management
```
"Create a script to add audience exclusions for campaigns
with conversion rate below 1%"
```

## 🎯 Supported Entities

- **Campaigns** (Sponsored Content, Message Ads, Dynamic Ads)
- **Ad Groups**
- **Creatives** (Single Image, Video, Carousel)
- **Audiences** (Matched Audience, Lookalike, Interest)
- **Targeting** (Demographics, Job Title, Company, Skills)
- **Bids** (Manual, Auto, Enhanced CPC)
- **Budgets** (Daily, Lifetime)
- **Analytics** (Impressions, Clicks, Conversions)

## 📊 Supported Metrics

- **Engagement**: Impressions, Clicks, CTR, Engagement Rate
- **Video Metrics**: Video Views, 25/50/75/100% Completion
- **Conversions**: Conversions, Cost Per Conversion, Conversion Rate
- **Cost & ROI**: Cost, CPC, CPM, CPL, CPA, ROAS
- **Audience Metrics**: Audience Size, Audience Growth Rate

## 🔄 Workflow

1. **Parse Request**
   - Extract intent from natural language
   - Identify entities (campaigns, ads, audiences)
   - Determine action (create, report, update, delete)

2. **Generate Script**
   - Use AI (OpenAI/Claude) for generation
   - Apply LinkedIn Ads API best practices
   - Include error handling and logging
   - Add comments for complex logic

3. **Validate**
   - Syntax checking
   - API compatibility
   - Common error patterns
   - Return validation status

4. **Return Result**
   - Generated script code
   - Explanation of what the script does
   - Validation results
   - Usage instructions

## ✅ Validation

### Syntax Checks
- Proper function structure
- Correct API usage (LinkedIn Ads API)
- Logging calls for debugging
- Error handling with try/catch
- Iterator patterns (.hasNext(), .next())

### API Compatibility
- Uses LinkedIn Ads API syntax
- Check for deprecated APIs
- Supported operations for latest API version

### Common Errors
- Missing function definition
- Undefined variables
- Empty logging calls
- Incorrect iterator usage
- Missing return statements

## 🔗 API References

- **LinkedIn Marketing API**: https://learn.microsoft.com/en-us/linkedin/marketing/integrations/marketing-integrations-overview
- **LinkedIn Ads API**: https://learn.microsoft.com/en-us/linkedin/shared/references/v2/marketing/reference
- **Reporting API**: https://learn.microsoft.com/en-us/linkedin/marketing/analytics/reporting-api

## 📝 LinkedIn Campaign Manager

The generated scripts are ready for:
https://www.linkedin.com/campaignmanager

Paste directly into the API console or use via LinkedIn's automation tools.

## 🔐 Notes

- AI generation requires API keys (OpenAI or Claude)
- Generated scripts don't execute automatically - user must paste and run
- Scripts are designed to be copy-paste ready
- Error handling and logging included by default
- Natural language support for English and Spanish
- LinkedIn Marketing API: Latest stable version

## 🛠️ Architecture

```
skills/linkedin-ads-expert/
├── SKILL.md                    # Skill documentation
```

## 🚀 Usage Examples

### Example 1: Performance Report
```
"Generate a script that creates a performance report
for all campaigns with metrics for impressions,
clicks, and conversions from the last 30 days"
```

### Example 2: Bid Optimization
```
"Create a script that increases bids by 15% for ads
with a CTR above 2% and ROAS above 3"
```

### Example 3: Audience Exclusion
```
"Generate a script that excludes low-performing audiences
from campaigns with conversion rate below 0.5%"
```

### Example 4: Budget Management
```
"Create a script that alerts when campaigns have spent
80% of their budget with less than 50% of the month elapsed"
```

## 📄 License

Generated with ⚡ by Thor & Paco

## 🤝 Contributions

This skill uses AI generative to create unique scripts according to user needs,
not fixed templates. Each script is different and personalized.
