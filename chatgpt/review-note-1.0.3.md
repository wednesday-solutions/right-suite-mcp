Re: guideline 1.1a on v1.0.2.

What Right Suite adds beyond ChatGPT's built-in capabilities: each run is a server-side job (10 to 20 minutes) that builds a panel of 50 to 150 buyer profiles from the audience the user describes and collects a separate reaction from every buyer. The results are counted across the panel: how many buyers would pay the price and the range they accept, objections ranked by how many buyers raised them (with quotes), and fit scores per audience segment or channel. Every run is saved to the user's Right Suite account with the buyer-by-buyer breakdown, so it can be reopened in a later conversation (list_runs, get_report), shared, and rerun after a change to compare. A chat reply cannot produce a persistent, counted panel result or keep it across sessions.

Changes since 1.0.2:
- Listing rewritten to say exactly what a run does and what comes back.
- Test cases now cover a price test, a landing page test, an audience comparison, a cold email test and reopening a saved report.
- The plugin now uses a dedicated endpoint, https://www.rightsuite.co/api/mcp/chatgpt. It exposes only the go-to-market tools: no prediction-market tools, and no credit packs, prices or checkout links in any tool result (guideline 5.1).

The reviewer account has credits for every test case. Tool definitions show as changed because the ChatGPT endpoint has a smaller tool set than the earlier scan.
