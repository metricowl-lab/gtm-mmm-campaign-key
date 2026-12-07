# Metric Owl MMM Campaign Key Variable

A Google Tag Manager custom template (variable, web container) by Metric Owl.

Builds one standard campaign key, `channel|platform|campaign`, from the UTMs and ad click IDs on the landing page. Send it with your conversions, and ad spend and outcomes join on the same key for marketing mix modelling (MMM), instead of someone mapping hundreds of campaign names to channels by hand.

Documentation and examples: https://www.metricowl.co.uk/gtm-templates#mmm-campaign-key

## What it returns

Choose one per variable:

| Return | Example |
|---|---|
| Campaign key | `paid_social|meta|uk_brand_q4` |
| Channel | `paid_search`, `paid_social`, `display`, `paid_video`, `email`, `affiliate`, `organic_social`, `referral`, `organic_search`, `sms`, `push`, `offline`, `other` |
| Platform | `google`, `meta`, `microsoft`, `tiktok`, `linkedin`, or the cleaned utm_source |
| Campaign | the cleaned utm_campaign, `(auto-tagged)` for Google Ads auto-tagging, or `(not set)` |
| Content | the cleaned utm_content, for example `video_a` |
| Term | the cleaned utm_term, for example `running_shoes` |
| Campaign ID | `utm_id` when the link has one, otherwise a 10-digit campaign number, for example `4010433729` |
| Click ID | the gclid, fbclid, msclkid and so on, only for links without UTMs (off by default, below) |
| Click ID type | `gclid`, `fbclid`, `msclkid` and so on, with the click ID |
| Follows the naming convention | `true` or `false` |
| Problems found | for example `not_lowercase,spaces` |

Values are cleaned the same way every time: lowercase, with spaces and other characters turned into underscores. `Facebook`, `fb` and `ig` all become `meta`; `cpc` from Meta becomes `paid_social`, and from Google `paid_search`. The mapping tables add your own sources, mediums and campaign renames.

"Key goes down to" adds content, or content and term, to the key (`paid_social|meta|uk_sale|video_a`) when your spend data has that level. A missing one shows as `(not set)`.

Content and term get the same checks as the rest: an email address becomes `(redacted)` and an unfilled placeholder counts as missing. Capitals and spaces are reported in content but not in term, where search keywords legitimately have both.

It returns nothing on a page with no campaign information, unless the visit's landing campaign was remembered (below).

## Campaign number

Spend and conversion tables rarely agree on campaign names, so the variable also gives each campaign an ID:

- **`utm_id`** when the link has one. Ad platforms can fill it with their own campaign ID (`utm_id={campaignid}` in Google Ads, `utm_id={{campaign.id}}` in Meta), which is also the ID in their spend exports: the most reliable join there is.
- **Otherwise a campaign number**: a 10-digit number made from `channel|platform|campaign`. The same campaign always gets the same number, on every site and every day. It's made after the cleaning and corrections, so `Google / CPC / UK Brand Q4` and `googel / cpc / uk_brnad_q4` (with `uk_brand_q4` in Known campaigns) get the same number as the correct name.

### Link settings in each ad platform

Let each platform fill the UTMs, with `utm_id` set to its own campaign ID, so conversions join to its spend export on that ID. Tick "Campaign names are filled in by the ad platforms" so the capitals and spaces in platform names aren't reported. Each setting is one line:

| Platform | Where | Setting |
|---|---|---|
| Google Ads | Admin, Account settings, Tracking Template, Final URL suffix | `utm_source=google&utm_medium=cpc&utm_campaign={_campaign}&utm_id={campaignid}&utm_content={creative}&utm_term={keyword}` |
| Microsoft Ads | Account level, Final URL suffix | `utm_source=bing&utm_medium=cpc&utm_campaign={Campaign}&utm_id={CampaignId}&utm_content={AdGroup}&utm_term={keyword}` |
| Meta | Each ad, Tracking, URL parameters | `utm_source=facebook&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_id={{campaign.id}}&utm_content={{ad.name}}` |
| TikTok | Each ad, Ad details, Destination URL, Build URL parameters | `utm_source=tiktok&utm_medium=paid_social&utm_campaign=__CAMPAIGN_NAME__&utm_id=__CAMPAIGN_ID__&utm_content=__CID_NAME__` |
| LinkedIn | Campaign Manager, account or campaign level, URL tracking parameters | `utm_source=linkedin&utm_medium=paid_social&utm_campaign={{CAMPAIGN_NAME}}&utm_id={{CAMPAIGN_ID}}` |

- **Google Ads** has no campaign name value: `{_campaign}` is a custom parameter named `campaign` that you add to each campaign (names are letters and digits only, up to 8 per campaign). Without it the value is empty. Check one campaign in the ad preview first.
- **Microsoft Ads** has its own "Add UTM tags to my destination URLs" setting, which adds the other UTMs but not `utm_id`. Use the suffix above, or that setting (keeping your UTMs) plus `utm_id={CampaignId}` in the suffix.
- **Meta** fills `{{campaign.name}}` with the name when the ad was first published, so a renamed campaign keeps its old name in links. The ID doesn't change, so join on `utm_id`.
- **LinkedIn** renamed its levels in late 2025: campaign groups became campaigns and campaigns became ad sets. Match the export level to the ID in the link.
- A value that doesn't fill in arrives as `{campaignid}` or `__CAMPAIGN_ID__`. The variable treats it as missing and reports `unfilled_placeholder`.

Spend rows get the same number from a BigQuery function, so both tables can join on it. The function is in the [Conversion Rows tag's README](https://github.com/metricowl-lab/gtm-mmm-conversion-rows#campaign-number-in-bigquery). Campaigns that aren't known, such as `(not set)` and `(auto-tagged)`, have no number.

The number is a 32-bit FNV-1a hash of the UTF-8 key, so two different campaigns can in theory share one. With a few thousand campaigns the chance is about one in a thousand; check for it in BigQuery if you have more.

## Click IDs for links without UTMs

Some clicks arrive with only a click ID, most often Google Ads auto-tagging (`gclid`) and Meta (`fbclid`). Switch on "Pass the ad click ID when the link has no UTMs" and the variable returns the click ID and its type for those links, so the conversion can be matched to the click in the ad platform.

- Off by default.
- Links with UTMs never pass one: the UTMs already say where the visit came from.
- A click ID identifies one click, so it's only returned, and only remembered in the cookie, while `ad_storage` is granted.
- It's passed exactly as sent (they're case sensitive), and only if it has the characters click IDs use, at most 300 of them.

## Links set up badly

The key is built to survive the mistakes real campaigns make, and still reports each one so the link can be fixed at source:

| Mistake | Example | Handled as |
|---|---|---|
| Typos | `googel`, `facebok`, `emial` | Corrected (`typo_source`, `typo_medium`) |
| Odd spellings and domains | `m.facebook.com`, `google_ads`, `Paid-Social`, `e-mail`, `pay_per_click` | Understood, nothing to report |
| Source and medium swapped | `utm_source=cpc&utm_medium=google` | Swapped back (`swapped_source_medium`) |
| Placeholders never filled in | `{{campaign.name}}`, `{campaignid}` | Treated as missing (`unfilled_placeholder`) |
| Empty words | `none`, `null`, `(not set)` | Treated as missing (`empty_value`) |
| Capitalised parameter names | `UTM_SOURCE=google` | Read (`param_case`) |
| UTMs after a # | `/page#utm_source=google` | Read (`utm_in_fragment`); GA4 ignores them |
| Encoded twice | `uk%2520sale` | Decoded (`double_encoded`) |
| UTMs contradicting a click ID | `utm_source=facebook` with a gclid | The click ID wins (`click_id_conflict`) |
| No source | `utm_medium=cpc` from google.co.uk | Taken from the referrer (`source_from_referrer`) |
| Misspelt campaign | `uk_brnad_q4` | Snapped to the nearest name in "Known campaigns" (`campaign_corrected`), or `campaign_not_listed` |

Unpaid posts on social platforms (`story`, `reel`, `share`, `organic`) count as organic social, and AI assistants (ChatGPT, Perplexity, Claude, Gemini, Copilot) are recognised as platforms. Short names such as `bing` only match as a whole word, and real sources close to a platform name (Shopify, Linktree) are never treated as typos.

## Remembering the campaign for the visit

Conversions usually happen pages after the landing page, where the UTMs are gone. With "Remember the campaign" on, the variable keeps the landing campaign in a first-party cookie, `mo_mmm`, for 30 minutes after the last page view, like a GA4 session. A new campaign landing replaces it.

The cookie holds only the cleaned values, for example `paid_social~meta~uk_sale~~video_a~~0157133078~~`: channel, platform, campaign, any naming problems, content, term and the campaign ID. With click IDs switched on and `ad_storage` granted, the last two parts hold the click ID's type and value for a link without UTMs; otherwise they're empty. Cookies from the earlier, four-part version are still read.

It's set and read only while `analytics_storage` is granted. Tag Manager treats consent as granted when it was never set, so the site needs Consent Mode defaults (denied until the visitor agrees) for this to hold.

## Personal data in links

An email address in a UTM is replaced with `(redacted)` and reported as `personal_data`, so it never reaches the key, the cookie or GA4 parameters from this variable. GA4 still receives the full page address, so also switch on GA4's data redaction for email addresses (Admin, Data streams, Redact data). Each part of the key is cut to 100 characters.

## Setting up MMM with the three Metric Owl templates

1. **This variable:** create three, returning Channel, Platform and Campaign.
2. **GA4 event tags** for your conversions (`purchase`, `generate_lead`): add event parameters `mmm_channel`, `mmm_platform` and `mmm_campaign` with the three variables, and `mmm_campaign_id` too. Add `mmm_content`, `mmm_term`, `mmm_click_id` and `mmm_click_id_type` if you use them. Register them as event-scoped custom dimensions if you want them in GA4 reports too.
3. **Server container:** the [Metric Owl MMM Conversion Rows tag](https://github.com/metricowl-lab/gtm-mmm-conversion-rows), triggered on the same conversions, writes one row per conversion to BigQuery.
4. **Spend:** load ad spend into BigQuery with your aggregator (Funnel.io, Supermetrics, the native transfers) and map each platform's campaigns to the same `channel|platform|campaign` key, or join on the campaign ID. With a naming convention in place, that mapping is the campaign name itself.
5. **Catch bad links early:** the [Metric Owl Campaign Link Checker tag](https://github.com/metricowl-lab/gtm-campaign-link-checker) uses the same rules and reports links that break the convention.

The weekly tables most MMM tools (Meridian, Robyn) expect then come from one query: spend and conversions by week and channel, joined on the key.

## Naming convention check

Set "Parts in a campaign name" (for example 3 for `market_product_quarter`) and the separator. Problems reported:

- `missing_source`, `missing_medium`, `missing_campaign`
- `unknown_medium`: not a common medium, or not in your allowed list
- `not_lowercase`, `spaces`
- `campaign_format`: the wrong number of parts, or an empty part
- `personal_data`: an email address in a UTM (content, term and utm_id included)

Pick a key separator that can't appear inside a part, such as `|` or `:`. Letters, digits, `_`, `-` and `.` can, so they fall back to `|`.

Google Ads auto-tagging (gclid alone) is accepted by default. `fbclid` alone isn't a problem: Facebook and Instagram add it to every link, posts as well as ads.

## Install

From the Community Template Gallery: in Google Tag Manager, open Templates, then Search Gallery, and search for "Metric Owl MMM Campaign Key".

Or import `template.tpl` from this repository: Templates, New, then the menu at the top right of the Template Editor, Import.

## Support

Open an issue in this repository, or email the address on https://www.metricowl.co.uk.

> **Email notice:** the Metric Owl email address is for legitimate enquiries only, such as questions about this template. Unsolicited marketing emails will be reported.

## Licence

Apache License 2.0. Copyright 2026 Metric Owl Ltd.
