# Ereteti Dairy Sacco — Lab 4 + Lab 5 (DBT 1305)

Faiza Hassan Aden, DBT Year 1, Semester 3, Strathmore Institute.
Lab 4: **The Site, Served by PHP** — marked out of 20.
Lab 5: **The Site Meets Its Data** — marked out of 20, due **Thursday 19 November, 5:15 pm** (a push at 5:16 pm is late, per the lab sheet).

Both labs were done exactly from the lab sheets (`lab-W10-php-steps.pdf` and
`lab-W11-lab5-steps.pdf`), applied to Faiza's own six-page Ereteti site.
The lab sheets use Ereteti as the example site, so no example data was changed.

## What is in this folder

| File | What it is |
|---|---|
| `index.php` | Home — `$page_title = 'Welcome to Ereteti'` |
| `about.php` | About — `$page_title = 'About the sacco'` |
| `routes.php` | **Lab 5:** routes written by a loop over the `route` table |
| `contact.php` | Contact — `$page_title = 'Contact us'` |
| `register.php` | Membership form — `$page_title = 'Apply for membership'` |
| `deliveries.php` | **Lab 5:** deliveries for 12 Oct 2026 from MySQL, with count + empty-day handling |
| `process-register.php` | **Lab 4:** answers the membership form (POST) |
| `includes/header.php` | **Lab 4:** one shared top of every page (DOCTYPE → `</nav>`) |
| `includes/footer.php` | **Lab 4:** one shared bottom (Notices + footer → `</html>`) |
| `includes/db.php` | **Lab 5:** one database connection, `mysqli_connect('localhost', 'root', '', 'ereteti_web')` |

No `.html` pages remain, and no link in any page ends in `.html`.

## Lab 4 — what was done

1. **All six pages renamed to `.php`.** Nav links were also fixed: `about.html`,
   `routes.html`, `contact.html` and `register.html` used absolute links
   (`/index.html`, …) which break under `http://localhost/ereteti-sacco/`;
   they are now relative (`index.php`, …).
2. **`includes/header.php`** holds the common top. It keeps Faiza's Google Fonts,
   `css/style.css`, the favicon, the logo image and `<script src="js/main.js" defer>`.
   It prints each page's own title with `<?php echo $page_title; ?>` in both
   `<title>` and `<h1>`. Every page sets its own `$page_title` **before** the include.
   The nav has all six links; the "Join" link now reads **"Join us"** — that is
   the Lab 4 Step 3 prove-it change (change one word in `header.php` and all
   six pages change).
3. **`includes/footer.php`** holds the Notices aside and the footer, with the year
   from `<?php echo date('Y'); ?>` and the author normalised to **Faiza Hassan Aden**
   (her pages said Faiza Hassan Aden / Faiza Aden / Faiza Hassan).
   Her pages' inconsistencies were normalised: `about.html` had its `<header>`
   outside `<body>` and no CSS link; `routes.html`/`contact.html` had only
   4 nav links and no CSS link — all six pages now share the same header/footer.
4. **`process-register.php`** is exactly as the sheet gives it: `$routes =
   ['1' => 'Kiserian', '2' => 'Ngong', '3' => 'Rongai']`, `isset($_POST['first_name'])`
   check, "Thank you …" with name, route name and phone when submitted, and
   "No application" when opened directly. The Lab 4 "finish early" `foreach`
   loop over `$_POST` is at the end of the submitted branch.
5. **GET vs POST (Step 5):** the form stays on `method="post"`, and the comment at
   the top of `process-register.php` is finished in one sentence: *"post, because
   the form sends private details (name, phone, national ID), and POST keeps them
   out of the address bar where anyone could read or share them."*
6. **Bug fixed in `register.php`:** her route `<select>` had all three options
   with `value="Kiserian"`, so every application would have shown Kiserian.
   They are now `value="1"` Kiserian, `value="2"` Ngong, `value="3"` Rongai,
   as the sheet requires. The form posts to `process-register.php` and the four
   lab fields are exactly `first_name`, `last_name`, `phone`, `route`. Her other
   fields (`national_id`, `date_joined`, rules checkbox) were kept as they were.

## Lab 5 — what was done

1. **Database (Step 1) — Faiza must do this on her own XAMPP:** download
   `ereteti-lab5.sql` from Google Classroom and import it in phpMyAdmin to
   create the database `ereteti_web` (tables `route` 3 rows, `farmer` 8 rows,
   `milk_delivery` 474 rows). The `.sql` file does **not** go in the site folder
   or the repository. If `route` shows Gatundu instead of Kiserian / Ngong /
   Rongai, an old file was imported — import `ereteti-lab5.sql` again.
2. **`includes/db.php`** (Step 2) is exactly the sheet's connection file.
   `db-check.php` was created as the sheet says, then **deleted** after testing,
   as the sheet requires — it is not in this folder. To test the connection
   yourself on XAMPP, re-create it beside `index.php` with exactly this, open
   `http://localhost/ereteti-sacco/db-check.php`, check it says
   "Connected to the database.", then delete it again:
   ```php
   <?php
   require_once 'includes/db.php';
   echo 'Connected to the database.';
   ?>
   ```
3. **`routes.php`** (Step 3) is replaced with the sheet's version: it queries
   `SELECT route_name, collection_centre FROM route ORDER BY route_id` and a
   `while ($row = mysqli_fetch_assoc($result))` loop writes one `<section>` per
   route. The search box (`#route-search`) and `#route-count` from the sheet are kept.
4. **`deliveries.php`** (Step 4) keeps her Lab 3 form and JS checks exactly as
   they were. Only the sheet's changes were made: the top block queries
   `SELECT f.member_no, f.first_name, f.last_name, d.session, d.litres, d.accepted
   FROM milk_delivery d JOIN farmer f ON f.farmer_id = d.farmer_id
   WHERE d.delivery_date = '2026-10-12' ORDER BY f.member_no, d.session`;
   all six hand-typed `<tr>` rows are replaced by the `while` loop (member,
   farmer name, `ucfirst(strtolower(session))`, litres, Yes/No from `accepted`);
   the opening paragraph now says the table covers **all three routes** (it used
   to name only the Olepolos centre on the Kiserian route); the tfoot total cell
   is empty (`<td id="accepted-total"></td>`) so Lab 3's JavaScript fills it in.
   Expected against the real database (from the sheet, **not** hard-coded here):
   16 rows for 12 October, Joseph Kamau's morning is No, total **70.29**.
5. **Count + empty day (Step 5):** `$count = mysqli_num_rows($result);` is shown
   as "<count> deliveries on this day." after `<main>`, and the `<tbody>` is
   wrapped in `if ($count === 0)` showing "No deliveries recorded on this day."
   To prove both halves (sheet Step 5.4): change `'2026-10-12'` to `'2026-10-31'`
   and reload (a different day), then to `'2026-11-12'` (no data — the
   "No deliveries" message), then **put it back to `'2026-10-12'`**. The date
   in this folder is left at `2026-10-12`.

## How to run it (XAMPP)

1. Copy this whole `ereteti-sacco` folder to `C:\xampp\htdocs\ereteti-sacco`.
2. In the XAMPP control panel start **Apache** and **MySQL** (both green).
3. In phpMyAdmin, import `ereteti-lab5.sql` (from Google Classroom) to create
   `ereteti_web`. Check: `route` = 3 rows (Kiserian, Ngong, Rongai),
   `farmer` = 8 rows, `milk_delivery` = 474 rows.
4. Open `http://localhost/ereteti-sacco/index.php` — **never by double-clicking**
   a file; a `.php` page opened from the folder shows its code or downloads.
5. Check each page shows its own title in the tab, every nav link works, the
   register form submits and shows your name/phone/route name, and
   `process-register.php` opened directly shows "No application".

## Push to GitHub (Step 6)

From VS Code's terminal, inside the `ereteti-sacco` folder:

```bash
git add .
git commit -m "Lab 4 - the site served by PHP, with shared header and footer"
git push
```

then after Lab 5:

```bash
git add .
git commit -m "Lab 5 - routes and deliveries read from MySQL"
git push
```

Check on GitHub: `includes/db.php` is there, `routes.php` and `deliveries.php`
have changed, and `db-check.php` is gone. The `.sql` file is **not** in the
repository — the database lives in MySQL, not in the folder.

## What is still missing — Faiza must add these herself

These were **not** in the files she sent, so they are not in this folder:

- **`css/style.css` and `js/main.js`** — now included in this folder
  (`css/style.css`, `js/main.js`), copied from Faiza's files on 28 Nov.
  The routes search box and the deliveries accepted-total both depend on `main.js`.
- **`images/`** — now included in this folder (`images/logo-edairy.png`,
  `images/logo.png`, `images/collection-centre.jpg`, `images/first-cooler.jpg`,
  `images/collection-lorry.jpg`, `images/favicon-edairy.png`), plus
  `img/favicon.png`, copied from Faiza's files on 28 Nov.
- **`ereteti-lab5.sql`** — received from Faiza on 28 Nov and verified here:
  database `ereteti_web`, 6 tables, route 3 (Kiserian, Ngong, Rongai — no
  Gatundu), farmer 8, milk_delivery 474. For 12 Oct 2026 it has exactly 16
  rows, Joseph Kamau's morning is rejected (accepted 0), and the accepted
  total is 70.29 — matching the Lab 5 checklist. Import it in phpMyAdmin
  (see Lab 5 Step 1 above). It does **not** go in the GitHub repository.

## What was tested here — and what was not

Tested in this workspace (no PHP and no MySQL are installed here, so
`php -l` and a live run were **not** possible):

- No `.html` files and no `.html` links remain (grep: none).
- Every page sets `$page_title` before `include 'includes/header.php'`, and
  every page includes both `includes/header.php` and `includes/footer.php`.
- All `include`/`require_once` paths resolve to files that exist.
- Register form: `action="process-register.php" method="post"`, field names
  exactly `first_name`, `last_name`, `phone`, `route`; route values are
  `1`/`2`/`3` (bug fixed).
- `routes.php`: exact query from the sheet, `mysqli_fetch_assoc` loop, search
  box and `#route-count` present.
- `deliveries.php`: exact JOIN query and date `2026-10-12`, `$count` shown,
  empty-day `if ($count === 0)` branch, no hand-typed rows left, empty
  `<td id="accepted-total"></td>`, `ucfirst(strtolower(...))` for session.
- `process-register.php`: exact `$routes` array, `isset($_POST['first_name'])`
  branches, finished `// post, because …` comment, `foreach ($_POST …)` loop.
- Bracket/parenthesis balance check on every `.php` file: pass.

**Not tested here (Faiza must test on XAMPP):** serving the pages through
Apache, the MySQL connection (`db-check.php`), the routes loop output
(3 sections), the deliveries loop output (16 rows, total 70.29), the empty-day
message, and the form submit round-trip. Follow "How to run it" above.
