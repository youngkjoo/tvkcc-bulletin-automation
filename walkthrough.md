# Weekly Bulletin Translation Job Walkthrough (December 20, 2026)

We have successfully executed the weekly bulletin translation and publishing job for **December 20, 2026**.

## Summary of Completed Work

1. **Retrieved the Latest Korean Bulletin**:
   - Used the attached Korean bulletin PDF (`대림 제4주일 / 2026년 12월 20일 / 제773호`) saved locally as `2026-12-20.pdf`, with conventional remote link `https://www.tvkcc.org/wp-content/uploads/2026/12/12202026-773.pdf`.

2. **Extracted Liturgical Info & Colors**:
   - Sunday Liturgical Title: **Fourth Sunday of Advent** (No. 773).
   - Liturgical Color Class: `liturgical-purple` (RGB `(0.4314, 0.1333, 0.3412)`, Hex `#6e2257` with `#fff` title).

3. **Extracted Sunday School & Priest Schedule**:
   - Analyzed the Page 1 schedule table and Page 3 prayer list:
     - 12/20: Sunday School N, Priest: Fr. Paul
     - 12/27: Sunday School N, Priest: Fr. Paul
     - 1/3: Sunday School N, Priest: Fr. Gerald
     - 1/10: Sunday School N, Priest: Fr. Paul
   - Prayer list: `윤정의 알퐁소, 이순옥 데레사, 김정희 데레사, 정종락 필립보, 배정례 엘리사벳, 이데이빗 바오로, 이정수 비오, 권진주 마르가리타, 한규용 바오로, 한지아 클레어` (10 names; each wrapped in `<span>` tags with `&nbsp;` to prevent line break splits).

4. **Translated Community Events & Announcements**:
   - **Liturgy & Key Dates**: Includes 12/24 Christmas Vigil Mass (8:00 PM, combined Korean/English; Manger Offering) & Immanuel Festival, 12/25 Solemnity of the Nativity of the Lord (9:00 AM, combined Korean/English) & Immanuel Festival & CCOP Mass 11:00 AM, 12/30 Weekday Evening Mass (7:30 PM, Chapel), 1/1 Solemnity of Mary, the Holy Mother of God (9:30 AM, Chapel; note: no separate Marian Devotion Mass in January), 1/3 Solemnity of the Epiphany of the Lord & Basic Christian Faith Community Committee, and 1/9 Comitium (Legion of Mary) One-Day Retreat.
   - **Community Events (`모임 안내`)**:
     - Faith Community Leaders: 1/3 (Sun) 10:45 AM, Room A
   - **Announcements (8 items, balanced 3 on Left and 5 on Right)**:
     - **Education Committee: Mul-dong-i Answer Sheet Collection**: Submit by 12/27 to the box on the table in front of the Chapel or email `education@tvkcc.com`.
     - **Catholic Bible Life Movement: Ministers of the Word Meeting & Monthly Training**: 12/21 (Mon) via Zoom (7:00 PM Monthly Meeting, 7:30 PM Monthly Training with Fr. Maron Cheun Young-su).
     - **Christmas Music, Fr. Peter Kim Jae-Deok's Talk "Joy to the World!", & Movie *Christmas with The Chosen: Holy Night***: 12/20 (Sun) 5:00 PM – 7:00 PM PST / 8:00 PM – 10:00 PM EST via Zoom (KAPA / Catholic Peace Times).
     - **"2026 Joyful Year-End Party" Hosted by St. Joseph Society / Men's Ministry**: 12/26 (Sat) 4:30 PM – 8:45 PM in the Gym ($35 early-bird by 12/20, $40 after, free for students/children).
     - **Immanuel Festival Performance Team Rehearsal**: 12/20 (Sun) 12:00 PM in the Church.
     - **Confirmation Certificates & Photos Distribution**: Pick up at the office desk in front of the Chapel before or after Mass.
     - **Charity Committee Seeking Helping Hands**: Outreach request link for community members in need.
     - **Thank You!**: Year-end gratitude note to parishioners.

5. **Updated Pope's Monthly Intention & Offertory**:
   - Month: `December`
   - Title: `For single-parent families`
   - Text: `Let us pray for families experiencing the absence of a mother or father, that they may find support and accompaniment in the Church, and help and strength in the Faith during difficult times.`
   - Offertory: Mass Offertory ($2,258.15 Korean + $494 English), Annual Pledge ($9,579.42), Vocation Promotion ($390), Bishop's Appeal ($460), Total ($13,181.57).

6. **Automated Cross-Check**:
   - Validated static blocks and terminology consistency via `scripts/validate_bulletin.py` (0 static block errors, 0 translation inconsistencies).
   - Executed `scripts/check_facility_reservations.py` against `https://youngkjoo.github.io/ses-schedule/`.

7. **Generated Output & Published**:
   - Saved the Markdown draft to [weekly_translation_draft_2026-12-20.md](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/drafts/weekly_translation_draft_2026-12-20.md).
   - Generated the styled HTML page at [2026-12-20.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-12-20.html).
   - Updated navigation link on [2026-12-13.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/bulletins/2026-12-13.html) to link forward to December 20.
   - Updated main archive page [index.html](file:///Users/youngjoo/Vibe/TVKCC%20Jubo/docs/index.html) with December 20 and shifted `Latest` badge.
