# Project Budget

**Agreement**: Munera pays for licenses and creates accounts for team members

## Cost Estimation Overview

### 1. Cloud Infrastructure Costs (Google Cloud Platform)

Estimate by David: This project is an excellent candidate for a serverless architecture, which keeps costs low and scales automatically.

#### GCP Services Cost Breakdown

| Service | Estimated Monthly Cost | Notes |
|---------|------------------------|-------|
| Cloud Run (Parsing Service) | $0-50/month | Free tier for development; $20-50/month for production with 10,000 documents processing |
| Cloud Functions (Scraping Trigger) | <$5/month | Large free tier, negligible costs |
| Cloud Storage | ~$1/month | For storing 50 GB of raw and processed documents |
| **Potential Major Cost**: Google Cloud Vision API | ~$15/month | For OCR processing of 10,000 pages at $1.50 per 1,000 pages |

#### Scaling Considerations

- **Architecture Design**: The system is designed to scale horizontally
- **Adding New Cities**: Requires creating a new CityPlugin and scraping configuration without re-architecting the core system
- **Load Management**: Cloud Run automatically scales container instances based on incoming requests
- **Cost Scaling**: Costs will scale linearly with the number of documents processed

#### Licensing and Account Management

- Munera has an existing agreement with Google Cloud
- Company will create and manage cloud service accounts for the team

### 2. Development Tools and Services

| Tool | Purpose | Cost |
|------|---------|------|
| GitHub Premium | Version control | $4 USD/user/month |
| VS Code | Development IDE | Free |
| Docker | Containerization | Free |
| SonarCloud | Code quality | Included in company plans |
| CodeCov | Code coverage | Free (open source) |
| Testing tools | QA | Free (pytest) |

**Total Development Tools**: $672/year

### 3. AI and Machine Learning

- **Status**: Currently exploring SLM and Computer Vision options running locally on GCP
- **Priority**: Nice-to-have feature, not critical path
- **Budget**: No quotas or budget allocation yet determined
- **Decision Pending**: Trade-off between operational cost (Cloud Vision API) vs. development effort (Tesseract)

## Risk Management and Cost Control

### Cost Overrun Protection

- Hard budget limits set in cloud console
- Automatic service shutdown if limits exceeded
- Pre-approval required for any expenses over $[to be agreed with Munera]

### Alternative Solutions

- **High Cost Scenario**: Scale back to essential services only
- **Contingency Plan**: Prioritize core functionality over nice-to-have features

## Budget Status

- All costs are estimates at this stage
- Actual expenses to be tracked and documented
- Regular budget reviews to be conducted throughout project lifecycle