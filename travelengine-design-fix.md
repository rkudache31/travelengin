# TravelEngine homepage fix

Paste everything below into the Claude or developer that edits the site. Attach `travelengine-photo-homepage.png` as the target design.

## Task

Improve the look of the TravelEngine homepage. Do not change the database, APIs, login, admin or search logic. Keep every existing feature working. Show me a preview before deploying to production.

### 1. Replace every drawing with a real photo

- Remove the mountain, sun and castle drawing from the hero.
- Remove the repeated mountain drawing from the trip cards.
- Save the photos below in `/images/regions/` and serve them from our own site.
- Save each photo at 800 px wide for cards, plus one 2000 px copy of `scotland.jpg` for the hero. Compress as WebP or JPEG, aiming for under 150 KB per card and 400 KB for the hero.
- Use `loading="lazy"` on card photos, but not on the hero.
- Give each photo alt text naming the place, for example "Stone cottages in Bibury".

| Region | File | Photo page | Photographer | Checked by eye |
|---|---|---|---|---|
| Hero and Scotland | scotland.jpg | https://unsplash.com/photos/a-view-of-a-valley-with-mountains-in-the-background-7MKo-y4qZRM | Bayo Adegunloye | Yes |
| London | london.jpg | https://unsplash.com/photos/7OS1sOTaT9g | Mark mc neill | Yes, crop to Big Ben and the bridge |
| Cotswolds & Bath | cotswolds.jpg | https://unsplash.com/photos/brown-concrete-houses-beside-river-dfsccHCRsZ4 | Magda Vrabetz | Yes |
| East of England | east-of-england.jpg | https://unsplash.com/photos/kings-college-chapel-and-university-buildings-by-a-river-FNNL9VNbhqE | Vraj Patel | Yes |
| North West | north-west.jpg | https://unsplash.com/photos/blackpool-tower-and-pier-on-a-beach-at-sunset-c_n8ZJ3bA6w | Michael D Beckwith | Yes |
| South West | south-west.jpg | https://unsplash.com/photos/a-view-of-a-beach-from-a-hill-overlooking-the-ocean-_6zo6Qo-iVo | Belinda Fewings | No |
| Wales | wales.jpg | https://unsplash.com/photos/a-lake-with-a-mountain-in-the-background-7ieQxoEIPHc | Alexander Andrews | No |
| Yorkshire | yorkshire.jpg | https://unsplash.com/photos/houses-near-body-of-water-during-daytime-tPOGa-12wTU | Phil Hearing | No |
| Lake District | lake-district.jpg | https://unsplash.com/photos/a-lake-surrounded-by-mountains-under-a-cloudy-sky-e04LKwGznII | Rodion Kutsaiev | No |
| Midlands | midlands.jpg | https://unsplash.com/photos/a-castle-is-reflected-in-the-water-of-a-river-7y26n59RJIw | Tom Podmore | No |
| South East | south-east.jpg | Choose one from https://unsplash.com/s/photos/seven-sisters | | No |
| Europe | europe.jpg | Choose one from https://unsplash.com/s/photos/paris | | No |
| Elsewhere | default.jpg | Use a plain navy panel with the place name, no drawing | | |

Only use photos marked "Free to use under the Unsplash License". Skip photos marked Unsplash+ and the iStock adverts on the same page. Keep this table in the project as a record of where each photo came from.

A region photo is a general picture of the area. If an agency gives permission to use its own trip photo, show that instead.

### Owner's own photos

These two come from the site owner's Google Photos. Download the originals from there, because the copies in the mockup are too small. They were not taken in the UK as far as we know, so never use them on a trip card or next to a UK place name.

| Photo | File | Where to use it |
|---|---|---|
| Golden hills and valley (search "mountain") | own-hills.jpg | Behind "How TravelEngine works" |
| Boat on a beach at sunset (search "sunset") | own-boat-sunset.jpg | Behind "Do you run trips?" |

Use a dark overlay so the white text stays easy to read. Remove location data from both files before uploading them.

### 2. Clean up the page

- Hero: one photo with a dark overlay, a headline, one sentence and the search bar. Keep white text readable at a contrast of at least 4.5:1.
- Search: the target design shows three boxes, but plain-language search must keep working. Let people type a full request, such as "Scotland under £300 in July", in the "Where to?" box.
- Filters: show one row of up to 8 choices and a "More filters" button. Move the rest, including the month list and "Length not stated", inside it.
- Left filter box: move it into the same "More filters" panel so the trips use the full width.
- Cards: photo, trip name, date, length, price and one "View trip" button. Move "Listing updated" and "Provider's site" to the trip page.
- Remove the thick navy block from the cards and all emoji icons from buttons.
- Show 12 trips first, then a "Load more" button, instead of 100 at once.
- Use the same corner radius, spacing and button style everywhere.
- Hide the Admin button from anyone who is not an admin. Admin access must also be checked on the server.

### 3. Fix the listing mistakes visitors can see

- "Sold_out" should read "Sold out".
- Some one-day visits show 22, 59 or 82 days. The start and end dates are a range of available dates, not the trip length. Show "Available 6 Feb to 6 Apr" instead.
- "Travel Club Membership" is not a trip. Hide it.
- Anglesey Abbey is in Cambridgeshire, not Wales. Correct its region.
- Show "28 Dec 2026", not "2026-12-28".
- Show tidy agency names, such as "Edwards Coaches" and "Desi Travellers UK".

### Done when

- No drawings are left on the homepage.
- The page works at 375 px, 768 px and 1360 px wide with no sideways scrolling.
- Search, filters, sorting, comparing, sign-in, admin and provider pages still work.
