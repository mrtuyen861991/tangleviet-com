# Update log

Newest update first.

## 31 December 2026: tangleviet.vn is open to Google

- The server now runs with `SITE_LIVE=1`: `/robots.txt` says `Allow: /` and names the site map, pages no longer send `noindex`, and the codes under "Mã chuyển đổi" run for visitors.

## 31 December 2026: tracking codes and own code

- New admin screen "Mã chuyển đổi" (Admins only): IDs of Google Tag Manager, Analytics, Google Ads, Facebook Pixel and ChatGPT Pixel, and own code for `<head>` and the end of the page. It starts with the old site's `GTM-NSN6GVP5`.
- The codes run only on the real website (`SITE_LIVE=1`), never in the admin or the page builder.

## 31 December 2026: short page numbers on the news page

- The news page shows the first page, the last page and the pages around the open one, such as `1 … 14 15 16 … 31`, instead of all numbers. Phones show `1 … 15 … 31`.

## 30 December 2026: new company details in the footer

- The footer names CÔNG TY CỔ PHẦN DỊCH VỤ TANG LỄ BLACKSTONES and its business registration. The Bộ Công Thương logo and the copyright line are gone.
- Staff can change the text under "Menu và footer". A site that has saved its own footer text keeps it.

## 30 December 2026: new news page, article pages and 7 topics

- **News page (`/tin-tuc/`):** one large post, the newest posts beside it, topic buttons, and page numbers after 9 posts.
- **Article pages:** topic, date and reading time on top; beside the text a photo with a call button, a contact form, the newest posts and the topics; under it 5 related posts.
- **Topics:** staff choose one of 7 in the post editor under "Chủ đề". Without a choice it comes from words in the title. The AI console has `--topic`.
- The news page shows once a page with the address `tin-tuc` is published.
- **Database:** one column (`topic`) is added. The server saves a copy before that, as always.

## 30 December 2026: enquiry emails to several people

- Under "Chức năng" > "Yêu cầu tư vấn", an Admin can set several To, Cc and Bcc addresses, 20 in total. Without a change, emails keep going to the Gmail account that sends them.
- The sender ("Gửi từ Gmail") is now a separate field. Emails show the name "Website Tang Lễ Việt". The sending Gmail still needs its app password.
- Phones and tablets: the photo beside the price list and the consultant photo above the form no longer cut off faces.

## 29 December 2026: SEO score now follows Rank Math's calculation

The SEO score in the admin app is now calculated the same way as Rank Math 1.0.285 in WordPress.

**What changed**

- **Total points:** 105, as in Rank Math (98 before). 7 of them are only for Rank Math's own tools (Content AI and table of contents), so the highest score here is 93, or 94 for the home page.
- **Accents:** ignored, as in Rank Math, so "gói" and "gọi" count as the same word.
- **Word count:** a price or phone number such as 39.000.000 is one word. This also corrects the keyword density.
- **Keyword matching:** also finds the keyword inside a longer word, and gives the subheading points when the keyword is between two subheadings.
- **Images and videos:** the featured image and embedded frames, such as maps, are counted as Rank Math counts them.

**What you will notice**

- Most scores are a few points lower than before. The pages did not change; the old scores were too high. Example: the home page went from 89 to 84.
- A new line, "Chỉ có trên WordPress", shows the 7 points (5 on the home page) that cannot be earned here. Nothing needs fixing there.

**How it was checked**

Compared with Rank Math's own scoring code:

| Test | Same score before | Same score now |
|---|---|---|
| 362 page and keyword combinations from the website | 14 | 350 |
| 5,000 random test pages | about 20% | about 98%, never more than 4 points apart |

**Known differences**

- The other 12 combinations contain accents stored as separate characters. Rank Math cannot read them until they are retyped; this app can.
- WordPress can show 2 to 7 points more when Content AI or a table of contents plugin is used.
- A later version of Rank Math may change its rules.
