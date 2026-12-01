---
title: "How to Use Google Favorites to Personalize Search Results"
description: "Step-by-step guide to Google's new Favorites feature. See more from sites you love in Top Stories, AI Mode, AI Overviews, and Discover."
pubDate: 2026-12-01T20:30:00
heroImage: "https://images.unsplash.com/photo-1791940279125-0dc93cab782c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["google", "tutorials", "how-to"]
noindex: false
---

Google rolled out Favorites on 1 December 2026. The feature merges Preferred Sources from Search with the Follow option in Discover. Your choices now apply across Top Stories, AI Mode, AI Overviews, and the Discover feed. Existing selections transfer automatically.

This guide shows how to add sites, where Favorites appear, and what publishers can do to encourage selections. Usage of the earlier Preferred Sources tool grew more than seven times in 2026. People who set a preferred source are twice as likely to click through to it.

## What Google Favorites Does

Favorites lets you mark publishers or creators you want to see more often. Google surfaces their content with a blue checkmark and “Favorite” label in several places.

- Top Stories carousel in regular Search results
- Supporting links inside AI Overviews
- Results and links inside AI Mode
- Your Discover feed in the Google app

The feature works for domain-level and subdomain-level sites. Subdirectories are not eligible. Any site that publishes fresh content can qualify. You must be signed in to a Google account for the settings to save and sync across devices.

Google updated its developer documentation on the same day. The old Preferred Sources page now redirects to the Favorites guide. Publishers should update button text and links from “Preferred Sources” to “Add to favorites.”

![Person holding a smartphone in front of a laptop](https://images.unsplash.com/photo-1726066012749-f81bf4422d4e?auto=format&fit=crop&w=800&q=80)

## How to Add Favorites on Mobile

Open the Google app or go to google.com in a browser on your phone. Sign in if you are not already.

1. Tap your profile picture in the top right.
2. Select Search personalization.
3. Choose Source preferences (the tool may still show the older name during rollout).
4. Search for a site name or paste its homepage URL.
5. Tick the checkbox next to the site.
6. Confirm. Your choices appear under Your sources.

You can also start from a news-related search. When Top Stories appears, tap the star or cards icon beside the header. The same selection screen opens. Add sites and reload the results.

Preferences sync to the desktop version of Search and to Discover.

## How to Add Favorites on Desktop

Go to google.com and sign in.

1. Click your profile picture.
2. Open Search personalization.
3. Select Source preferences.
4. Type the site name or full domain.
5. Check the box.
6. Click Reload results if you came from a Top Stories view.

Direct link: visit https://www.google.com/preferences/favorites and search for the site. The older /preferences/source path still works while the change rolls out.

There is no stated limit on the number of Favorites you can add. Most early users of Preferred Sources selected four or more.

## Where Favorites Appear and How They Look

A blue checkmark and the word “Favorite” label the source next to its name. In Top Stories you may also see a “From your sources” section. In AI Mode and AI Overviews the same label marks supporting links from your Favorites.

The label does not guarantee every article from that site appears. Google still applies relevance, freshness, and quality systems. You continue to see results from other sources.

If you already followed a creator in Discover or marked a Preferred Source, those choices became Favorites without extra steps. The reverse is also true: a Search preference can influence your Discover feed.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y09ZFxbkGIQ"
    title="Preferred Sources Is Not Just for News Publishers"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Publisher Tools and Why They Matter

Site owners can help readers add them as a Favorite. Google provides three methods in the updated documentation:

- Standard JavaScript button (recommended). Add the publisher.js script and a div with the google-add-preferred-source-btn attribute. The button now reads “Add to favorites,” supports light/dark themes, and can override language.
- Advanced JavaScript for custom designs. Use the SDK to trigger the flow from your own button.
- Deeplink: https://www.google.com/preferences/favorites?q=yourdomain.com. Use this in text links, images, newsletters, or social posts when JavaScript is not possible.

Eligibility requires the domain or subdomain to appear in the Favorites tool. For AI Mode and AI Overviews, the site must also be included in Search generative AI features in Search Console.

Publishers who already embedded the Preferred Sources button should update the visible text and any custom deeplinks. The technical attributes remain compatible during the transition.

If you previously followed our guide on adding the Preferred Sources button, the same two-line HTML approach still works. Update the label to match the new Favorites branding. See [how to add the Google Preferred Sources button](/blog/add-google-preferred-sources-button/).

![Person using a smartphone beside a laptop and coffee](https://images.unsplash.com/photo-1789724919780-173748389fe0?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Add a mix of national, local, and niche sites you already trust. Refresh results after changes to see the effect immediately.

Check the Favorites tool periodically. Sites that stop publishing fresh content may drop out of eligibility.

On Discover, the Favorites setting works alongside the free-text topic controls Google added earlier. Use both if you want tighter control over your feed.

Publishers should place the button near the top of articles or in the site footer so readers notice it. Track clicks from AI features in Search Console; Google notes that nearly a third of those clicks go to sites the user had not visited from Search in the past year.

## Conclusion

Favorites simplifies personalization across Search and Discover. One setting now influences Top Stories, AI Mode, AI Overviews, and your Discover feed. Existing Preferred Sources and Follows migrate automatically, so most people can start seeing results right away.

Try adding three or four sites you read regularly. Watch for the blue Favorite label the next time you search a news topic or open AI Mode. Publishers can embed the updated button or deeplink today to make the choice easier for readers.

## Sources

- Google Search Central: Guide to Favorites in Google Search for Web Publishers (updated 1 December 2026)
- Google Search Help: Preferred Sources in Google Search
- Reports on the 1 December 2026 rollout from 9to5Google, Android Authority, and Search Engine Journal, quoting Google’s announcement that Preferred Sources usage grew more than 7x in 2026 and that users are 2x more likely to click through
- Google Blog posts on Preferred Sources expansion (May and August 2026)
