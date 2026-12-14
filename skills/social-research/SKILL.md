---
name: social-research
description: Use Composio Find Creators to look up public creators, brands and posts on Instagram, TikTok, YouTube, X, Threads, Facebook, Reddit and LinkedIn (profile stats, recent posts and engagement, video transcripts, comments, topic searches, a creator's other accounts) and ads in the Meta, TikTok and Google ad libraries.
---

## Calling the tools

- The plugin may load tools on demand. Load the tools below by their exact names when they aren't already available.
- Use only the tools named in this skill; they cover this plugin's tasks. Don't start a connection flow: these tools need no account beyond the user's Composio sign-in.
- Every call is paid from the user's Composio wallet. Fetch one page at a time, and ask before paging through long lists or looking up many accounts. If a tool reports insufficient balance, say the lookup could not run and stop.
- Pass handles without the @ or a URL. Report the counts the response returns; if a count is missing or negative, say it's unavailable. Public numbers can lag the live app.

## Profiles, posts and transcripts

- Instagram: `SCRAPECREATORS_GET_INSTAGRAM_PROFILE` (`handle`), `SCRAPECREATORS_LIST_INSTAGRAM_USER_POSTS` (`handle`), `SCRAPECREATORS_GET_INSTAGRAM_POST` (`url`), `SCRAPECREATORS_GET_INSTAGRAM_MEDIA_TRANSCRIPT` (`url`, reels under two minutes).
- TikTok: `SCRAPECREATORS_GET_TIKTOK_PROFILE` (`handle`), `SCRAPECREATORS_LIST_TIKTOK_PROFILE_VIDEOS` (`handle`, `sort_by` `latest` or `popular`), `SCRAPECREATORS_GET_TIKTOK_VIDEO` (`url`), `SCRAPECREATORS_GET_TIKTOK_VIDEO_TRANSCRIPT` (`url`, `language`; videos under two minutes; leave `use_ai_as_fallback` off, it costs ten times more).
- YouTube: `SCRAPECREATORS_GET_YOUTUBE_CHANNEL` (`url` or `handle`), `SCRAPECREATORS_LIST_YOUTUBE_CHANNEL_VIDEOS` (`handle`, `sort` `latest` or `popular`; `paid_promotions_only: true` lists sponsored videos), `SCRAPECREATORS_GET_YOUTUBE_VIDEO` (`url`), `SCRAPECREATORS_GET_YOUTUBE_VIDEO_TRANSCRIPT` (`url`, `language` such as `en`).
- X: `SCRAPECREATORS_GET_TWITTER_PROFILE` (`handle`), `SCRAPECREATORS_LIST_TWITTER_USER_TWEETS` (`handle`; X shows mostly popular posts, not the full timeline), `SCRAPECREATORS_GET_TWITTER_TWEET` (`url`), `SCRAPECREATORS_GET_TWITTER_TWEET_TRANSCRIPT` (`url`, videos under two minutes).
- Threads: `SCRAPECREATORS_GET_THREADS_PROFILE` (`handle`), `SCRAPECREATORS_LIST_THREADS_USER_POSTS` (`handle`; only the latest 20 to 30 posts), `SCRAPECREATORS_GET_THREADS_POST` (`url`).
- Facebook: `SCRAPECREATORS_GET_FACEBOOK_PROFILE` (Page or profile `url`), `SCRAPECREATORS_LIST_FACEBOOK_PROFILE_POSTS` (`url`, three posts per page), `SCRAPECREATORS_GET_FACEBOOK_POST` (`url`).
- LinkedIn: `SCRAPECREATORS_GET_LINKEDIN_PROFILE` (profile `url`), `SCRAPECREATORS_GET_LINKEDIN_POST` (`url`), `SCRAPECREATORS_GET_LINKEDIN_COMPANY` (company page `url`), `SCRAPECREATORS_LIST_LINKEDIN_COMPANY_POSTS` (`url`, `page` 1 to 7).
- The same creator elsewhere: `SCRAPECREATORS_FIND_CREATOR_SOCIAL_PROFILES` with `platform` and `handle`, then fetch each profile it finds. A live lookup costs more than the others, so use it only when asked or when comparing platforms.
- Engagement: from one page of recent posts, give average views and the average engagement rate (likes plus comments per post, divided by followers), say how many posts it covers, and note how often they post from the dates.

## Comments, searches and communities

- Comments: `SCRAPECREATORS_LIST_INSTAGRAM_POST_COMMENTS` (`url`; leave `include_replies` off, it costs 15 credits), `SCRAPECREATORS_LIST_FACEBOOK_POST_COMMENTS` (`url`), `SCRAPECREATORS_LIST_REDDIT_POST_COMMENTS` (`url`). Summarize the themes and quote a few comments; don't profile individual commenters.
- Search: `SCRAPECREATORS_SEARCH_YOUTUBE` (`query`), `SCRAPECREATORS_SEARCH_REDDIT` (`query`, `timeframe`, `sort`), `SCRAPECREATORS_SEARCH_THREADS_POSTS` (`query`, optional `start_date` and `end_date`), `SCRAPECREATORS_SEARCH_LINKEDIN_POSTS` (`query`, `date_posted` such as `last-week`; results are best-effort).
- Reddit communities: `SCRAPECREATORS_GET_REDDIT_SUBREDDIT` (`subreddit`) for size and rules, `SCRAPECREATORS_LIST_REDDIT_SUBREDDIT_POSTS` (`subreddit`, `sort`, `timeframe`), `SCRAPECREATORS_GET_REDDIT_POST` (`url`).
- Link every post or thread you cite.

## Ads

- Meta: `SCRAPECREATORS_SEARCH_FACEBOOK_AD_LIBRARY` (`query`, a two-letter `country` such as `US`, `status: "ACTIVE"` for ads running now); `SCRAPECREATORS_LIST_FACEBOOK_COMPANY_ADS` (`company_name` or `page_id`, same filters) for one brand; `SCRAPECREATORS_GET_FACEBOOK_AD` (`url` or `ad_id`) for one ad.
- TikTok: `SCRAPECREATORS_SEARCH_TIKTOK_AD_LIBRARY` (`query` or `advertiser_name`), then `SCRAPECREATORS_GET_TIKTOK_AD` (`ad_id`) for one ad.
- Google: `SCRAPECREATORS_SEARCH_GOOGLE_ADVERTISERS` (`query`) for the advertiser ID, then `SCRAPECREATORS_LIST_GOOGLE_COMPANY_ADS` (`advertiser_id` or `domain`; leave `get_ad_details` off, it costs 25 credits) and `SCRAPECREATORS_GET_GOOGLE_AD` (`url`). Google ad text is read from images and may contain errors.
- For each ad, list the advertiser, the ad's text or title, its start date and where it runs.

The plugin reads public data only. It can't post, send messages, see private accounts or private analytics, or find anyone's personal phone number or home address. Use LinkedIn profiles for creators and professionals in a business context, not to research private individuals.
