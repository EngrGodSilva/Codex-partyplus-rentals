# PartyPlus Rentals

Responsive single-page website for PartyPlus Rentals in Benin City. The site uses plain HTML, CSS, and JavaScript and can be served as a static site.

## Media files

The page expects these supplied files in an `assets/` folder at the repository root:

- `hero-video.mp4`
- `hero-poster.jpg`
- `service-chairs.jpg`
- `service-canopies-tables.jpg`
- `service-generator.jpg`

The video poster also acts as its fallback. The GitHub connector used for this change cannot upload local binary files, so add the five supplied media files to `assets/` before publishing to display the images and video.

## Enquiry storage

The browser form stores submissions in that visitor's local storage under `partyplus_enquiries`. This is not a server-side inbox. The confirmation offers Telegram sharing and copying the summary.

## Silva assistant

An embed location for the Silva Botpress webchat is noted in `index.html`. Add its deployment script when available.
