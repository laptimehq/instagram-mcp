---
name: instagram
description: Instagram data through the instagram MCP tools (Profiles, Reels, Hashtags, Comments, Reel transcripts). Use when the user wants Instagram data looked up, searched, exported, monitored or summarised.
---

# Instagram MCP

5 Instagram tools plus Apify's run and dataset tools, served by the `instagram` MCP server. Each Instagram tool starts a paid run on the user's Apify account. The run record comes back in the tool response; the rows are read from the run's dataset.

| Tool (client prefixes vary) | Use for |
|---|---|
| `laptime--instagram-profile-scraper` | Profiles: Followers, following, posts count, bio and links, verified, business category, latest posts, related profiles. |
| `laptime--instagram-reels-scraper` | Reels: A profile's reels, newest first, with exact views, likes, comments, date, caption and hashtags. Date window, minimum views, skip pinned. |
| `laptime--instagram-hashtag-scraper` | Hashtags: Reels and posts under a hashtag with views, likes and dates. |
| `laptime--instagram-comments-scraper` | Comments: Every comment on a post or reel with text, likes, date and author. Keyword and date filters. |
| `laptime--instagram-reels-transcript-scraper` | Reel transcripts: Reels to text: full transcript with timestamps, the spoken hook, language and caption. Music-only reels are free. |
| `get-dataset-items` | Read the rows of a finished run |
| `get-actor-run` | Check a run that is still going |
| `fetch-actor-details` | Full input reference and README of any tool |

If only Apify's generic `call-actor` is available, call it with `actor: "laptime/<name>"` (for example `laptime/instagram-profile-scraper`) and the same input; the run flow is the same.

## Run flow

1. **Start.** Call the tool with an input from the recipes below. The response is the run record: `runId`, `status`, `statusMessage` and `storages.datasets.default` with `id` and `itemCount`. Most Laptime runs finish within this first call.
2. **Wait if needed.** While `status` is `READY` or `RUNNING`, call `get-actor-run` with the `runId` and tell the user the run is still going. Never start a second run for the same question: a running run keeps working, and a new one is billed again.
3. **Fetch.** Call `get-dataset-items` with the dataset `id`, `limit` 20 to 50 and a `fields` projection of the main fields listed per tool. Page with `offset` until you have what the question needs.
4. **Answer.** Summarise with links. Read `statusMessage`: it says how many rows came back, and why when none did (rows that filters drop and runs that return nothing are not charged).

`FAILED` means the run broke: report `statusMessage` and change the input before retrying. `TIMED-OUT` and `ABORTED` can hold partial rows: fetch them and say the result is partial.

## Cost

Every returned row is billed to the user's Apify account (prices below are free-plan list prices; paid plans pay less). Start small (the limits in the recipes) unless the user asks for more, and say what a bigger run would cost before starting it.

## Tools and input recipes

### Profiles (`laptime--instagram-profile-scraper`)

$1.50/1K profiles, no start fee. One profile in about 3 seconds, no login. Enter usernames or profile links: followers, following, posts count, bio, website and bio links, verified, business category, latest 12 posts with likes, related profiles. Track follower growth.

Inputs (other fields: `fetch-actor-details`):

- `usernames`: Usernames (nasa, @nasa), profile links (https://www.instagram.com/nasa/, with or without ?igsh=) or numeric profile ids
- `latestPosts` (default 12): How many of the profile's latest posts to add to its row (0-12), with date, likes, comments, caption, type, media links and views on reels
- `includeRelatedProfiles`: true (default) = add the profiles Instagram suggests as similar (username, name, verified, picture) to each row, for finding more creators or competitors in a niche…
- `minFollowers` (default 0): Leave out profiles with fewer followers than this
- `maxFollowers` (default 0): Leave out profiles with more followers than this, e.g. 50000 for micro-influencers
- `skipPrivateProfiles`: true = leave out private profiles (not charged). false (default) = deliver their public header: name, bio, followers, following and picture
- `trackChanges` (default false): true = remember each profile's followers, following and posts, and add followersChange, followsChange and postsChange since the previous run with the same monitor name
- `monitorName`: Name of the change-tracking memory (letters, digits, dashes)

the input the Store form opens with:

```json
{"usernames": ["nasa"], "latestPosts": 12}
```

instagram profile details for a list of brands:

```json
{"usernames": ["nasa", "natgeo", "starbucks", "lego", "duolingo"]}
```

business profiles with website and bio links:

```json
{"usernames": ["bluebottle", "katzsdeli", "levainbakery", "stumptowncoffee", "vervecoffee", "tartinebakery"], "minFollowers": 10000, "maxFollowers": 2000000, "skipPrivateProfiles": true, "latestPosts": 0}
```

Output: Main fields: profilePicUrl, username, fullName, followersCount, followsCount, postsCount, verified, accountType, businessCategoryName, engagementRate, latestPostAt, externalUrl.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Profile $1.50 per 1,000.

### Reels (`laptime--instagram-reels-scraper`)

$1.20/1K reels, no start fee. Exact views (plays) on every reel, newest first. No login. Enter profiles or usernames: reels with likes, comments, date, caption, hashtags and video link. Date window, min views or likes, skip pinned, exact limits, only-new monitoring.

Inputs (other fields: `fetch-actor-details`):

- `usernames`: Usernames (nasa, @nasa) or profile URLs (https://www.instagram.com/nasa/ or /nasa/reels/), one per line
- `resultsLimit` (default 12): How many reels to return from each profile (not per run): 3 profiles × 12 = up to 36 rows
- `onlyPostsNewerThan`: Keep only posts published on or after this date: "2026-10-01" or a relative age like "7 days", "3 months"
- `skipPinnedPosts`: true = leave out reels the creator pinned to the top of the Reels tab (they are often old). false (default) = keep them; "isPinned" marks them
- `onlyNew` (default false): Skip reels that an earlier run with the same monitor name already delivered, and stop at the first one (the Reels tab is newest first)
- `monitorName`: Name of the only-new memory (letters, digits, dashes)

the input the Store form opens with:

```json
{"usernames": ["nasa"], "resultsLimit": 12}
```

A creator's latest 50 Instagram reels:

```json
{"usernames": ["nasa"], "resultsLimit": 50}
```

competitor reels from the last 30 days:

```json
{"usernames": ["nasa", "natgeo", "bbcnews"], "resultsLimit": 100, "onlyPostsNewerThan": "30 days", "skipPinnedPosts": true}
```

Output: Main fields: displayUrl, url, profileUsername, position, timestamp, videoPlayCount, likesCount, commentsCount, engagementRate, caption.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Reel $1.20 per 1,000.

### Hashtags (`laptime--instagram-hashtag-scraper`)

$1.20/1K reels, no start fee. Up to 2.7x faster than Apify's hashtag scraper in our test. No login. Enter hashtags or keywords: top reels with views (plays), likes, comments, date, caption, hashtags and creator. Date window, min views or likes, exact limits, only-new.

Inputs (other fields: `fetch-actor-details`):

- `hashtags`: One per line, with or without #: "travel", "#streetfood", or a phrase like "nike running shoes". instagram.com/explore/tags/... and /popular/... links work too
- `resultsLimit`: Posts to deliver per hashtag (exact, never exceeded)
- `onlyPostsNewerThan`: Keep only posts published on or after this date: "2026-10-01" or a relative age like "7 days", "3 months"
- `minViews` (default 0): Skip reels with fewer views (plays) than this
- `excludeUsernames`: Skip posts from these usernames (with or without @), e.g. your own brand or a competitor
- `expandRelatedKeywords` (default false): On: when a hashtag runs out before "Max posts per hashtag", also search Instagram's related keywords for it (up to "Max related keywords")
- `onlyNew` (default false): On: skip posts delivered by earlier runs with the same "Monitor name" (kept in this Actor's own key-value store)
- `monitorName`: Name of the only-new memory (letters, digits, dashes)

the input the Store form opens with:

```json
{"hashtags": ["travel"], "resultsLimit": 20}
```

top Instagram reels for a hashtag from the last 30 days:

```json
{"hashtags": ["streetfood"], "resultsLimit": 60, "onlyPostsNewerThan": "30 days"}
```

find creators behind viral reels for a niche:

```json
{"hashtags": ["homeworkout", "pilates", "calisthenics"], "resultsLimit": 150, "minViews": 100000, "expandRelatedKeywords": true, "excludeUsernames": ["yourbrand"]}
```

Output: Main fields: displayUrl, url, hashtag, rank, ownerUsername, timestamp, videoPlayCount, likesCount, commentsCount, engagementRate, caption.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Post $1.20 per 1,000.

### Comments (`laptime--instagram-comments-scraper`)

$0.80/1K comments, no start fee. No 15-comment cap: 10,000 comments in 72 s. No login. Paste post or reel URLs: every comment with text, likes, date and author. Most-liked sort, date window, keyword filters, only-new monitoring. For sentiment, giveaways and lead lists.

Inputs (other fields: `fetch-actor-details`):

- `directUrls`: One per line: instagram.com/p//, /reel//, /tv// or share links, bare shortcodes (DfAWxdIFmVB) or numeric media ids
- `resultsLimit`: Comments to deliver per post (exact, never exceeded)
- `newerThan`: Keep only comments posted on or after this date: "2026-11-01" or "7 days"
- `includeKeywords`: Keep only comments containing at least one of these words (case-insensitive), e.g. "price", "where to buy", "link"
- `excludeUsernames`: Skip comments by these usernames (with or without @), e.g. the post's own account
- `onlyNew` (default false): On: skip comments delivered by earlier runs with the same "Monitor name" (kept in this Actor's own key-value store)
- `monitorName`: Name of the only-new memory (letters, digits, dashes)

the input the Store form opens with:

```json
{"directUrls": ["https://www.instagram.com/p/DfAWxdIFmVB/"], "resultsLimit": 100}
```

export every comment of an Instagram post or reel:

```json
{"directUrls": ["https://www.instagram.com/reel/DTUSNRsk_KC/"], "resultsLimit": 0}
```

giveaway entries: comments that tag friends:

```json
{"directUrls": ["https://www.instagram.com/p/DfAWxdIFmVB/"], "resultsLimit": 0, "includeKeywords": ["@"], "excludeUsernames": ["natgeo"]}
```

Output: Main fields: postUrl, ownerUsername, text, likesCount, timestamp, ownerIsVerified.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Comment $0.80 per 1,000.

### Reel transcripts (`laptime--instagram-reels-transcript-scraper`)

It turns Instagram reels into text: paste reel links or profiles (or a dataset from an Instagram scraper) and get the full speech-to-text transcript with timed segments, the spoken hook, language, caption, likes and date; optionally the text shown on screen and an AI summary. No login or cookies.

Through MCP this tool sends one HTTP request to the Actor's server: pass `method`, `path` and `query`. The first request starts a run in the user's account that stays ready for 5 minutes, so follow-up requests answer fast. The answer comes back in the response itself, not in a dataset.
One call is one video. For channels, playlists, profiles or many links at once, use one call per video, or the Actor's batch run through the API.

- `GET /`: Transcript of one video. Query parameters:
  - `url` (required): Instagram reel or video-post URL.
  - `format`: json (default: the full row), text (plain transcript), timestamped ([mm:ss] lines), srt or vtt.
  - `language`: Preferred caption language (ISO code, e.g. en, es). Default: the video's own language.
  - `speechToText`: auto (default: only when there are no captions), always or never.
  - `maxSpeechMinutes`: Longest video to transcribe with speech-to-text, in minutes (default 60, up to 240). Longer videos come back as too_long (free).
  - `listOnly`: true: only the caption tracks and metadata, no transcript. Free.
  - `summary`: true adds aiSummary and aiKeyPoints (ai-summary event, $0.005).
  - `segments`: false drops the timed segments from the JSON row.
  - `timestamped`: true adds timestampedText ([mm:ss] lines) to the JSON row.
  - `srt`: true adds the SRT subtitle file to the JSON row (field srt).
  - `vtt`: true adds the WebVTT subtitle file to the JSON row (field vtt).
  - `onScreenText`: Also read the on-screen text (captions, titles, stickers) into "onScreenText"; $0.0018 when text is found.

Example call:

```json
{"method": "GET", "path": "/", "query": {"url": "https://www.instagram.com/reel/DehZj9wggt0/", "format": "text"}}
```

Output: One row per reel; status is ok (transcript, charged), lyrics, no_speech, private_or_removed, not_a_video or too_long (all free). Main fields: status, text (full transcript), hook (first 3 seconds), segments ([{start, end, text}] in seconds), language, author, description (caption), likeCount, publishedAt, durationSeconds, onScreenText (with includeOnScreenText), url.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): reel transcripts (first 3 minutes of audio included) $3.99 per 1,000, extra minutes after the first 3 $2 per 1,000, on-screen text (only reels where text was found) $1.79 per 1,000, AI summaries $5 per 1,000. Proxies and platform usage are included; listing a profile, songs, music-only, private or removed reels are free. A creator's 100 latest reels: at most $0.40.
