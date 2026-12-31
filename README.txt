NEW YEAR 2027 PORTAL — MOBILE SETUP

FILES
- index.html: page structure
- style.css: design and animations
- script.js: codes, wish text, photos and fireworks
- assets/photos/: add your own images here

CUSTOMIZE (open script.js)
- FIRST_CODE = "2027"
- SECOND_CODE = "surprise27"
- WISH_TEXT = your personal message
- SENDER_NAME = your display name
- PHOTO_FILES = ["photo1.jpg", "photo2.jpg", "photo3.jpg"]

PHOTO SETUP
Put your images in assets/photos/ and name them exactly:
photo1.jpg, photo2.jpg, photo3.jpg
Or change PHOTO_FILES to match your actual file names. JPG/PNG both work if
the names in PHOTO_FILES use the correct extension.

TEST
Open index.html in a browser or use an online HTML editor. Test both codes.
The first code opens the fireworks; after the 5-second intro, words appear
one by one. Tap Surprise Wish and enter the second code.

PUBLISH FROM A PHONE
1. Create a GitHub account and a new repository.
2. Upload index.html, style.css, script.js and the assets folder.
3. In repository Settings > Pages, choose Deploy from a branch, select main
   and /(root), then Save. Wait for the published site link.
4. Open the link on another phone and test it.

IMPORTANT PRIVACY NOTE
This is a static demo. Both codes are stored in script.js and can be found by
someone who inspects the website files. Do not use it to protect sensitive
photos or private information. For real privacy, add server-side code
verification and private image storage (for example, Supabase Edge Functions
and private Storage) before publishing.
