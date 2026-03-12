# Proposal Template (提案書テンプレート)

## Structure of a Proposal

After the 商談, you send this to the client. It should be clear, concise, and professional.

---

## [Project Name]

### 1. Executive Summary

[2-3 sentences. What will be done and what result is expected.]

> Build an internal AI assistant that allows employees to query company documentation in natural language, reducing information search time by an estimated 70%.

### 2. Current Problem

[What the client told you in the 商談. Use their own words.]

- Employees spend ~X hours/week searching for information in [systems]
- Documents are scattered across [Confluence/SharePoint/etc.]
- New employees take [X weeks] to become productive

### 3. Proposed Solution

[High-level description. Without excessive technical jargon.]

- Chatbot accessible from [Slack/web/Teams]
- Answers questions based on internal documents
- Cites the source of each answer so the user can verify
- Supports Japanese and English

**Tech stack:** [Only if the client is technical]
- Frontend: Next.js
- AI: Claude API (Anthropic)
- Database: PostgreSQL with vector search

### 4. Project Phases

| Phase | Duration | Deliverable |
|------|----------|-----------|
| **Discovery** | 1 week | Data analysis, scope definition |
| **MVP** | 3 weeks | Functional prototype with 50 documents |
| **Validation** | 1 week | Testing with real users, metrics |
| **Production** | 2 weeks | Deploy, integration, documentation |
| **Total** | **7 weeks** | |

### 5. Investment

| Item | Cost |
|---------|-------|
| Development (7 weeks × X h/week × rate) | ¥X |
| API costs (estimated monthly) | ¥X/month |
| Infrastructure (estimated monthly) | ¥X/month |
| **Total setup** | **¥X** |
| **Monthly operational cost** | **¥X/month** |

### 6. Estimated ROI

| Metric | Before | After |
|---------|-------|---------|
| Time searching for information | X h/week/person | X h/week/person |
| New employee productivity | X weeks | X weeks |
| Equivalent cost | ¥X/month | ¥X/month |
| **Estimated savings** | | **¥X/month** |

### 7. Next Steps

1. Confirm scope and data access
2. Kick-off the Discovery phase
3. Weekly progress review

### 8. About Me

[Your background, relevant projects, GitHub links.]

---

## Tips for Proposals in Japan

- **Be formal** — use です/ます体 if writing in Japanese
- **Include a clear timeline** — Japanese companies want to know exactly when
- **MVP first** — propose something small and quick to reduce perceived risk
- **Concrete ROI** — numbers > vague promises
- **Don't sell technology** — sell business outcomes
- **PDF** — the final proposal in PDF is perceived as more professional than a Google Doc

## Sources

- [The Mom Test](https://www.momtestbook.com/) — how to validate ideas with clients
- [Anthropic — Use Case Examples](https://docs.anthropic.com/en/docs/about-claude/use-case-guides)
