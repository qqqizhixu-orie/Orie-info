ORIE — DIGITAL PET ID (V5)

Files:
- index.html: the website
- assets/orie.webp: Orie's original portrait
- assets/orie-autumn.webp: Orie among autumn leaves
- assets/orie-flowers.webp: Orie beside flowers

How to update:
1. Open index.html in a text editor.
2. Search for: const PET_DATA = {
3. Edit the relevant values in that object.
4. Save the file and refresh the browser.

Phone numbers:
- phoneDisplay is the number shown on the page.
- phoneTel is the number used by the Call and SMS links.
- Use international format for phoneTel, e.g. +61488858887.

Photos:
- Put extra photos in the assets folder.
- Add entries to PET_DATA.photos, e.g.
  { src: "./assets/orie-2.jpg", caption: "little adventures", alt: "Orie outdoors" }

Publishing:
Upload index.html and the entire assets folder together to your static website host.
The Google Maps home link and the microchip number are visible to anyone who can open
this public NFC page. Consider the privacy implications before publishing.
