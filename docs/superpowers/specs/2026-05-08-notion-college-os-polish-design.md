# Notion College OS — Polish + Smart Scheduling Design

**Date:** 2026-05-08  
**Status:** Approved by user  
**Models used:** MiniMax M2.5 Free (designer), Hy3 Preview Free (oracle)

---

## Overview

Polish and enhance the existing "🎓 Summer 2026 Hub" Notion workspace for college students. The current system is functional but needs visual polish and one key differentiator feature.

**Style Direction:** Modern Clean + Academic Aesthetic
- Fonts: Serif headers (academic feel) + clean sans-serif body
- Colors: Muted professional palette — navy (#2c3e50), slate (#f8f9fa), accent gold (#f4a261)
- Layout: Card-based, generous whitespace, consistent 12px/24px spacing scale
- Typography: h2 = 24px serif bold, h3 = 18px serif, body = 14px sans

---

## Priority 1: Grades Section (Visual Progress)

### Current State
Basic database with Score/Max Score/Weighted Score columns. Functional but visually flat.

### New Design
- **Progress bars** for each assignment (Score/Max Score visual fill)
- **Weighted Score column** auto-calculates contribution to final grade
- **Color-coded rows:** Green (done), Yellow (in progress), Red (overdue)
- **Summary header:** "Current GPA: 3.4 | 65% complete | 3 assignments due soon"

### Notion Implementation
- Add **Progress** formula property: `if(prop("Max Score") > 0, round(prop("Score") / prop("Max Score") * 100, "")`
- Add **Progress Bar** formula: `if(prop("Progress") >= 80, "🟢", if(prop("Progress") >= 50, "🟡", "⚪"))`
- Add **Status Color** formula: `if(prop("Days Until Due") <= 0, "🔴 Overdue", if(prop("Days Until Due") <= 3, "⭐ This Week", "📌 Normal"))`
- View: Group by **Status Color**, sort by **Days Until Due** ascending

### Missing Info to Add (2nd Pass)
- Weightings per assignment (already in DB, make visible)
- Final grade calculation formula at bottom
- Course filter (already in DB, surface it)

---

## Priority 2: Overall Navigation (Hub Header)

### Current State
Quote block with "🏫 Seneca Polytechnic · Summer 2026 · 2 Courses · Semester ends Aug 10, 2026"

### New Design
- **Hero header:** Logo + "🎓 Summer 2026 Hub" large serif title
- **Meta row:** 📅 Semester: May 12 – Aug 10, 2026 | 📚 2 Courses | 📌 8 Active Assignments
- **Next Up section:** Callout box showing nearest due date + quick link to assignment
- **Quick links:** 📂 Courses | 📌 Assignments | 📊 Grades | 📓 Notes | 📌 Contacts (button-style links)

### Notion Implementation
- Replace quote block with a **callout** (🎓 icon, blue background)
- Add **heading_1** "🎓 Summer 2026 Hub" (serif, 24px bold)
- Add **paragraph** with meta info (📅, 📚, 📌 icons)
- Add **link_preview** blocks for quick navigation
- Add **toggle** "🚨 Next Up" with formula: `if(prop("Days Until Due") <= 7, "⚠️ Due this week: " + prop("Name"), "")`

---

## Priority 3: Courses Section (2-Course Layout)

### Current State
Simple database view with 2 courses (SSW212, etc.)

### New Design
- **Course cards:** Icon + Course Name | Instructor | Credits | Meeting Times | Syllabus Link
- **Progress indicator:** Circular progress ring (e.g., SSW212: 65% complete)
- **Cleaner layout:** 2-column grid for the 2 courses, each card with:
  - Course emoji + title (h3, serif)
  - Meta: Instructor, Credits, Schedule
  - Quick links: Syllabus | Notes | Readings
  - Progress ring + "Week 6 of 12" label

### Notion Implementation
- **Gallery view** with 2 columns
- Add **Instructor** (text), **Credits** (number), **Meeting Times** (text), **Syllabus** (url) properties
- Add **Progress** formula: `if(prop("Total Assignments") > 0, round(prop("Completed") / prop("Total Assignments") * 100, 0)`
- Card cover: Course emoji + title

### Missing Info to Add (2nd Pass)
- Instructor office hours
- Syllabus link (already added above)
- Course description
- Linked notes & readings

---

## Priority 4: Schedule & Links (Master Calendar)

### Current State
Basic calendar database with assignment due dates.

### New Design
- **Week/Month toggle:** Switch between weekly blocks and monthly view
- **Class time blocks:** Color-coded by course (SSW212 = blue, etc.)
- **Assignment due indicators:** Red dot + "Due: Midterm Test" on calendar
- **Scannable:** Collapsible sections for "This Week", "Next Week", "Later"

### Notion Implementation
- **Calendar view** (default) + **Table view** (for scanning)
- Add **Course** relation property to link to Courses DB
- Add **Color** formula: `if(prop("Course") == "SSW212", "🔵", if(prop("Course") == "Other", "🟣", ""))`
- Add **This Week** formula: `if(and(prop("Date") >= now(), prop("Date") <= dateAdd(now(), 7, "days")), "📌 This Week", "")`

---

## Priority 5: Assignments (Board/Calendar)

### Current State
Board view with status columns (Not Started, In Progress, Done).

### New Design
- **Board view:** Color-coded cards by course (SSW212 = blue border)
- **Calendar view:** Due dates plotted on a visual calendar overlay
- **Status tracking:** Not Started (gray) → In Progress (blue) → Done (green)
- **Priority system:** 🔴 Urgent flag, ⭐ This Week highlight

### Notion Implementation
- **Board view:** Group by **Status**, sort by **Due Date**
- Add **Course Color** formula: `if(prop("Course") == "SSW212", "🔵 Blue", "⚪ Gray"))`
- Add **Priority** select: "🔴 Urgent", "⭐ This Week", "📌 Normal"
- Add **Days Until Due** formula: `dateBetween(prop("Due Date"), now(), "days")`

### Missing Info to Add (2nd Pass)
- Submission links
- Group members
- File attachments
- Linked course

---

## Smart Scheduling (The Differentiator)

### What It Means
**Auto-block study time (A):** Notion suggests optimal study slots based on calendar + assignment due dates  
**Study load balancer (C):** Distributes work evenly across the week, prevents cramming  
**Priority-aware (B) (optional):** Automatically reschedules when high-priority assignments appear  

### Implementation (Notion-side)
- **Notion formula:** `if(Days Until Due <= 3, "🔴 Urgent", if(Days Until Due <= 7, "⭐ This Week", "📌 Normal"))`
- **Notion automation:** Button property → "Auto-Schedule" that opens a form to block time
- **Integration:** Pull from Assignments DB → auto-populate calendar blocks`

### User Workflow
1. Student enters assignment with due date
2. Notion auto-flags priority (🔴, ⭐, 📌)
3. Student clicks "Auto-Schedule" button
4. Form suggests study blocks based on calendar availability
5. Student confirms → blocks added to Schedule & Links calendar

**Note:** AI study assistant features (summarizing readings, generating practice questions) are NOT included — students will use ChatGPT or their preferred AI tool for that. This OS focuses purely on scheduling and organization.

---

## What Stays the Same
- **Notes & Readings** — structure works, just needs visual polish later
- **Contacts** — database works, add Type field for filtering (Instructor vs. Peer)
- **Important Dates** — keep as-is, works well

---

## Next Steps
1. ✅ Design approved (this doc)
2. ⏭� Invoke `writing-plans` skill to create implementation plan
3. 🛠️ Implement section by section (Priority 1 → 5, then Smart Scheduling)
4. 🎨 Use Playwright MCP for browser testing (added to opencode.json, enable when ready)

---

**Design complete. Ready for implementation planning.**
