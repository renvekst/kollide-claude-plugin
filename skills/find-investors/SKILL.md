---
name: find-investors
description: Find investors for a startup's round. Use when a founder asks which investors fit their round, why an investor fits, who has backed a company, what an investor has backed, or how to approach one investor.
---

Kollide's capital map holds Nordic and European investor firms, each with what the firm has said in public about stage, sector and geography.

1. **Find the fit** with `market_find_investors`. Give it the round's stage, sector and country. Missing round facts are taken from the user's Kollide profile (`market_read_my_profile` shows it).
2. **Explain one firm** with `market_explain_fit` when the user picks an investor. Quote the sentence and the page each reason rests on, as the tool returns them.
3. **Go deeper** when asked: `market_list_portfolio` for what a firm has backed, `market_list_backers` for who has backed a company, and `market_read_outreach_facts` for the facts to write to one investor.
4. **Report firms, never people.** Show reasons with their sources, and say that this is information, not investment advice.
