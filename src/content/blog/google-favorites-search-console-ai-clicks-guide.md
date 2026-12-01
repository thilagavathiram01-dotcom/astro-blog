---
title: "Google Favorites Feature and AI Clicks Guide"
description: "How to set up Google Favorites, update the publisher button, and track AI clicks and CTR in Search Console."
pubDate: 2026-12-02T09:00:00
heroImage: "https://images.unsplash.com/photo-1586125674857-4eb86880905d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["google", "tutorials", "how-to"]
noindex: false
---

Google rolled out Favorites on 1 December 2026. The feature merges Preferred Sources from Search with Follows from Discover into one setting. Your choices now apply across Top Stories, AI Overviews, AI Mode, and the Discover feed. Existing selections transfer automatically.

The same day, Search Console gained clicks and click-through rates for generative AI features. Previously the reports showed only impressions. Sites can now compare AI clicks against overall Search performance. Google reports that AI features send billions of clicks to the web each week. Among sites with daily AI impressions, half see a higher CTR from those features than from Search overall.

This guide shows users how to manage Favorites and publishers how to update their button and read the new Search Console numbers. For the earlier Preferred Sources implementation, see our [Add Google Preferred Sources Button](/blog/add-google-preferred-sources-button/) guide.

## What Favorites changes for readers

A Favorite site receives a blue checkmark and label. It appears more often in Top Stories. In AI Overviews and AI Mode the same label marks supporting links for users who selected the site. Discover surfaces more content from followed sources.

Usage of the previous Preferred Sources feature grew more than seven times in 2026. People who select a source are twice as likely to click through. Favorites extends that preference to more surfaces without requiring a second setup step.

Search profiles also expand worldwide. Eligible creators and publishers can claim a profile that surfaces recent articles, videos, and social posts inside Search.

![Laptop showing analytics charts and data visualizations](https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80)

## How readers add or manage Favorites

1. Sign in to a Google account.
2. Open [google.com/preferences/favorites](https://www.google.com/preferences/favorites) (the older /preferences/source path still works during the transition).
3. Search for a domain or creator and select it.
4. Existing Preferred Sources and Discover Follows appear automatically as Favorites.

The preference applies across Top Stories, AI features, and Discover. It does not change rankings for users who have not selected the site.

## Update the publisher button

Google updated the publisher documentation on 1 December. The recommended JavaScript button now reads “Add to favorites.” Sites that already embed the Preferred Sources control should update labels and deeplinks.

Load the library in the head:

```html
<script async src="https://news.google.com/swg/js/v1/publisher.js"></script>
```

Place the button element where readers will see it:

```html
<div google-add-preferred-source-btn></div>
```

The attribute name remains the same for compatibility. The rendered label is now “Add to favorites.” Use `data-theme="dark"` or `data-lang` the same way as before.

For a custom design or when scripts are blocked, use the updated deeplink:

```html
<a href="https://www.google.com/preferences/favorites?q=example.com">Add to favorites</a>
```

Replace `example.com` with your domain. Google notes that only domain and subdomain sites qualify, the same rule as Preferred Sources. To appear as a Favorite inside AI Mode and AI Overviews the property must remain included in Search generative AI features in Search Console.

## New Search Console AI metrics

Open Search Console and navigate to Performance → Search results → Generative AI (or the Discover generative AI report). Clicks and average CTR now appear alongside impressions. Toggle the metrics the same way you do in the main Performance report. Data can be sliced by page, country, device, and date.

Key definitions from Google:

- **Clicks**: times a user clicked a link to your site from a generative AI feature.
- **Impressions**: times links to your site were shown in a generative AI feature.
- **CTR**: clicks divided by impressions.

Query groups are rolling out over the coming weeks inside the Insights report. They cluster similar conversational queries that led to your appearance in AI features. For each group you see impressions and impression share (shown in 20-point ranges once the group exceeds 100 impressions).

Platform properties (YouTube, Instagram, TikTok, X) now receive the same generative AI reports. Property groups, available when an account has related web and platform properties, give a combined view of total clicks and AI performance across the brand.

![Analytics dashboard on a laptop and phone](https://images.unsplash.com/photo-1790614108104-337c880ec536?auto=format&fit=crop&w=800&q=80)

## Practical steps to use the new data

1. Confirm the Generative AI report is visible for your property. It has been available to all sites since 31 August 2026; the click and CTR columns are new as of 1 December.
2. Compare AI CTR with your overall Search CTR for the same period. Google states that half of sites with daily AI impressions see higher CTR from the AI features.
3. Identify pages that receive AI impressions but low clicks. Improve the title, description, or the reason a reader should continue past the AI summary.
4. Watch the Insights query groups once they appear. High impression share on a topic group shows where your content is already present in AI answers; low share points to topics worth covering more directly.
5. If you have verified platform properties, check the same AI metrics for video and social content.
6. Keep the Search generative AI inclusion setting on unless you have a specific reason to opt out. Exclusion removes both impressions and the smaller stream of clicks from AI features.

Nearly a third of clicks from Search AI features go to sites the user has not visited from Search in the past year. That makes AI visibility a discovery channel, not only a repeat-visit channel.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0yVWuJdtCVM"
    title="How to Read Google Search Console's New Generative AI Performance Report"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for publishers

Update any custom “Preferred Sources” badges or copy to “Add to favorites” so the language matches the new feature. Place the button near other follow or subscribe actions. Test both the JavaScript button and the deeplink while signed in.

Export the Generative AI report and the main Performance report for the same date range. Do not add AI impressions on top of total Search impressions; they are already counted in the overall numbers. Use the separate report to isolate the AI slice.

Search profiles are claimable worldwide for eligible creators and publishers. Claiming one gives an additional surface for recent content inside Search.

## Conclusion

Favorites simplifies the way readers stay connected to sites they trust and extends that preference into AI Overviews, AI Mode, and Discover. The same-day Search Console update finally separates AI clicks and CTR from the rest of Search traffic. Update the button label and deeplink, review the new metrics in the Generative AI reports, and compare AI performance with overall Search performance. The data is now available for every verified property.

## Sources

- Google Blog, [Build your audience and measure performance with new Search updates](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/) (1 December 2026)
- Google Search Central, [Deeper insights into your Search generative AI and property group performance in Search Console](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) (1 December 2026)
- Google Search Central, [Guide to Favorites in Google Search for Web Publishers](https://developers.google.com/search/docs/appearance/favorites) (updated 1 December 2026)
