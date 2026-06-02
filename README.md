# Email-churn-Analysis
## Project Background Overview
Email marketing remains one of the highest ROI digital marketing channels available to businesses globally — returning an average of $36 for every $1 spent according to industry benchmarks. However, the effectiveness of email campaigns is not guaranteed. Poorly timed sends, irrelevant content categories, device incompatibility, and geographic misalignment can all silently erode campaign performance while marketers remain unaware of the patterns driving subscriber loss.

The marketing team had several concerns:
* Open rates and click rates were fluctuating across campaigns.
* Certain regions appeared to have higher unsubscribe behavior.
* Some campaign categories were underperforming.
* Send timing may have influenced user fatigue and disengagement.

The goal of the project was to transform raw email interaction data into actionable marketing intelligence that supports:
* Campaign optimization
* Better audience targeting
* Reduced unsubscribe rates
* Improved engagement
* Higher customer retention

### Business Problem Statement
The organization lacked visibility into:

* Why users unsubscribe
* Which campaigns create the most fatigue
* Which customer segments are disengaging
* Optimal email delivery timing
* Device usage patterns
* Geographic engagement differences

This project provides a data-driven framework for improving campaign ROI and customer experience.
## Data structure Overview
The dataset appears to contain campaign interaction and customer engagement metrics. It was analysed using Db browser for sqlite and was visualized using excel.
| Column Name        | Description                   |
| ------------------ | ----------------------------- |
| customer_id        | Unique customer identifier    |
| campaign_id        | Unique campaign identifier    |
| email_category     | Campaign type                 |
| region             | Geographic customer region    |
| device_type        | Desktop, Mobile, Tablet       |
| send_hour          | Hour campaign was sent        |
| open_status        | Whether email was opened      |
| click_status       | Whether email was clicked     |
| unsubscribe_status | Whether customer unsubscribed |
| signup_date        | Customer registration date    |
| unsubscribe_date   | Date user unsubscribed        |
| engagement_score   | Calculated engagement metric  |

## Executive Summary
The Email Campaign Dashboard reveals a campaign operation achieving strong achievement of the funnel engagement — with a 59.7% open rate that significantly exceeds the industry average of approximately 21% and also an 18.1% click rate that comfortably surpasses the industry benchmark of around 2.5%. These headline numbers suggest the email list is highly engaged and the subject lines and content are generating strong initial interest.
However, the 1,296 total unsubscribers signals a meaningful and measurable subscriber loss problem that warrants serious strategic attention. The unsubscribe pattern is not random — it clusters systematically by region, send hour, device type, and content category in ways that reveal specific, correctable operational failures rather than general audience disinterest.
The most urgent finding is the geographic concentration of unsubscribes in Asia at 32.0% — the highest of all four regions — suggesting a timing, localisation, or content relevance issue specific to Asian subscribers that is not being addressed in the current campaign configuration. The send hour analysis reveals a volatile unsubscribe curve across the day with identifiable peak-risk windows that should inform immediate scheduling changes. The category analysis shows promotional content generating the highest unsubscribe rate at 5.4% — a finding with direct implications for how frequently and how aggressively promotional emails should be sent. The device distribution showing near-equal thirds across desktop, mobile, and tablet raises important questions about whether the email template is optimised equally well across all three device experiences.
The most strategically significant finding sits in the signup-to-unsubscribe timeline chart — the steep early dropout curve showing the majority of unsubscribes occurring within the first 150 days after signup indicates a critical onboarding failure. The campaign is acquiring subscribers it cannot retain through the earliest and most vulnerable phase of the subscriber relationship.

### Insight deep dive
- Unsubscribe Rate by Region: Asia Leading at 32.0%

The chart shows Asia at 32.0%, North America and Europe tied at 30.4%, and South America lowest at 28.2%. The range across all four regions is only 3.8 percentage points — suggesting the unsubscribe problem is broadly distributed geographically rather than isolated to one market. This unsubscribe rate maybe as a result of email consumption patterns including different peak engagement hours, sensitivity to send frequency, and content tone preferences. If the campaign is being sent at a single global time without timezone adjustment, Asian subscribers are disproportionately likely to receive emails at inconvenient local hours.

- Summary of Unsubscribes After Signup: Critical Early Dropout Curve

The first bucket covering days 1 to 50 shows 99 unsubscribers. The 51–99 day bucket jumps to 113. The 99–148 day bucket peaks at 130. The 148–197 day bucket shows 123 — and from the 197–246 day bucket onward the numbers drop progressively and steeply, falling from 110 down through 101, 105, 87, 42, 49, 33, 16 to just 4 unsubscribers in the final bucket covering days 589 to 638.This right-skewed distribution with a pronounced early peak reveals that the campaign loses the majority of its unsubscribers within the first six months of the subscriber relationship — and the heaviest dropout occurs between 51 and 197 days after signup. This is the critical onboarding and early nurture window where subscribers are forming their long-term opinion of the brand's email communications. The fact that dropout peaks here rather than flattening suggests the welcome sequence and early nurture content is either too frequent, too promotional, insufficiently personalized, or misaligned with what subscribers expected when they signed up.

- Comparing Average Unsubscribes by Send Hour: Volatile Risk Windows

The line chart plotting average unsubscribes against send hour from 7am to 8pm shows a notably volatile pattern with multiple peaks and troughs rather than a smooth curve. This volatility brings an insight itself. It indicates that send timing has a real and measurable impact on unsubscribe behaviour and that the current campaign is not consistently sending at optimal times. Visible peaks in unsubscribes appear at approximately 10am, 15pm, and 18pm — hours that correspond to classic high-traffic email moments when inboxes are crowded and subscribers are most likely to feel overwhelmed and clean out subscriptions they no longer want. The troughs appearing around 14pm and 17pm suggest these windows generate lower unsubscribe rates and may represent safer send times for the campaign's audience.

- Unsubscribe Rate by Device: Near-Equal Three-Way Split

The donut chart shows desktop at 31.3%, tablet at 29.9%, and mobile at 29.6% — an almost perfectly even distribution across all three device types. At first glance this appears balanced and unproblematic. Analytically however it raises an important question about email template optimisation. Our analysis shows near-equal unsubscribe rates across all devices. If mobile rendering were broken, mobile opt-outs would spike. Because they match desktop trends, we can rule out technical design flaws. This strongly supports our KPI and category findings: subscribers are churning due to content relevance and email frequency, not because of how the email looks on their phones.

- Unsubscribe Rate by Category: Promotion Highest at 5.4%

The horizontal bar chart shows promotional emails generating the highest unsubscribe rate at 5.4%, followed by announcements at 5.3%, re-engagement emails at 4.9%, and newsletters at 4.8%. The data reveals that promotional emails are driving the highest churn, matching global trends of consumer sensitivity to sales-heavy streams. Most notably, re-engagement emails are triggering more unsubscribes (4.9%) than standard newsletters (4.8%). For a campaign designed to win back inactive subscribers, this inverse relationship proves that current win-back efforts are alienating the audience. This strongly suggests that the copy, timing, or incentive architecture of the re-engagement stream needs an immediate review.
## Recommendations
- Implement Timezone-Adjusted Sending for Asian Subscribers

 The 32.0% Asian unsubscribe rate warrants a dedicated geographic segmentation strategy. The campaign should be split into regional  sending schedules so Asian subscribers receive emails during their local peak engagement windows — typically 10am to 12pm local time in major Asian markets — rather than at the sender's local timezone default. Most email marketing platforms support timezone-based sending natively and this change can be implemented without any additional tooling investment.

- Shift Campaign Send Times Away from 10am, 3pm, and 6pm

The send hour analysis identifies these three windows as unsubscribe risk peaks. The campaign should test sending in the 8am to 9am and 1pm to 2pm windows which appear to show lower unsubscribe rates in the chart. A structured A/B test running the current send time against the proposed lower-risk window for a minimum of four weeks would provide statistically reliable guidance for a permanent schedule change.

- Reduce Promotional Email Frequency and Improve Re-Engagement Copy

My data reveals that promotional emails are driving the highest churn, matching global trends of consumer sensitivity to sales-heavy streams. Most notably, re-engagement emails are triggering more unsubscribes (4.9%) than standard newsletters (4.8%). For a campaign designed to win back inactive subscribers, this inverse relationship proves that current win-back efforts are alienating the audience. This strongly suggests that the copy, timing, or incentive architecture of the re-engagement stream needs an immediate review.

- Re-engagement campaign such as giving out discount to targeted campaign
- Reduce email messages to users who are inactive to check their behaviour.
- if unsubscribe rate rises, then it signals poor targeting or email is not engaging
