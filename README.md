# Financial barriers to CGM in type 2 diabetes — ADC 2026 poster (paper 884)

Landing page for poster 884, IDF-WPR & ADC & Metabolic Diseases Congress 2026,
Melbourne Convention and Exhibition Centre, 19–21 August 2026.

Al Jinabi N, Trawley S. *Financial barriers to continuous glucose monitoring among
Australians with type 2 diabetes: Who would benefit from subsidised access?*

## Contents

| File | What it is |
|---|---|
| `index.html` | The landing page the poster's QR code points at |
| `poster_884.pdf` | The A0 poster, live text, no raster |

## The QR code

The poster's QR code encodes `https://trawleylab.github.io/cgm-cost/` — this page.
It is drawn into the poster as native vector rectangles, not a pasted image, so it
stays crisp at A0 and survives the Illustrator round-trip.

If the repo is ever renamed the QR code stops working, so leave the name alone once
the poster is printed.

## Numbers

Every figure on the poster and this page is reproducible from the two SPSS exports in
the parent folder by filtering `diabetes_type_ == 2 & Finished == 1`, which yields the
analysis sample of 839. That filter reproduces the accepted abstract exactly:
150 CGM users (17.9%), 689 non-users (82.1%), 442 reporting financial barriers,
85 (19.2%) insulin-treated, 357 (80.8%) not.

One correction against the accepted abstract: it reports 442/689 as 64.3%; the data
gives 64.2%. The poster therefore prints counts and the phrase "nearly two-thirds"
rather than the disputed decimal.

## Publishing

Public repo, GitHub Pages from `main` / root. Private repos need GitHub Pro for Pages,
and the page has to open for a stranger at the congress with no login.

Test it on a phone with wifi off and no GitHub login before printing the poster.

## Why not OneDrive

University OneDrive tenants commonly block anonymous external sharing, so the link
works for you and fails for everyone at the congress. GitHub Pages has no login wall,
no link expiry, and the page can be updated later — adding the DOI once the paper is
published, for instance — without reprinting the poster or changing the QR code.
