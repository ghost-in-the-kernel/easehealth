# Automated site review: easehealth.com

110 pages of `https://easehealth.com`, read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**1 major, 2 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 38 ran on this crawl; 3 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 124 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 142 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 142 addresses seen were asked, the most linked first
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (5 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 1053 addresses. 184 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/blog/tag/*` 214 listed, 2 read, 48 linked but not read, 164 not seen; e.g. `/blog/tag/state-regulations`, `/blog/tag/implementation`, `/blog/tag/intake`, `/blog/tag/ccbhc`, `/blog/tag/practice-management`
- `/blog/*` 396 listed, 23 read, 358 linked but not read, 15 not seen; e.g. `/blog/client-feedback-therapy-practice`, `/blog/creating-welcoming-therapy-environment`, `/blog/client-communication-templates-therapists`, `/blog/reduce-no-shows-therapy-practice`, `/blog/streamline-therapy-intake-process`
- `/resources/forms/*` 11 listed, 4 read, 4 linked but not read, 3 not seen; e.g. `/resources/forms/intake-assessment-template`, `/resources/forms/soap-note-template`, `/resources/forms/superbill-template`
- `/events/*` 2 listed, 0 read, 0 linked but not read, 2 not seen; e.g. `/events/wcsad-2026`, `/events/ccsad-2026`
- `/skilled-nursing/*` 220 listed, 13 read, 207 linked but not read, 0 not seen
- `/states/*` 50 listed, 3 read, 47 linked but not read, 0 not seen
- `/glossary/*` 33 listed, 3 read, 30 linked but not read, 0 not seen
- `/resources/*` 32 listed, 9 read, 23 linked but not read, 0 not seen
- `/best-ehr-for/*` 16 listed, 4 read, 12 linked but not read, 0 not seen
- `/careers/*` 14 listed, 3 read, 11 linked but not read, 0 not seen
- `/features/*` 13 listed, 5 read, 8 linked but not read, 0 not seen
- `/solutions/*` 10 listed, 4 read, 6 linked but not read, 0 not seen
- `/authors/*` 8 listed, 3 read, 5 linked but not read, 0 not seen
- `/resources/videos/*` 6 listed, 3 read, 3 linked but not read, 0 not seen
- `/*` 19 listed, 19 read, 0 linked but not read, 0 not seen
- `/case-studies/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/products/*` 3 listed, 3 read, 0 linked but not read, 0 not seen
- `/ehr/*` 2 listed, 2 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 1 link or button on 1 page has nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>1 link or button</summary>

- `/products/ehr` \`\<div class="swiper-button"\>\`

Each line stands for every one alike on a page: /products/ehr has 2 like the one listed.

</details>

## minor SITE-41 1 form field on 1 page has no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>1 form field</summary>

- `/case-studies` \`\<input name="Search"\>\`

</details>

## minor SITE-35 Requests to 1 host of other sites failed during the crawl, as seen from the crawler's machine and network

**Why it matters.** A script on the page asked another site's host for data \(a third party's logging, analytics or a widget\) and got an error or no answer. This was seen from the crawler's own machine and network only: an ad blocker, the region, DNS filtering or the crawler's own network can cause the same failure, and it may not fail for real visitors. The crawl cannot tell whether a page needs the answer. Where the crawl looked the name up from here, the line says so; "does not resolve" is stronger than "the requ…

**Likely fix.** If a name does not resolve, the host is probably gone: remove its snippet or tag from the site. Otherwise open the page from an ordinary browser and network; if the request works there, there is nothing to fix.

<details open>
<summary>1 host</summary>

- `/` \`api-na2.hubapi.com\`: 110 pages asked it for data and the request failed; the name resolves from here, so the request failed for another reason

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 1 link to another site did not answer the crawler: unconfirmed \(many sites block automated visitors\); open it in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>1 link</summary>

- `https://www.businesswire.com/news/home/20260227368260/en/Ease-Health-Emerges-from-Stealth-with-%2441M-from-Andreessen-Horowitz-to-Redefine-the-Operating-System-for-Behavioral-Health` no answer in time, asked twice; linked from /about

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
