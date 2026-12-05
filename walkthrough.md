# Weekly Bulletin Translation Job Walkthrough (December 6, 2026)

We have successfully executed the weekly bulletin translation and publishing job for **December 6, 2026**.

## Summary of Completed Work

1. **Retrieved the Latest Korean Bulletin**:
   - Fetched the bulletin post `https://www.tvkcc.org/%eb%8c%80%eb%a6%bc-%ec%a0%9c2%ec%a3%bc%ec%9d%bc-%ec%9d%b8%ea%b6%8c-%ec%a3%bc%ec%9d%bc-12-06-2026%ec%a0%9c771%ed%98%b8/` (Title: `대림 제2주일 (인권 주일, 사회 교리 주간) / 12-06-2026(제771호)`).
   - Downloaded the official PDF from `https://www.tvkcc.org/wp-content/uploads/2026/12/12062026-771.pdf` to `2026-12-06.pdf`.

2. **Extracted Liturgical Info & Colors**:
   - Sunday Liturgical Title: **Second Sunday of Advent** (No. 771; parenthetical annotations omitted per style guide).
   - Liturgical Color Class: `liturgical-purple` (RGB `(0.4314, 0.1333, 0.3412)`, Hex `#6e2257` with `#fff` title).

3. **Extracted Sunday School & Priest Schedule**:
   - Analyzed the Page 1 schedule table and prayer list:
     - 12/6: Sunday School Y, Priest: Fr. Gerald
     - 12/13: Sunday School Y, Priest: Fr. Paul
     - 12/20: Sunday School N, Priest: Fr. Paul
     - 12/27: Sunday School N, Priest: Fr. Paul
   - Prayer list: `윤정의 알퐁소, 이순옥 데레사, 김정희 데레사, 정종락 필립보, 배정례 엘리사벳, 이데이빗 바오로, 이정수 비오, 권진주 마르가리타, 한규용 바오로, 한지아 클레어` (10 names; each wrapped in `<span>` tags with `&nbsp;` to prevent line break splits).

4. **Translated Community Events & Announcements**:
   - **Liturgy & Key Dates**: Includes 12/6 Basic Christian Faith Community Committee Meeting & Pastoral Council Meeting, 12/8 Education Committee Meeting, 12/13 Curia Annual General Gathering, 12/18 Penance Service & Confessions (7:00 PM, four visiting priests; confessionals: 3 Korean, 1 English), 12/24 Christmas Vigil Mass (8:00 PM, combined Korean/English) & Immanuel Festival, and 12/25 Solemnity of the Nativity of the Lord (9:00 AM, combined Korean/English) & CCOP Mass 11:00 AM.
   - **Community Events (`모임 안내`)**:
     - Mother of Love Curia Annual General Gathering: 12/13 (Sun) 11:00 AM - 2:00 PM, Room A
   - **Announcements (10 items, balanced 4 on Left and 6 on Right)**:
     - **Education Committee: 2026 Advent & Christmas `<Mul-dong-i>` Program**: 4-week Advent catechism quiz program (`education@tvkcc.com`).
     - **World Youth Day (WYD) Participants & Parents Meeting**: 12/12 (Sat) 6:00 PM in the Gym.
     - **TVKCC Ultreya 2026 Year-End Gathering**: 12/19 (Sat) 5:00 PM in the Gym (`ultreya@tvkcc.org`).
     - **St. Joseph Society / Men's Ministry Wine Group Purchase**: Limited-quantity holiday wine group purchase with Google Drive details link.
     - **"2026 Joyful Year-End Party" Hosted by St. Joseph Society / Men's Ministry**: 12/26 (Sat) in the Gym (time and fee TBA).
     - **2027 Daughters of St. Paul Bible School Accepting New Students**: Mail and online courses (`uus.pauline.or.kr`).
     - **2027 Catholic Catechetical Institute Correspondence Theology Course Accepting New Students**: 6-year mail correspondence theology course (`http://ci.catholic.or.kr`).
     - **Immanuel Festival · Share the Joy of Christmas Together**: 12/24 (Thu) after 8:00 PM Mass in the Church, plus 12/25 after 9:00 AM Mass recruitment.
     - **Annual Toy Drive Event**: Hosted by CRECE and run by TVCS volunteer group, 11/29 (Sun) – 12/13 (Sun), donation box next to the Chapel.
     - **Annual Giving Tree Event (Closes Today, December 6)**: Giving Tree table in the Church vestibule.

5. **Updated Pope's Monthly Intention & Offertory**:
   - Month: `December`
   - Title: `For single-parent families`
   - Text: `Let us pray for families experiencing the absence of a mother or father, that they may find support and accompaniment in the Church, and help and strength in the Faith during difficult times.`
   - Offertory: Mass Offertory ($2,026 Korean + $196 English), Annual Pledge ($4,590), Vocation Promotion ($120), Bishop's Appeal ($90), Total ($7,022).

6. **Automated Cross-Check**:
   - Validated static blocks and terminology consistency via `scripts/validate_bulletin.py` (0 static block errors, 0 translation inconsistencies).
   - Executed `scripts/check_facility_reservations.py` against `https://youngkjoo.github.io/ses-schedule/`.

7. **Generated Output & Published**:
   - Saved the Markdown draft to [weekly_translation_draft_2026-12-06.md](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/drafts/weekly_translation_draft_2026-12-06.md).
   - Generated the styled HTML page at [2026-12-06.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-12-06.html).
   - Updated navigation link on [2026-11-29.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-11-29.html) to link forward to December 6.
   - Updated main archive page [index.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/index.html) with the new December 2026 section and shifted `Latest` badge.
