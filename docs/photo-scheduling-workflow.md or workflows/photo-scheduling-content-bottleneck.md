# Photo Scheduling + Content Bottleneck Dashboard

> **Workflow Documentation** — The Commercial Professionals  
> Last documented: April 6, 2026  
> Boards: Photo Request Board · Social Media Planning Board

---

## 1. Workflow Name

**Photo Scheduling + Content Bottleneck Dashboard**

---

## 2. Purpose

This workflow serves as a daily operations layer for the media team at The Commercial Professionals. It solves two distinct but related problems:

**Problem 1 — Photo Scheduling Chaos:** Photo requests accumulate across agents and properties with inconsistent statuses, missing access details, and no geographic optimization. Without a structured daily analysis, the photographer risks wasted drive time, missed appointments, and back-to-back shoots without adequate buffers.

**Problem 2 — Unposted Content Sitting in Drive:** Videos and price-change graphics are regularly uploaded to Google Drive but never make it to social media. Without a systematic review, content ages out, listings go stale, and the team loses marketing momentum on active properties.

This workflow addresses both by:

- Pulling live data from two Monday.com boards each day
- Applying scheduling logic, time estimates, and geographic grouping to produce an optimized daily shoot route
- Surfacing all uploaded-but-unposted social media content with clear action labels and documented reasons for delay
- Flagging missing information, overdue items, and at-risk shoots before the day begins

---

## 3. Data Sources

### Board 1: Photo Request Board

| Field | Value |
|---|---|
| Board ID | `7603500043` |
| Workspace | Listings |
| Primary Filter | Group = `"Requested"` |
| Secondary Reference | Group = `"Scheduled"` (for context on already-booked slots) |
| Status Filter | Items with `Status = Requested` only |
| Update Review | Required — read all item updates before scheduling |

### Board 2: Social Media Planning Board

| Field | Value |
|---|---|
| Board ID | `7640035566` |
| Workspace | Marketing |
| Primary Filter | Group = `"Requested Posts"` |
| Content Indicator | `link__1` (Photo Drive link) OR `link6__1` (Video Drive link) populated |
| QC Status Column | `color_mkntw665` — values: `Incomplete`, `Not Approved`, `Approved` |
| Exclusion Filter | Items in groups: `Scheduled Posts`, `Completed Posts`, `Archived Posts` |
| Staleness Threshold | Items with Drive content uploaded **7 or more days ago** |

---

## 4. Required Fields

### Photo Request Board — Required Columns

| Column | Purpose |
|---|---|
| `name` | Property address (used as primary identifier) |
| `status` | Must be `Requested` to be included in analysis |
| `date_scheduled` | Scheduled date/time — used to detect overdue items |
| `property_type` | House, Commercial, or Land — determines time estimate |
| `service_type` | Photos, Video, or Both — determines time estimate |
| `agent` | Assigned agent — used for access coordination |
| `access_notes` | Lockbox code, showing instructions, contact info |
| `updates` / `notes` | Free-text updates — **must be reviewed** for constraints |
| `group` | Determines whether item is in `Requested` or `Scheduled` |

> **Note:** Items missing `property_type`, `service_type`, or `agent` should be flagged as **Missing Key Info** and excluded from the optimized schedule until resolved.

### Social Media Planning Board — Required Columns

| Column | Purpose |
|---|---|
| `name` | Property address |
| `dropdown__1` | Post type: `Video`, `Price Change`, `Pending`, `Closed`, etc. |
| `color_mkntw665` | QC status: `Incomplete`, `Not Approved`, `Approved` |
| `link__1` | Google Drive link to photo assets |
| `link6__1` | Google Drive link to video file |
| `text__1` | YouTube link (if video is uploaded to YouTube) |
| `date__1` | Date item was requested / created |
| `date_mktb2jv7` | Date scheduled for posting |
| `multiple_person_mkqbe382` | Assigned agent |
| `updates` | Free-text updates — **must be reviewed** for delay reasons |

---

## 5. Logic / Rules

### Photo Scheduling Logic

**Step 1 — Filter**

Only analyze items where `group = "Requested"`. Do not include items from `Scheduled`, `Done`, `Cancelled`, or any other group.

**Step 2 — Review Updates**

Before building any schedule, read all item updates for each `Requested` item. Look for:

- Scheduling constraints (e.g., "seller only available after 2 PM")
- Access instructions (lockbox codes, gate codes, contact-first requirements)
- Hold notices (e.g., "on hold — agent not ready")
- Completion notes (e.g., "shot on Apr 1 — needs status update")
- Photographer conflict notes

**Step 3 — Flag Issues**

Flag any item that has:

- No address
- No service type (photos vs. video)
- No agent assigned
- No access instructions for an occupied property
- A scheduled date that has already passed (overdue)
- An update indicating a hold, conflict, or dispute

**Step 4 — Prioritize**

When building the schedule, prioritize in this order:

1. **Overdue items** — scheduled date has passed, not yet shot
2. **Listings not yet live** — property has no MLS number or listing link
3. **Closest upcoming deadline** — soonest scheduled date
4. **Agent-confirmed availability** — seller or agent has confirmed access
5. **Geographic proximity** — minimize total drive distance

**Step 5 — Apply Time Estimates**

| Property Type | Service | Estimated Time |
|---|---|---|
| House | Photos only | 1 hour |
| Commercial | Photos only | 1 hour |
| Land / Vacant Lot | Photos only | 30 minutes |
| House | Video only | 1 hour |
| Commercial | Video only | 1 hour |
| House or Commercial | Photos + Video | 2 hours |
| Land | Video | 1 hour |

> Add **45–60 minutes drive time** between properties in different cities. Add **15–30 minutes** between properties in the same metro area.  
> Always include a **1-hour lunch break** and **30 minutes post-shoot admin buffer** per day.

**Step 6 — Build Route**

Group properties geographically to minimize backtracking. Prefer a linear or loop route over a scatter pattern. Present the route as an ordered sequence with times, addresses, and services.

---

### Content Bottleneck Logic

**Step 1 — Filter**

Only analyze items in the `Requested Posts` group of the Social Media Planning board where **at least one of the following is populated:**

- `link__1` (photo Drive link)
- `link6__1` (video Drive link)

This indicates content has been uploaded to Google Drive and is theoretically ready to post.

**Step 2 — Apply Staleness Threshold**

Calculate days since `date__1` (date requested). Include only items where:

```
(today - date__1) >= 7 days
```

Items newer than 7 days are considered within normal processing time and should not be flagged.

**Step 3 — Exclude Already-Handled Items**

Exclude any item in the following groups:

- `Scheduled Posts` — already in the posting queue
- `Completed Posts` — already posted
- `Archived Posts` — intentionally removed from workflow

**Step 4 — Read Updates**

For each item that passes the filter, read all update notes. Determine whether:

- There is a **documented blocker** (QC revision requested, missing data, price change in progress, listing link needed)
- There is **no documented blocker** (content is ready but simply has not been posted)

**Step 5 — Assign Label**

| Label | Criteria |
|---|---|
| **Needs Posting** | Drive content uploaded, QC = `Incomplete` (no specific revision noted), no documented blocker in updates. Should be posted immediately. |
| **Blocked — QC Revision** | QC = `Not Approved` with a specific revision request in updates (e.g., fix white screen ending, correct bedroom count, remove section). Requires media team action before posting. |
| **Pending Valid Reason** | A documented reason for delay exists in updates (e.g., price actively changing, waiting for listing link, agent hold). No action until blocker is resolved by the named party. |

---

## 6. Output Structure

The workflow returns five sections. All sections are required. Section 5 is only omitted if there are zero content bottlenecks.

---

### Section 1: Pending Photo Requests

A summary list of all properties in the `Requested` group that are actionable (not blocked, not on hold, not missing critical info).

**Fields per item:**

- Property address
- Property type (House / Commercial / Land)
- Services needed (Photos / Video / Both)
- Agent name
- Key notes from updates (access, constraints, special instructions)
- Days since requested

---

### Section 2: Issues / Missing Info / At-Risk Items

Flags for any item that requires attention before it can be scheduled or posted.

**Severity levels:**

| Level | Description |
|---|---|
| **Critical** | Overdue shoot, unresolved conflict, systemic scheduling problem |
| **Warning** | Missing agent, no access info for occupied property, photographer conflict on record |
| **Info** | Blank fields, incomplete entries, stale items with no activity |

---

### Section 3: Optimized Schedule + Route for Today

An ordered, time-blocked shoot schedule for the current day. Includes:

- Start time and address for each shoot
- Service type and estimated duration
- Drive direction arrows between stops
- Return-to-base note with admin time

---

### Section 4: Total Estimated Time

A breakdown of the full workday:

| Component | Hours |
|---|---|
| Shoot time | X.X hrs |
| Drive time | X.X hrs |
| Lunch / break | 1.0 hr |
| Post-shoot admin | 1.5–2.0 hrs |
| **Total** | **X.X hrs** |

---

### Section 5: Content Bottlenecks (Unposted Media)

A list of all items from the Social Media Planning board with uploaded content that has not been posted, grouped by action label.

**Per item:**

- Property address
- Post type (Video / Price Change / etc.)
- Agent
- QC status
- Days pending
- Drive link (if available)
- YouTube link (if available)
- Action label: `Needs Posting` / `Blocked — QC Revision` / `Pending Valid Reason`
- Reason or blocker (from update notes)

---

### Content Creation Plan (Fallback — No Shoots Available)

If there are no viable photo shoots for the day, replace Section 3 and Section 4 with a content creation plan. Suggest 3–5 high-value content ideas from the following categories:

- Listing walkthrough videos for properties already shot but not yet promoted
- Community footage (neighborhoods, local landmarks, schools, parks)
- Agent testimonial or behind-the-scenes clips
- Market update or "just listed / just sold" social reels
- Seasonal or evergreen brand content (team intro, process explainer, etc.)

---

## 7. Example Output

```
=======================================================
PHOTO SCHEDULING + CONTENT BOTTLENECK REPORT
Date: Monday, April 6, 2026
Photographer: Jorge Morga Vazquez
=======================================================

─────────────────────────────────────────────────────
SECTION 1: PENDING PHOTO REQUESTS
─────────────────────────────────────────────────────

1. 8021 Matthew Steven Dr, Conroe, TX 77306
   Type: Residential | Service: Photos + Video
   Agent: Samantha Ash
   Notes: Confirmed for today. Back-to-back Photos (10 AM) + Video (11 AM).
          Photographer flagged scheduling concern — management override confirmed.
   Days Pending: 7

2. 2134 CR 5017, Cleveland, TX 77327
   Type: Residential | Service: Photos
   Agent: (unassigned)
   Notes: Vacant property — go-and-show. No access coordination needed.
   Days Pending: 3

3. 110 Southwood Forest, Huntsville, TX 77340
   Type: Residential | Service: Horizontal Video
   Agent: (unassigned)
   Notes: 13 acres, multiple structures. Photographer confirmed with seller for Apr 7 @ 10 AM.
          Allow 1.5 hours minimum.
   Days Pending: 5

─────────────────────────────────────────────────────
SECTION 2: ISSUES / MISSING INFO / AT-RISK ITEMS
─────────────────────────────────────────────────────

[CRITICAL] 15218 Scenic Forest Dr, Conroe, TX 77384
  Photos + Video + 3D Tour were scheduled for Apr 3 — not confirmed as shot.
  No completion update on record. Immediate follow-up required.
  Action: Contact agent and confirm status. Reschedule if not completed.

[WARNING] 8021 Matthew Steven Dr, Conroe, TX 77306 — Today
  Photographer placed this on hold Mar 30 due to scheduling conflict.
  Management (Samantha Ash) overrode and confirmed appointment must proceed.
  Action: Monitor today's shoot. No additional jobs after 11 AM without drive buffer.

[INFO] 611 Orchid Hill Drive E, Conroe, TX 77031 — Apr 9
  No agent assigned. No property status. No access details.
  Action: Assign agent and confirm access before Apr 9.

─────────────────────────────────────────────────────
SECTION 3: OPTIMIZED SCHEDULE + ROUTE FOR TODAY
─────────────────────────────────────────────────────

Base / Home
  ↓
10:00 AM — 8021 Matthew Steven Dr, Conroe, TX 77306
  Service: Photos | Est: 1 hr
  ↓
11:00 AM — 8021 Matthew Steven Dr, Conroe, TX 77306
  Service: Horizontal Video | Est: 1 hr
  ↓ (~45 min drive — lunch break en route)
2:30 PM — 2134 CR 5017, Cleveland, TX 77327
  Service: Photos (Vacant) | Est: 1 hr
  ↓
Return Base — Admin + backup ~1.75 hrs

─────────────────────────────────────────────────────
SECTION 4: TOTAL ESTIMATED TIME
─────────────────────────────────────────────────────

  Shoot time:        3.0 hrs
  Drive time:        1.5 hrs
  Lunch / break:     1.0 hr
  Post-shoot admin:  1.75 hrs
  ─────────────────────────
  TOTAL WORKDAY:     ~7.25 hrs

─────────────────────────────────────────────────────
SECTION 5: CONTENT BOTTLENECKS (UNPOSTED MEDIA)
─────────────────────────────────────────────────────

[NEEDS POSTING — 51 days]
  28789 Hardin Store Rd., Magnolia, TX 77356
  Type: Video | Agent: Gabriel Rodarte | QC: Incomplete
  Drive: https://drive.google.com/...
  YouTube: https://youtu.be/sP5zaOLc_Co
  Notes: No updates on record. Video uploaded to Drive and YouTube.
         No documented blocker. Should be posted immediately.

[BLOCKED — QC REVISION — 39 days]
  3484 Hackett Branch Rd., Midway, TX 75852
  Type: Video | Agent: Brian Newhouse | QC: Not Approved
  Drive: https://drive.google.com/...
  YouTube: https://youtu.be/yIM-X3xGiVI
  Reason: Lauren Johnson (Mar 5) flagged two issues:
    (1) Ending cuts to white screen — needs fix.
    (2) Opening with Brian on camera — replace with property footage + voiceover only.
  Action: Media team must revise video before this can be posted.

[PENDING VALID REASON — 19 days]
  3227 County Rd 2004, Corsicana, TX 75110
  Type: Price Change | Agent: Gabriel Rodarte | QC: Not Approved
  Drive: https://drive.google.com/...
  Reason: Lou Rodarte (Mar 20) placed on hold — price actively being changed.
          Also flagged: client type should be Commercial, not AOT.
  Action: Awaiting price finalization from Lou Rodarte. No posting until confirmed.

=======================================================
END OF REPORT
=======================================================
```

---

## 8. Notes / Assumptions

### Data Quality Dependencies

This workflow is only as accurate as the data in Monday.com. The following assumptions are made:

| Assumption | Risk if False |
|---|---|
| `Status` fields are kept current by agents and coordinators | Completed shoots may still appear as `Requested`; cancelled items may be scheduled |
| Item `updates` are written in a timely manner | Scheduling constraints, holds, and QC revisions may be missed |
| `date__1` on the Social Media board reflects when content was first submitted | Staleness calculation will be incorrect if date is not updated on resubmission |
| Properties in `Scheduled Posts`, `Completed Posts`, and `Archived Posts` groups are correctly categorized | Items may be double-counted or missed in the bottleneck analysis |
| Drive links in `link__1` and `link6__1` point to finalized, deliverable content | Linking to raw or incomplete footage would produce false "ready to post" signals |

### Known Limitations

- **No live GPS routing.** Geographic grouping is based on city/region proximity, not real-time traffic or turn-by-turn distance. For precise routing, cross-reference with Google Maps.
- **No automatic status updates.** This workflow is read-only. It does not update Monday.com statuses, move items between groups, or post to social media.
- **Pagination ceiling.** The Monday.com API returns a maximum of 50 items per page in the `Requested` group. If the group exceeds 50 items, additional pages must be fetc
(Content truncated due to size limit. Use line ranges to read remaining content)
