## MVP

For the MVP, the site must allow for any Internet user to access unauthenticated, read-only endpoints and use searching to access the Glosses.

1. Every Gloss and Witness must have a URI that resolves to a JSON-LD representation of the object (a RERUM object) and one that is a webpage URL, which will be provided as the "cite as" location.
2. Any individual profile page is available as a GET (browser address) and JSON-LD is made available through RERUM.
3. Query/filter POSTs do not need to be CORS and should be restricted to the galleryofglosses.org site.
4. The managed lists can be exposed to the user as aggregating documents, though they are not directly useful.

## Phase 2

If we meet all these goals, or following the successful delivery of the site in August, authenticated services may be added to GoG.

1. Registration can be managed through the same Rerum Users portal as glossing-entries.
2. Authentication can provide CORS access to query POSTs.
3. Logged in users can contribute or modify the Glosses at glossing.rerum.io.
4. Users can control their contribution profile and remember certain glosses or queries (probably with localStorage, not like a cloud).
5. External services can use authentication to access the data endpoints for GoG and modify or extend them.