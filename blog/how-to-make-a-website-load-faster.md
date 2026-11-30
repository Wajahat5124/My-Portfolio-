# How I Make Websites Load in Under a Second

A website loads fast when the browser downloads little, waits for nothing it does not need, and paints the visible part first. I get pages under a second by cutting page weight, removing code that blocks rendering, caching finished pages, and testing on a mid-range phone instead of a fast office connection.

One honest note on the target. Under a second describes the first visible content on a decent connection, and I hit it on lean pages. Google grades the full load with Core Web Vitals, and its "good" line for the main content is 2.5 seconds on mobile. My aim is to beat that line with room to spare, because your visitors arrive on connections worse than the test lab's.

## Why does a slow website lose customers?

A slow page loses people before they read a word of your offer. The visitor taps a link, sees a blank or half-built screen, and goes back to the search results or the social feed. You paid for that click with ads, content, or word of mouth, and the page spent it on a loading spinner.

The damage compounds on phones. A desktop on office Wi-Fi hides heavy pages. A phone on a weak mobile signal feels every extra megabyte, and most small business traffic now arrives on phones. If your site only feels fast on your own laptop, it does not feel fast to your customers.

## How I measure speed before changing anything

I start with Google's PageSpeed Insights, which is free and needs no account. I run the mobile test three times and read the median result, because a single run swings with network noise. Then I open the site on a real phone and time the moments that matter: first text on screen, main image visible, buttons responding to taps.

The three numbers I watch are the Core Web Vitals. Largest Contentful Paint (LCP) times the main content and should land within 2.5 seconds. Interaction to Next Paint (INP) times how fast the page answers a tap and should stay under 200 milliseconds. Cumulative Layout Shift (CLS) measures content jumping around as it loads and should stay under 0.1. These thresholds come from Google, and they give the work a finish line instead of a feeling.

Measurement also tells me where the weight sits. PageSpeed lists the largest files and the code that blocks the first paint. I fix in that order, biggest cost first, and I retest after each change. Guessing produces a long afternoon and a page that is still slow.

## Fix one: cut the weight the browser downloads

Images and video cause most of the weight on small business sites. A phone camera photo often arrives at 4000 pixels wide and several megabytes. The page displays it at 800 pixels wide. I resize images to the size the layout shows, convert them to WebP, and compress them until the quality holds at reading distance. A hero image that started at 3 MB usually lands under 200 KB with no visible difference.

Video needs a different trick, and my own homepage is the working example. It carries 18 project videos in one grid. Loading all 18 at once would hand a phone roughly 26 MB before the page settles. Instead, each video shows a light poster image first, and the video file loads only when a visitor scrolls near it. The whole grid costs under 1 MB on first load, and the videos still play the moment someone taps one. When a client sends me a raw 10 MB clip, I compress it before it goes anywhere near a page. The same clip usually leaves my editor at a third of the size.

## Fix two: stop the browser from waiting

A browser pauses rendering when it meets certain CSS and JavaScript files. The page has the content, but the visitor sees white while the browser fetches and reads code. Bloated themes and plugin stacks make this worse, because every add-on ships its own files to every page, used or not.

I cut the queue three ways. I remove plugins and scripts the page does not use. I defer the JavaScript that can wait until after the first paint. I keep the CSS for the top of the page small and load the rest after. Font files get the same treatment: one or two weights, loaded with a fallback text font so words appear at once and swap when the real font lands.

## Fix three: cache pages and serve them from close by

A page rebuilt from a database on every visit will always lose to a stored copy. Page caching saves the finished HTML and serves it directly, which turns a slow build into a fast file delivery. Browser caching adds the second half: repeat visitors keep your images, CSS, and fonts on their device and download only the new content.

A content delivery network (CDN) stores copies of your files in cities near your visitors. A customer in another country then pulls the page from a nearby server instead of your single host. Most hosts and CDN plans include a free tier that covers a small business site, so this fix often costs configuration time and nothing else. This is the same ground I cover in depth on my [SEO services page](/seo/), because Google reads speed as part of technical quality.

## The order I fix things in

I work in a fixed order, because the early fixes buy the most time. First, measure and note the three Core Web Vitals scores. Second, resize and compress the media, which is usually half the page. Third, remove or defer blocking code. Fourth, turn on page caching and a CDN. Fifth, retest on mobile and fix the layout shifts the test reports, usually by setting width and height on images and videos so the browser reserves their space before they load.

This order is the core of the speed work inside my [web development service](/web-development/): build lean, then prove it with the test.

## FAQ

### How fast should a small business website load?

Aim for the main content to appear within 2.5 seconds on a phone, which is Google's "good" threshold for LCP. Lean pages can show their first content in under a second on a good connection. Test on mobile data, because that is where your visitors feel the wait.

### Does website speed affect Google rankings?

Yes. Google uses Core Web Vitals as one ranking signal among many. The larger effect is human: visitors leave slow pages, and a page nobody stays on earns fewer enquiries and fewer links. Speed supports rankings; it does not replace content.

### What is the fastest single fix for a slow website?

Compress and resize your images. On most small business sites I audit, oversized images account for the largest share of page weight, and fixing them needs no code. A free compressor and ten minutes per image-heavy page moves the score more than any plugin.

### Can a WordPress website load in under a second?

Yes, with the right setup. A lean theme, a short plugin list, compressed media, page caching, and a CDN get WordPress pages to a sub-second first paint on good connections. My own site runs on WordPress, and I hold it to the same checks I run for clients.

## Get a number for your site, not a guess

If your website feels slow and you want to know by how much, send me the link. I will run the same checks described here, tell you what the test shows, and quote the fix based on the actual work. You can reach me through my [contact page](/contact/).
