# Weekly Bulletin Translation Job Walkthrough (December 13, 2026)

We have successfully executed the weekly bulletin translation and publishing job for **December 13, 2026**.

## Summary of Completed Work

1. **Retrieved the Latest Korean Bulletin**:
   - Used the attached Korean bulletin PDF (`대림 제3주일 (자선 주일) / 2026년 12월 13일 / 제772호`) saved locally as `2026-12-13.pdf`, with conventional remote link `https://www.tvkcc.org/wp-content/uploads/2026/12/12132026-772.pdf`.

2. **Extracted Liturgical Info & Colors**:
   - Sunday Liturgical Title: **Third Sunday of Advent** (No. 772; parenthetical annotations omitted per style guide).
   - Liturgical Color Class: `liturgical-purple` (RGB `(0.4314, 0.1333, 0.3412)`, Hex `#6e2257` with `#fff` title).

3. **Extracted Sunday School & Priest Schedule**:
   - Analyzed the Page 1 schedule table and Page 3 prayer list:
     - 12/13: Sunday School Y, Priest: Fr. Paul
     - 12/20: Sunday School N, Priest: Fr. Paul
     - 12/27: Sunday School N, Priest: Fr. Paul
     - 1/3: Sunday School N, Priest: Fr. Gerald
   - Prayer list: `윤정의 알퐁소, 이순옥 데레사, 김정희 데레사, 정종락 필립보, 배정례 엘리사벳, 이데이빗 바오로, 이정수 비오, 권진주 마르가리타, 한규용 바오로, 한지아 클레어` (10 names; each wrapped in `<span>` tags with `&nbsp;` to prevent line break splits).

4. **Translated Community Events & Announcements**:
   - **Liturgy & Key Dates**: Includes 12/13 Curia Annual General Gathering, 12/18 Penance Service & Confessions (7:00 PM, four visiting priests; confessionals: 3 Korean, 1 English), 12/24 Christmas Vigil Mass (8:00 PM, combined Korean/English) & Immanuel Festival, 12/25 Solemnity of the Nativity of the Lord (9:00 AM, combined Korean/English) & CCOP Mass 11:00 AM, and 12/30 Weekday Evening Mass (7:30 PM, Chapel).
   - **Community Events (`모임 안내`)**:
     - Mother of Love Curia Annual General Gathering: 12/13 (Sun) 11:00 AM - 2:00 PM, Room A
     - Matthew #1 & #2: 12/18 (Fri) 7:30 PM, Room A
   - **Announcements (9 items, balanced 4 on Left and 5 on Right)**:
     - **Education Committee: 2026 Advent & Christmas `<Mul-dong-i>` Program**: 4-week Advent catechism quiz program (`education@tvkcc.com`).
     - **Annual Giving Tree Event Fundraising Results**: Raised $4,635 to be delivered through CCOP to local neighbors in need.
     - **TVKCC Ultreya 2026 Year-End Gathering**: 12/19 (Sat) 5:00 PM in the Gym (`ultreya@tvkcc.org`).
     - **Confirmation Certificates & Photos Distribution**: Pick up at the office desk in front of the Chapel before or after Mass.
     - **"2026 Joyful Year-End Party" Hosted by St. Joseph Society / Men's Ministry**: 12/26 (Sat) in the Gym (time and fee TBA).
     - **Annual Toy Drive Event**: Hosted by CRECE and run by TVCS volunteer group, 11/29 (Sun) – 12/13 (Sun), donation box next to the Chapel.
     - **2027 Daughters of St. Paul Bible School Accepting New Students**: Mail and online courses (`uus.pauline.or.kr`).
     - **2027 Catholic Catechetical Institute Correspondence Theology Course Accepting New Students**: 6-year mail correspondence theology course (`http://ci.catholic.or.kr`).
     - **Charity Committee Seeking Helping Hands**: Outreach request link for community members in need.

5. **Updated Pope's Monthly Intention & Offertory**:
   - Month: `December`
   - Title: `For single-parent families`
   - Text: `Let us pray for families experiencing the absence of a mother or father, that they may find support and accompaniment in the Church, and help and strength in the Faith during difficult times.`
   - Offertory: Mass Offertory ($1,694 Korean + $867 English), Annual Pledge ($4,290), Vocation Promotion ($180), Bishop's Appeal ($175), Total ($7,206).

6. **Automated Cross-Check**:
   - Validated static blocks and terminology consistency via `scripts/validate_bulletin.py` (0 static block errors, 0 translation inconsistencies).
   - Executed `scripts/check_facility_reservations.py` against `https://youngkjoo.github.io/ses-schedule/`.

7. **Generated Output & Published**:
   - Saved the Markdown draft to [weekly_translation_draft_2026-12-13.md](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/drafts/weekly_translation_draft_2026-12-13.md).
   - Generated the styled HTML page at [2026-12-13.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-12-13.html).
   - Updated navigation link on [2026-12-06.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-12-06.html) to link forward to December 13.
   - Updated main archive page [index.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/index.html) with December 13 and shifted `Latest` badge.
