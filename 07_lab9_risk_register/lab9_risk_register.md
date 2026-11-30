# Lab 9 (Milestone 9): Risk Register

**Project:** WOC Marketing Final Project (Track G: Marketing)
**Team:** Lily McPherson, Kaitlyn Pelt, Chloe Gay
**Used in the deck:** Slide 17, Cybersecurity, Privacy, & Governance

## Purpose

This register lists the most important risks of our recommendation: calculate true customer acquisition cost (CAC) for every channel and shift budget toward the lowest-cost channels, starting with a small pilot on the email newsletter. Each risk is written in business terms, rated for likelihood and impact, and paired with a control that a small marketing team can realistically run.

## Risk Register

| # | Risk | What it means for the WOC | Likelihood | Impact | Control |
|---|------|---------------------------|------------|--------|---------|
| 1 | Wrong CAC numbers | Budget moves to the wrong channel and marketing dollars are wasted | Medium | High | One agreed formula (spend ÷ conversions), checked against the dashboard monthly |
| 2 | Customer privacy | Personal customer data is exposed, which harms trust and creates legal risk | Medium | High | Use channel-level data only, limit access, and put no personal data in AI tools |
| 3 | AI posting errors | A wrong fact or risky claim is published under the WOC's name | Medium | Medium | A person approves every post; unverified facts are marked with bracketed placeholders |
| 4 | Outdated data | Decisions are made on old numbers and the dashboard and app drift apart | Medium | Medium | Refresh the data monthly and name one owner for the refresh |

## Example From Our Own Testing (Risk 1)

Our early Thunkable app build showed a CAC of 668.72 for the email newsletter, but the underlying data gives 2.91 (spend of 172,887.08 divided by 59,486 conversions). We caught the error in testing and fixed the app, which now shows 2.91. This is why the control for Risk 1 is a single agreed formula that is checked every month.

## How This Connects to the Rest of the Project

- **Lab 2 (Milestone 2), Tableau dashboard:** the dashboard is the reference the app's CAC is checked against.
- **Lab 3 (Milestone 3), Thunkable app:** the app is where the wrong CAC appeared and was fixed.
- **Lab 8 (Milestone 8), AI social media assistant:** human approval and placeholders are the controls for Risk 3.
- **Roadmap:** the 30-day phase fixes and verifies CAC (Risk 1), and the 6-12 month phase sets monthly reporting (Risks 1 and 4).
