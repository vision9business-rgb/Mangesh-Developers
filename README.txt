MANGESH DEVELOPERS — WEBSITE
=============================

STRUCTURE
---------
index.html          Home
projects.html       Project portfolio
about.html          Company story, leadership and design partners
contact.html        Contact details and enquiry form
beleza-royale.html  Beleza Royale project detail
casa-joy.html       Casa Joy project detail
lazy-bay.html       Lazy Bay project detail

DEPLOY TO VERCEL (STATIC HTML)
------------------------------
1. Create a new GitHub repository.
2. Upload all files and folders from this package to the repository root.
3. In Vercel, choose Add New → Project and import that GitHub repository.
4. Framework Preset: Other.
5. Root Directory: ./
6. Build Command: leave empty.
7. Output Directory: ./
8. Deploy.

No build step, Node runtime, or framework is required. All pages are linked using relative paths and can be hosted as a static site.

LOCAL PREVIEW
-------------
Open index.html in a browser, or run:
python3 -m http.server 8000
Then visit http://localhost:8000

MOBILE
------
Responsive layouts, a compact mobile navigation menu, touch-friendly links,
stacked content sections and mobile-scaled typography are included.

CONTACT FORM
------------
The enquiry form opens the visitor's email application with a prefilled message
to md@mangeshdevelopers.com. It does not store submissions on a server.
For a database-backed form, connect a form service or serverless endpoint later.

LEADERSHIP PROFILE
------------------
The About page identifies Kirti Nerlekar as Owner & Managing Director, as
confirmed by the client. Supporting public references include the Mangesh
Developers Bliss Residency project page and Goa RERA's Beleza Royale project
record. The profile copy is intentionally limited to verifiable professional
information.

BEFORE LAUNCH
-------------
- Replace any placeholder/legacy project imagery with approved final assets.
- Confirm project status, availability, specifications and RERA details before
  publishing or advertising.
- Test all enquiry links and phone links on a mobile device.
- Connect a domain in Vercel after deployment.
