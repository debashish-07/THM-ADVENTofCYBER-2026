# Day 05: Open House
- **Date:** December 05, 2026
- **Focus:** Web Enumeration (`robots.txt`) & Document Metadata

## 🎯 Key Concepts & Findings
- **Crawler Directives:** `robots.txt` instructs search engine crawlers which paths not to index—frequently exposing sensitive directories during reconnaissance.
- **Metadata Leakage:** Document properties often retain author usernames (`jfrostwood` → **Jamie Frostwood**) that aid target profiling.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| File telling search engines which pages to skip | `robots.txt` |
| Username stored in report metadata | `jfrostwood` |
| Gazette staff member matching the username | `Jamie Frostwood` |
