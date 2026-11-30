# The Technical SEO Checklist I Use on Every Site

Technical SEO is the check that Google can crawl your site, index the right pages, and load them fast on a phone. I run the same checklist on every site I build or audit: crawl access, indexing, site structure, speed, mobile, titles and schema, internal links, and readiness for AI search tools.

This is the exact pass I run, in the order I run it. Every tool named here is free. A small site takes me an hour or two for the checking part; the fixes take longer, and the checklist tells you which ones matter first.

## Can Google crawl and index the site?

A page Google cannot reach cannot rank, so this section comes first. I open the robots.txt file and confirm it blocks only private areas like the admin folder, never the public pages or the CSS and JavaScript the pages need to render. Then I check the XML sitemap: it exists, it loads, and it lists only live pages that return a success code.

Next I open Google Search Console, which every site owner should claim because it is Google's own report on your site. In the Pages report I look for indexed pages that should not be there and important pages marked as excluded. I confirm each key page has a self-referencing canonical tag, which tells Google "this URL is the original" and stops duplicate versions from splitting your rankings. Last, I type a nonsense address on the domain and confirm the site returns a real 404 page. A site that answers every wrong address with the homepage confuses crawlers and hides broken links.

- [ ] robots.txt blocks admin areas only, never public content
- [ ] XML sitemap loads and lists only live, working pages
- [ ] Search Console claimed, sitemap submitted, Pages report reviewed
- [ ] Every key page returns 200 with a self-referencing canonical
- [ ] A nonsense URL returns a real 404, not the homepage

## Site structure and internal links

Google finds pages through links, and so do your visitors. I map the site and check that every important page sits within three clicks of the homepage. Pages with no links pointing at them are orphans: crawlers find them late or never, and visitors find them only through search.

Anchor text gets a check too. Links that say "click here" or "learn more" tell Google nothing about the target page. I rewrite anchors to describe the destination in a few words, the way you would describe it to a person. Hub pages like a services index should link down to each service, and each service page should link across to its siblings and up to proof, such as a portfolio. My [services page](/services/) follows that hub pattern, and I hold client sites to the same rule.

- [ ] Every important page is within three clicks of the homepage
- [ ] No orphan pages: every page has at least one internal link pointing to it
- [ ] Anchor text describes the target page, never "click here"
- [ ] Hub pages link down to detail pages, and detail pages link back up

## Speed and Core Web Vitals

I run each key page through PageSpeed Insights on the mobile setting and record three numbers. Largest Contentful Paint, the main content appearing, should land within 2.5 seconds. Interaction to Next Paint, the page answering a tap, should stay under 200 milliseconds. Cumulative Layout Shift, content jumping as it loads, should stay under 0.1. Google publishes these thresholds, and they turn "the site feels slow" into a list of named faults.

The usual causes are consistent: images far larger than the space they fill, video that loads before anyone presses play, and long lists of plugins or apps each adding files to every page. I fix weight first, because it lifts all three scores at once. This checklist pairs with the deeper speed routine in my speed post, and speed is a standing part of my [SEO service](/seo/) for client sites.

- [ ] PageSpeed Insights mobile test run on every key page
- [ ] LCP within 2.5s, INP under 200ms, CLS under 0.1
- [ ] Images resized and compressed, video loads on demand
- [ ] Page caching on, unused plugins and apps removed

## Mobile, HTTPS, and the basics

More than half of small business visits arrive on phones, so I test the site the way customers use it. I open every key page on a real phone and check that text reads without zooming, buttons take a tap without precision aiming, and no popup covers the content with no way to close it.

Then the security basics. The whole site should load over HTTPS, with the padlock showing on every page, and the plain HTTP version should redirect to it. Mixed content warnings, where one insecure file loads on a secure page, break the padlock and scare browsers into warning your visitors. Both faults are host-level fixes, and both are common on older sites that grew without a routine.

- [ ] Every page readable and tappable on a real phone
- [ ] HTTPS on every page, HTTP redirects to it, no mixed content warnings
- [ ] No popup blocks the content without a clear close button

## Titles, meta descriptions, and schema

Each page needs one job and one clear label. I check that every page has a unique title tag that names the page's topic, one H1 heading, and a meta description that sells the click in about 155 characters. Duplicate titles across pages tell Google the pages compete with each other, and I find them most often on service pages built from one template.

Schema markup is the last item in this section. It is structured data in the page code that states facts about your business in a format search engines read directly: your name, what you offer, and answers to common questions. I add Organization and WebSite schema sitewide, Service schema on service pages, and FAQ schema where a page answers real questions. None of it shows on the page. It shows in how accurately Google and AI tools describe you.

- [ ] Unique title and one H1 on every page
- [ ] Meta descriptions written per page, around 155 characters
- [ ] Organization and WebSite schema valid sitewide
- [ ] Service and FAQ schema where the page earns it

## Readiness for AI search

Buyers now ask ChatGPT and similar tools for recommendations, and those tools read your site with their own crawlers. I check that AI crawlers are not blocked by accident at the host or firewall, because a block meant for spam bots can catch them too. I also publish an llms.txt file, a plain text summary that lists my pages and services for AI tools to read.

The deeper rule is quotable facts. An AI tool recommends businesses it can describe: what you sell, who it suits, how contact works. Pages that state those facts in plain sentences get quoted. Pages written in slogans do not.

- [ ] AI crawlers allowed, checked with a test fetch
- [ ] llms.txt published and listing services and contact details
- [ ] Each service page states what it is, who it suits, and how to start

## How often I run this checklist

I run the full pass at launch, after any redesign, and once a quarter after that. Between passes, I glance at Search Console monthly for new warnings. Sites drift: a plugin update changes a template, a new page ships without internal links. The quarterly pass catches drift while it is still cheap to fix.

## FAQ

### How long does a technical SEO check take?

The checking pass on a small site takes me one to two hours. Fixes vary: a missing sitemap or a duplicate title takes minutes, while a slow template or a broken site structure can take days. The checklist exists to sort the minutes from the days before you spend anything.

### Can I run this checklist myself?

Yes. Search Console and PageSpeed Insights are free, and most items above need patience more than code. The fixes are where a developer helps: canonical faults, schema, caching, and template-level speed problems sit inside the site's machinery.

### Does technical SEO improve rankings on its own?

It removes the faults that hold rankings back. A crawlable, fast, well-linked site lets your content compete; the content and your reputation across the web do the ranking. Technical work is the foundation, and foundations do not win races alone.

### What is the most common problem you find?

Two faults tie. Pages nobody links to, which Google then finds late or ignores. And media far heavier than it needs to be, which slows every page it touches. Both are cheap to fix once the checklist names them, and both hide in plain sight for years.

## Want this run on your site?

Send me your website address and I will run this exact checklist on it, then report what passes, what fails, and what each fix involves. No obligation and no jargon in the report. Reach me through my [contact page](/contact/).
