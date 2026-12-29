# 60% of HTML Traffic Comes from Bots: What Changes for Your Website

Out of every five HTML pages requested on Cloudflare's network, three are requested by a bot. That comes from its [2026 review](https://blog.cloudflare.com/radar-2026-year-in-review/), published on December 16.

Before you worry, it helps to read the figure carefully. After that, it is worth checking how well prepared your site is.

## What it says exactly

- The **60%** covers only requests for HTML pages, not all internet traffic.
- It is data from Cloudflare's network. Your site may have a very different share.
- On sites with steady traffic, human requests grew **27%** and automated ones **94%**.

In other words, people did not leave. Bots grew much faster.

## Not all bots are the same

Among the bots that identify themselves, Cloudflare separates several kinds:

- **Search engines:** about 19% of those requests in November. They are how people find you.
- **AI training:** about 18%. They collect content to build models.
- **AI agents:** they visit a page because a person asked their assistant something.

The last group is the most interesting. Behind that visit there is someone looking for an answer, even if they never see your design.

## What it means for you

**Your statistics may mislead you.** If you count visits from server logs, a good part may be automated. Do not make decisions without separating that traffic.

**You pay to serve bots.** Every request uses bandwidth and, if the page is generated on the spot, processing too.

**Your content is read without your interface.** If the important text only appears after JavaScript runs, some bots may not see it.

## What you can do

1. **Look at your logs.** Group requests by user agent and find out who visits you most.
2. **Use caching** on pages that rarely change. It is the cheapest way to absorb automated visits.
3. **Set your policy in `robots.txt`.** You can allow search engines and refuse AI training. Remember that [it is a request, not access control](https://www.rfc-editor.org/rfc/rfc9309.html): a bot can ignore it.
4. **Limit the rate** on expensive routes, such as searches or APIs.
5. **Deliver HTML with real content:** clear titles, text and descriptions that do not depend on JavaScript.

## Blocking everything is not the answer

Closing the door on every bot also removes you from search engines and from assistants' answers. For a store, a blog or a portfolio, that can cost more than the traffic it saves.

If you make a living from your content, the decision may be different. What matters is making it on purpose.

## Conclusion

For years we designed sites with a person in front of a screen in mind. Now the first reader is often a program.

You do not need to rebuild your website. Start with something simple: **find out who visits you and decide who you want to serve**.
