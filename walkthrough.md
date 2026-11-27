# Weekly Bulletin Translation Job Walkthrough (November 29, 2026)

We have successfully executed the weekly bulletin translation and publishing job for **November 29, 2026**.

## Summary of Completed Work

1. **Retrieved the Latest Korean Bulletin**:
   - Fetched the bulletin post `https://www.tvkcc.org/%eb%8c%80%eb%a6%bc-%ec%a0%9c1%ec%a3%bc%ec%9d%bc-11-29-2026%ec%a0%9c770%ed%98%b8/` (Title: `대림 제1주일 / 11-29-2026(제770호)`).
   - Downloaded the official PDF from `https://www.tvkcc.org/wp-content/uploads/2026/11/11292026-770.pdf` to `2026-11-29.pdf`.

2. **Extracted Liturgical Info & Colors**:
   - Sunday Liturgical Title: **First Sunday of Advent** (No. 770).
   - Liturgical Color Class: `liturgical-purple` (RGB `(0.4314, 0.1333, 0.3412)`, Hex `#6e2257` with `#fff` title; updated `docs/style.css` and `bulletin_style_guide.md` to match the Korean PDF header).

3. **Extracted Sunday School & Priest Schedule via Extraction**:
   - Analyzed the Page 1 schedule table and prayer list:
     - 11/29: Sunday School N, Priest: Fr. Paul
     - 12/6: Sunday School Y, Priest: Fr. Gerald
     - 12/13: Sunday School Y, Priest: Fr. Jim
     - 12/20: Sunday School N, Priest: Fr. Paul
   - Prayer list: `윤정의 알퐁소, 이순옥 데레사, 김정희 데레사, 정종락 필립보, 배정례 엘리사벳, 이데이빗 바오로, 이정수 비오, 권진주 마르가리타, 한규용 바오로, 한지아 클레어` (10 names; each wrapped in `<span>` tags with `&nbsp;` to prevent line break splits).

4. **Translated Community Events & Announcements**:
   - **Liturgy & Key Dates**: Includes 11/29 First Sunday of Advent, 12/3 Holy Hour, 12/5 Marian Devotion Mass, 12/6 Basic Christian Faith Community Committee Meeting & Pastoral Council Meeting, 12/13 Curia Annual General Gathering, and 12/18 Penance Service & Confessions (7:00 PM, four visiting priests; confessionals: 3 Korean, 1 English).
   - **Community Events (`모임 안내`)**:
     - Matthew #3: 12/5 (Sat) 4:30 PM, Room A
   - **Announcements (11 items, balanced 5 on Left and 6 on Right)**:
     - **Joachim and Anna Society 2026 Year-End Gathering**: Today, 11/29 (Sun) 11:00 AM – 2:30 PM at The Bridges Club House in San Ramon.
     - **Confirmation Reunion**: Today, 11/29 (Sun) 12:15 PM in the Church for Sept 27 confirmands.
     - **Liturgical Service Sign-Up Notice**: Universal Prayer and Offertory Presentation volunteers via QR/Google Form (`https://forms.gle/8TGfLEFif63REXRH6`).
     - **Education Committee: 2026 Advent & Christmas `<Mul-dong-i>` Program**: 4-week Advent catechism quiz program (`education@tvkcc.com`).
     - **World Youth Day (WYD) Participants & Parents Meeting**: 12/12 (Sat) 6:00 PM in the Gym.
     - **2027 Daughters of St. Paul Bible School Accepting New Students**: Mail and online courses (`uus.pauline.or.kr`).
     - **2027 Catholic Catechetical Institute Correspondence Theology Course Accepting New Students**: 6-year mail correspondence theology course (`http://ci.catholic.or.kr`).
     - **Immanuel Festival · Share the Joy of Christmas Together**: 12/24 (Thu) after 8:00 PM Mass in the Church; sign up by today 11/29 (Sun), plus 12/25 after 9:00 AM Mass recruitment.
     - **Annual Giving Tree Event**: Hosted by CCOP and run by TVCS volunteer group, 11/22 (Sun) – 12/6 (Sun) at the Giving Tree table in the Church vestibule.
     - **Annual Toy Drive Event**: Hosted by CRECE and run by TVCS volunteer group, 11/29 (Sun) – 12/13 (Sun), collection box next to the Chapel.
     - **Charity Committee Seeking Helping Hands**: Outreach request link for community members in need.

5. **Updated Pope's Monthly Intention & Offertory**:
   - Month: `November`
   - Title: `For the proper use of wealth`
   - Text: `Let us pray for the proper use of wealth, that not succumbing to the temptation of selfishness, it may always be put at the service of the common good and solidarity of those who have less.`
   - Offertory: Mass Offertory ($1,676 Korean + $256 English), Annual Pledge ($2,820.23), Vocation Promotion ($140), Bishop's Appeal ($140), Total ($5,032.23).

6. **Automated Cross-Check**:
   - Validated static blocks and terminology consistency via `scripts/validate_bulletin.py` (0 static block errors, 0 translation inconsistencies).
   - Executed `scripts/check_facility_reservations.py` against `https://youngkjoo.github.io/ses-schedule/` (Matthew #3 matched 100%).

7. **Generated Output & Published**:
   - Saved the Markdown draft to [weekly_translation_draft_2026-11-29.md](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/drafts/weekly_translation_draft_2026-11-29.md).
   - Generated the styled HTML page at [2026-11-29.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-11-29.html).
   - Updated `.liturgical-purple` in [style.css](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/style.css) and [bulletin_style_guide.md](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/bulletin_style_guide.md).
   - Updated navigation link on [2026-11-22.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-11-22.html) to link forward to November 29.
   - Updated main archive page [index.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/index.html) with November 29 and shifted `Latest` badge.
