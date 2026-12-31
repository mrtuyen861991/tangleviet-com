# Tang Lễ Việt website

Replaces the WordPress site at tangleviet.vn. Status: test site deployed at tangleviet.com (six pages, admin with login, HTTPS behind Nginx, isolated SQLite database). Live site tangleviet.vn is untouched.

## Rules

- Build only the approved pages; the rest wait for the user's page review.
- Do not change tangleviet.vn, DNS or any live system without the user's explicit approval.
- Never commit passwords or customer data. The one database allowed here is `database/tangleviet.db` (the user asked for it on 2026-12-28): website content only, with `admin_users`, `admin_sessions`, `enquiries` and `speed_visits` empty.
- The user is non-technical: use plain language and exact steps.

## Scope at launch

- Browse and contact only. No cart, checkout or customer accounts.
- Old form entries and orders stay in a private backup; only active cases are imported.
- The approved home page design is `../TLV Web/tangleviet-live/index.html`. Rebuild it cleanly; do not copy the WordPress markup.
- Platform base: `../hoavieng-admin-web-handoff` (see `docs/adr/0001-build-on-the-hoa-vieng-admin-handoff.md`).

## This repo and the server

- `tangleviet-com` = the code of `web-admin-hub` (git remote `hub`) + starting content in `database/` + `deploy/`. Change the code in `web-admin-hub`, then merge it here.
- `deploy/install.sh` installs and updates. The site has its own user, Node, port (8196, local only), data folder (`/var/lib/tangleviet-com`, mode `700` / DB `600`) and hardened systemd service (blocking `/var/data`, `/var/www`, PostgreSQL, MySQL, etc.), so other sites and databases on the server are not touched. See `docs/connection-flow.md` for the full connection flow, Nginx/SSL setup (`deploy/nginx-tangleviet.com.conf`), and admin creation (`deploy/create-admin.sh`).
- `database/` is used only when the server has no database yet. After that the server's copy is the real one; never overwrite it.
- `/etc/tangleviet-com.env` controls `SITE_PASSWORD` (leave empty to open the test site without Basic Auth) and can override `SITE_LIVE`. `deploy/tangleviet-com.service` sets `SITE_LIVE=1` because this server is the real website; a line `SITE_LIVE=0` in the env file hides it from Google again.

- This public copy ships six pages: home, the 39, 49 and 69 triệu packages, about and contact. Other menu links show "Trang này chưa sẵn sàng" until their pages are added. Posts are listed only once a page `tin-tuc` with `<ul class="news">` exists.

## Run and test

- `npm start`, then http://localhost:8096/ (admin: `/web-admin.html`). `npm test` runs the checks. No npm packages are needed.
- Code and content are separate. This folder is code only. The database, uploaded images and backups are in `../web-admin-hub-data/` (or `DATA_DIR`), never in git. Never write content into the code folder.
- To update: stop the server, replace or `git pull` this folder, `npm start`. A version that changes the database first saves `backups/before-update-….db`. Migrations may only add; never drop or rewrite stored content.
- `public/img` holds pictures that ship with the design. Stored pages use them, so do not delete or rename any. Deleting one in the admin library only hides it (`cms_media_hidden`).
- Page content lives in the database (`tangleviet.db`). `site/pages/` only fills a new database and serves "restore original".
- `npm run edit` starts the hub in edit mode (`server/html-files.js`): each page is also a file in `html/` in the data folder. Saving the file or saving in the admin updates the other; replaced content stays in "Lịch sử". `npm start` separates them again. Posts are not included.
- Posts (`type = 'post'` in `cms_pages`) are written in the admin under "Bài viết" and store only their text; `site/views/bai-viet.html` is the page around it. Published posts appear on `/tin-tuc/` by themselves, laid out by `site/views/tin-tuc.html`. `server/blog.js` fills both views; the style is `public/css/blog.css`. The 7 topics are in `admin/js/topics.js`; staff choose one in the post editor (column `topic`), otherwise it comes from words in the title.
- The menu and footer are edited in the admin under "Menu và footer" and kept in the `cms_frame` table; `DEFAULT_FRAME` in `server/frame.js` is only used until the first save, so changing it later changes nothing on a site that has saved its own.
- Every editor has a "Mã HTML" window (`admin/js/code-box.js`): paste code or upload a file. It only fills the editor; what the server accepts is still decided by `cleanHtml`, `cleanFrame` and `cleanSiteMap`.
- Scheduled posts have `status = 'scheduled'` and `scheduled_at` in UTC; `publishDue` in `server/db.js` publishes them on the first request after that time.
- "Nhập từ Excel" (`admin/js/post-import.js`) saves posts one by one through the normal API. Paths on this computer work for an Admin at the hub's own computer only, never with `NODE_ENV=production` or `TRUST_PROXY=1`.
- Backups: the server writes one copy a day to `backups/` in the data folder (14 kept, plus `backups/uploads/`). To restore, stop the server, delete `tangleviet.db-wal` and `tangleviet.db-shm`, and copy the chosen backup over `tangleviet.db`. Never copy only `tangleviet.db` by hand: recent changes are in the `-wal` file.
- Behind a proxy also set `TRUST_PROXY=1` (login lockout per visitor), and make sure the proxy adds `X-Forwarded-For` and keeps the `Host` header. Copy `backups/` to another machine.
- Hosting panels (cPanel, DirectAdmin "Setup Node.js App") load the startup file instead of running it, so there the startup file is `app.js`, not `server.js`. On the test site set `NODE_ENV=production`, `TRUST_PROXY=1` and `SITE_PASSWORD` (one password for the whole site); never `SITE_LIVE`.
- Before going live set `NODE_ENV=production` (secure cookies, no first-account screen) behind HTTPS, and `SITE_LIVE=1` (allows search engines). Create the first Admin before setting production.

## Decided for the first version

- Two access levels: Admin (everything) and Editor (pages and images only).
- Enquiries (decided 2026-12-28): the module `server/enquiries.js` saves them and emails the To, Cc and Bcc addresses set under "Chức năng" (To starts as info.tangleviet@gmail.com). The email is sent from the Gmail account set there, with its app password. Admins only, deleted after 12 months, off until an Admin turns it on under "Chức năng". Off means nothing is saved and the forms ask visitors to call.
- Website speed: the module `server/speed.js` collects LCP, INP and CLS from visitors' browsers with Google's web-vitals library (`public/js/web-vitals.js`, an unchanged copy). Admins only, no personal data, deleted after 90 days, off until an Admin turns it on. While off, pages do not load its scripts.
- Website icon: Admins change it under "Chức năng" > "Biểu tượng website" (`server/icon.js`, table `site_icon`). `public/img/favicon.png` and `apple-touch-icon.png` are the originals, used until then and after "Dùng lại logo TLV".
- Tracking (asked for 2026-12-31): the module `server/tracking.js` (menu "Mã chuyển đổi") keeps the IDs of Tag Manager, Analytics, Google Ads, Facebook Pixel and ChatGPT Pixel, and own code for `<head>` and the footer. Admins only, closed to the AI key. Codes run only with `SITE_LIVE=1`. The first Tag Manager ID `GTM-NSN6GVP5` already contains the company's Google Ads and Analytics: do not enter those again. It makes each public page's security policy; own code gets a nonce, page content never does.
- AI access (asked for 2026-12-29): the module `server/ai.js` accepts one key, made by an Admin under "Chức năng" > "Khóa AI". Widened by the user the same day: the AI may do everything with pages, posts, pictures, menu, footer, site map, redirects, icon and Excel import, including publish and delete. Still closed: accounts, enquiries, speed report, dashboard, the key itself, files on this computer. Without status `published`, new work is a draft and a change to a published page is a suggestion (rows in `cms_page_versions` with `replaced_by = 'AI đề xuất'`). Publish or delete only when the user asked for that item. Never widen this further without asking the user.
- To add or edit content on the website, use the console `node tools/ai.js` (run it without arguments for help): `local` is http://localhost:8096, `live` is tangleviet.com. The user runs `login` and pastes the key; it is kept in `~/.tlv-ai.json`. Never ask for the key in chat. Pictures go up first (`image`), then the page that uses them.
- The Gmail app password is in `gmail-app-password.txt` in the data folder: never in git, the database or the backups. After restoring onto a new machine, enter it again.
- Unused sections of the handoff admin are left out, not just hidden.

## Undecided: ask, do not assume

- Which pages to keep: `docs/page-review.md`
- Whether coffin prices are shown
- Server provider and who is responsible for it (location: Vietnam)

## Agent skills

### Issue tracker

Issues are tracked in this repo's GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels are used. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.
