# Schedule generator

A high school master schedule builder that runs entirely in the browser. Enter your courses, teachers, classes and student course requests, and it builds:

- a master schedule (which section meets when, with which teacher and in which room)
- teacher schedules
- class schedules (groups of students who travel together, like 901 or 12:1:1 A)
- subject schedules
- individual student schedules
- a list of anything it couldn't fit, with suggestions

It works like solving a logic puzzle. It tries many complete arrangements, keeps the best one, then keeps adjusting it one section at a time until every request fits or the search time runs out.

## Rules it never breaks

- No student, teacher, room or class is ever double-booked.
- Class sizes never go over the course's max size.
- Teachers teach every class in their own classroom.
- Teachers stay within their weekly and daily period limits.
- Nobody is scheduled during times marked unavailable (related services, duties, part-time days).
- Nothing is scheduled in periods a day doesn't have (for example, the last period on a shorter Friday).

## Using it

1. Open `index.html` in Chrome, or publish it with GitHub Pages (below).
2. **Setup:** school days, periods per day, shorter days, bell schedule and search time.
3. **Courses, Teachers, Rooms, Classes, Students:** type into the tables or paste rows straight from Google Sheets or Excel, with the header row included.
4. **Generate:** press *Generate schedules*, then look through the result tabs and download CSV files.

Times are written like `Tue3` (Tuesday period 3), `3` (period 3 every day) or `Fri` (all of Friday).

In the Students table, putting a student in a class gives them all of that class's shared courses. Use *Own courses* to add extra courses, or put a minus in front of a class course the student doesn't take (for example `-ALG1, GEO`).

## Privacy

All data stays in the browser on the computer you use it on. Nothing is uploaded, even when the page is hosted on GitHub Pages. Use **Save to file** to back up your data or move it to another computer, and **Open file** to load it again.

## Publishing on GitHub Pages

1. Create a new repository on GitHub and upload `index.html` and `README.md`.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two, the page is live at `https://<your-username>.github.io/<repository-name>/`.

Don't upload saved data files with real student information to a public repository.
