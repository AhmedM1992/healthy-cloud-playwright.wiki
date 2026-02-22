# Gruppenplatz Healthy cloud – Test Plan

**Website:** [https://gruppenplatz.healthycloud.de/HC_GP_Public_Pages/](https://gruppenplatz.healthycloud.de/HC_GP_Public_Pages/)

---

## 1. Test Plan

### 1.1 Search


| Area               | Test focus                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Functional**     | Search by city and search by postal code (PLZ) both work; "Gruppen suchen" triggers search; result count ("X Ergebnisse") updates; list shows practice cards (name, address, groups count, free places, Details link); **results in "Ergebnisse" are reflected on the map**; pagination appears when needed and "go to page N" works; empty/invalid input behavior; no results message check. |
| **Non-functional** | Search response time; result list renders without layout shift; combobox accessible (label, focus); mobile layout and touch targets.                                                                                                                                                                                                                                                                                     |


### 1.2 Filters


| Area               | Test focus                                                                                                                                                                                                                                                                                                                               |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Functional**     | Filter panel opens/closes; each filter (Alter, Verfahren, Versicherungsart, Indikation, Terminverfügbarkeit, Format der Gruppe, Geschlecht Therapeut:in, Gruppenzusammensetzung, Sprache) can be changed; results update after apply; combined filters work; "Alle" clears selection, "Alle Filter löschen" deletes all selected filters |
| **Non-functional** | Filter apply performance; filter options readable and not truncated.                                                                                                                                                                                                                                                                     |


### 1.3 Map


| Area               | Test focus                                                                                                                                                                                                                                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Functional**     | Map loads; **markers match the "Ergebnisse" list** (same result set reflected on map after search by city or PLZ); zoom in/out work; map extent updates with search/filters; **clicking a result number on the map zooms to that place and shows the corresponding results**; map on practice detail shows correct location. |
| **Non-functional** | Map load time; no console errors; map usable on small viewports.                                                                                                                                                                                                                                                             |


### 1.4 Request therapist (Anfragen)


| Area               | Test focus                                                                                                                                |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Functional**     | "Anfragen" on a group card opens request flow; asks for login or sign up if the user is not logged in, submit and success/error feedback. |
| **Non-functional** | Form accessible; loading state on submit; error messages clear.                                                                           |


### 1.5 Therapist details page


| Area               | Test focus                                                                                                                                                                                                                                                                                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Functional**     | **Address:** Page shows the **correct address in text** and a **map widget** with **zoom in/out** (same location as address). **Therapiegruppen:** Clicking **"Details"** on a group card opens a **modal**; verify **modal content** (e.g. group name, free appointments). **Anfragen:** Clicking **"Anfragen"** opens the request flow. |
| **Non-functional** | Modal and Anfragen overlay accessible; map widget loads without errors.                                                                                                                                                                                                                                                                               |


---

## 2. Regression Checklist


| #   | Tests                                                                    | Test type         | Reason                                                                 |
| --- | ------------------------------------------------------------------------ | ----------------- | ---------------------------------------------------------------------- |
| 1   | Full Therapy request flow: fill form, submit, confirm success/email             | Manual/Automation | Verifies the critical scenario of requesting the therapist             |
| 2   | Search by city name (e.g. Berlin) returns results                        | Automation        | Deterministic, high run frequency, fast to automate.                   |
| 3   | Search by postal code (PLZ, e.g. 10117) returns results                  | Automation        | Same as above; critical path; PLZ is primary search input.             |
| 4   | After search (city or PLZ), Ergebnisse list and map show same result set | Automation        | Core consistency; assert list count and map markers reflect same data. |
| 5   | Clicking result number on map zooms to that place and shows results      | Automation        | Key map interaction; assert zoom change and result display.            |
| 6   | Empty search or invalid input handling                                   | Automation        | Clear pass/fail.                                                       |
| 7   | Result count matches displayed cards and pagination                      | Automation        | Logic check; easy to assert.                                           |
| 8   | Pagination: next/previous and page numbers work                          | Automation        | Repetitive, stable selectors.                                          |
| 9   | "Details" button opens correct practice detail page (URL and title)      | Automation        | Core navigation; URL/title assertions are reliable.                    |
| 10  | Filter panel opens and closes                                            | Automation        | Simple UI state.                                                       |
| 11  | Apply single filter and verify results update                            | Automation        | Core filter behavior; can assert count or content.                     |
| 12  | Apply multiple filters and verify results                                | Automation        | Combination logic; good regression catch.                              |
| 13  | Map loads and shows markers                                              | Automation        | Can assert map container and marker presence.                          |
| 14  | "Anfragen" opens request flow                                            | Automation        | Critical path; assert visible form or next step.                       |
| 15  | Search response time                                                     | Automation        | Performance regression; measurable.                                    |
| 16  | No critical console errors on search and detail page                     | Manual            | Quick sanity check.                                                    |
| 17  | Screen reader and label correctness for search and filters               | Manual            | Accessibility requires human verification.                             |
| 18  | Map marker clustering and overlap on different zoom levels               | Manual            | Visual and interaction judgment.                                       |
| 19  | Cross-browser testing                                                    | Manual            | Visual and minor behavioral differences.                               |
| 20  | Mobile: search, filters, map, Details, Anfragen flow                     | Manual            | Touch, layout, and viewport-specific checks.                           |


---

## 3. Recommendations (What to Automate vs Manual)

- **Automate:** Search by **city and by PLZ**; all search and filter result logic (inputs, counts, pagination); **Ergebnisse list and map in sync** (same result set); **clicking result number on map zooms and shows results**; navigation to detail page; map presence and zoom; Anfragen entry point; basic performance and console checks. These are stable, high-value, and run often.
- **Keep manual:** Accessibility, visual map behavior (clustering/overlap), full Anfragen end-to-end (form + submit), cross-browser and device-specific UX. These need human judgment, real environments, or are costly to maintain as automated tests.

