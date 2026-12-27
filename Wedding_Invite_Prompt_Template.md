# Wedding Invitation Website — Master Prompt Template

Fill in every `[PLACEHOLDER]` below, then paste the entire document as a single prompt to generate a complete wedding invitation website (index.html) and printable PDF version (invite_pdf.html).

---

## 1. COUPLE

| Field | Value |
|---|---|
| Groom full name (English) | `[GROOM_FULL_NAME_EN]` e.g. Mohit Kumar Chourasia |
| Groom first name | `[GROOM_FIRST_NAME]` e.g. Mohit |
| Bride full name (English) | `[BRIDE_FULL_NAME_EN]` e.g. Jyoti Kumari |
| Bride first name | `[BRIDE_FIRST_NAME]` e.g. Jyoti |
| Groom full name (Hindi) | `[GROOM_FULL_NAME_HI]` e.g. मोहित कुमार चौरसिया |
| Bride full name (Hindi) | `[BRIDE_FULL_NAME_HI]` e.g. ज्योति कुमारी |
| Monogram initials (2 letters for logo/SVG) | `[INITIALS]` e.g. MJ |

---

## 2. WEDDING EVENT

| Field | Value |
|---|---|
| Date (English) | `[DATE_EN]` e.g. 15 February 2027 |
| Date (Hindi) | `[DATE_HI]` e.g. १५ फरवरी २०२७ |
| Day of week (Hindi) | `[DAY_HI]` e.g. सोमवार |
| Time | `[TIME]` e.g. 7:00 PM IST |
| Venue name | `[VENUE_NAME]` e.g. Jain Milan |
| Venue address line 1 | `[VENUE_ADDR1]` e.g. Main Road, Hirapur |
| Venue address line 2 | `[VENUE_ADDR2]` e.g. Dhanbad, Jharkhand — 826001 |
| Google Maps link | `[MAPS_URL]` e.g. https://maps.google.com/?q=... |

### Additional ceremonies (optional — delete rows not needed)

| Ceremony | Date | Time | Venue |
|---|---|---|---|
| Mehendi | `[MEHENDI_DATE]` | `[MEHENDI_TIME]` | `[MEHENDI_VENUE]` |
| Haldi | `[HALDI_DATE]` | `[HALDI_TIME]` | `[HALDI_VENUE]` |
| Sangeet | `[SANGEET_DATE]` | `[SANGEET_TIME]` | `[SANGEET_VENUE]` |
| Reception | `[RECEPTION_DATE]` | `[RECEPTION_TIME]` | `[RECEPTION_VENUE]` |

---

## 3. GROOM'S FAMILY

### Grandparents
| Field | Value |
|---|---|
| Grandfather name (Hindi) | `[GROOM_DADA_HI]` e.g. स्व. चंद्रिका प्रसाद चौरसिया |
| Grandfather name (English) | `[GROOM_DADA_EN]` e.g. Late Chandrika Prasad Chourasia |
| Grandfather deceased? | `[GROOM_DADA_DECEASED]` Yes / No |
| Grandmother name (Hindi) | `[GROOM_DADI_HI]` e.g. स्व. राजेश्वरी देवी |
| Grandmother name (English) | `[GROOM_DADI_EN]` e.g. Late Rajeshwari Devi |
| Grandmother deceased? | `[GROOM_DADI_DECEASED]` Yes / No |

### Parents
| Field | Value |
|---|---|
| Father name (Hindi) | `[GROOM_FATHER_HI]` e.g. दीपक प्रसाद |
| Father name (English) | `[GROOM_FATHER_EN]` e.g. Deepak Prasad |
| Father deceased? | `[GROOM_FATHER_DECEASED]` Yes / No |
| Mother name (Hindi) | `[GROOM_MOTHER_HI]` e.g. सरिता देवी |
| Mother name (English) | `[GROOM_MOTHER_EN]` e.g. Sarita Devi |
| Mother deceased? | `[GROOM_MOTHER_DECEASED]` Yes / No |

---

## 4. BRIDE'S FAMILY

### Grandparents
| Field | Value |
|---|---|
| Grandfather name (Hindi) | `[BRIDE_DADA_HI]` e.g. स्व. लाल मोहन चौरसिया |
| Grandfather name (English) | `[BRIDE_DADA_EN]` e.g. Late Lal Mohan Chourasia |
| Grandfather deceased? | `[BRIDE_DADA_DECEASED]` Yes / No |
| Grandmother name (Hindi) | `[BRIDE_DADI_HI]` e.g. स्व. इंद्रा देवी |
| Grandmother name (English) | `[BRIDE_DADI_EN]` e.g. Late Indra Devi |
| Grandmother deceased? | `[BRIDE_DADI_DECEASED]` Yes / No |

### Parents
| Field | Value |
|---|---|
| Father name (Hindi) | `[BRIDE_FATHER_HI]` e.g. स्व. पंचानंद चौरसिया |
| Father name (English) | `[BRIDE_FATHER_EN]` e.g. Late Panchanand Chourasia |
| Father deceased? | `[BRIDE_FATHER_DECEASED]` Yes / No |
| Mother name (Hindi) | `[BRIDE_MOTHER_HI]` e.g. श्री माधुरी देवी |
| Mother name (English) | `[BRIDE_MOTHER_EN]` e.g. Sri Madhuri Devi |
| Mother deceased? | `[BRIDE_MOTHER_DECEASED]` Yes / No |

---

## 5. ASSETS (files to place in the same folder)

| File | Purpose | Notes |
|---|---|---|
| `[ENVELOPE_IMAGE]` | Envelope overlay on first screen | e.g. Envelop with MJ Intials.jpg |
| `[GANESHA_IMAGE]` | Decorative Ganesha image | e.g. ganesha.jpg |
| `[RADHA_KRISHNA_IMAGE]` | Decorative background on page 3 of PDF | e.g. radha-krishna.jpg |
| `[MONOGRAM_SVG]` | Couple's monogram/logo SVG | e.g. mj.svg |
| `[MUSIC_FILE]` | Background instrumental MP3 | e.g. Vaseegara-X-Zara-zara-Instrumental.mp3 |
| `[QR_CODE_SVG]` | QR code linking to the website | e.g. adfreeqr-code.svg |
| `photo1.jpg` … `photo5.jpg` | Couple photos for gallery | Rename your photos to photo1–photo5 |

---

## 6. COLOR THEME

Default theme is maroon + gold. Override if needed:

| Variable | Default | Your value |
|---|---|---|
| Primary (maroon) | `#8B1A1A` | `[COLOR_PRIMARY]` |
| Gold accent | `#C9973A` | `[COLOR_GOLD]` |
| Light gold | `#E8C97A` | `[COLOR_GOLD_LIGHT]` |
| Dark brown text | `#3D2B1F` | `[COLOR_BROWN]` |
| Page background | `#FDF6EC` | `[COLOR_BG]` |

---

## 7. FEATURES TO INCLUDE

Check all that apply (delete lines you don't want):

- [x] Animated envelope reveal on first load (click/tap to open)
- [x] Background music with play/pause toggle button
- [x] Couple's monogram SVG displayed on envelope
- [x] Bilingual content — Hindi (Devanagari) + English throughout
- [x] Family bio section with सुपौत्र/सुपौत्री/सुपुत्र/सुपुत्री labels (स्व. prefix for deceased)
- [x] Photo gallery (5 couple photos)
- [x] Venue section with map link button
- [x] Countdown timer to wedding day
- [x] Scroll-reveal animations on each section
- [x] Floating rose petals animation
- [x] Footer invitation message (bilingual)
- [x] Printable PDF version (invite_pdf.html) — 4 pages: cover, family bio, events, closing
- [x] QR code on PDF last page (blended with gold theme)
- [ ] RSVP button linking to WhatsApp — number: `[WHATSAPP_NUMBER]`

---

## 8. INVITATION MESSAGE

Use this or write your own:

**English:**
> With hearts full of joy and blessings of our families,
> **[GROOM_FIRST_NAME]** & **[BRIDE_FIRST_NAME]**
> joyfully invite you to witness the beginning of their forever.

**Hindi:**
> हर्ष और परिवारों के आशीर्वाद से परिपूर्ण हृदय के साथ,
> [GROOM_FULL_NAME_HI] एवं [BRIDE_FULL_NAME_HI],
> आपको अपने शाश्वत बंधन की शुरुआत का साक्षी बनने हेतु सादर आमंत्रित करते हैं।

---

## 9. TECHNICAL REQUIREMENTS

Generate two files:

### `index.html` — Digital website
- Single self-contained HTML file (all CSS + JS inline, no external JS frameworks)
- Google Fonts via CDN: Cinzel Decorative, Great Vibes, Rozha One, Yatra One, Baloo 2, Noto Serif Devanagari, EB Garamond
- CSS custom properties for all colors
- Mobile-first responsive design
- `preload="none"` on audio element (load on user interaction only)
- `<link rel="preload" as="image">` for the envelope image (LCP)
- No lazy loading on images

### `invite_pdf.html` — Print version
- Designed for A5 paper size, 4 pages
- Page 1: Cover with Ganesha, monogram, couple names, date
- Page 2: Family bio (groom + bride, bilingual)
- Page 3: Event details with Radha-Krishna background art
- Page 4: Closing message + QR code (gold-tinted, 44mm, decorative border)
- CSS `@page` and `@media print` rules included
- All images use root-level filenames (no subfolders)

---

## HOW TO USE THIS TEMPLATE

1. Copy this entire document
2. Fill in every `[PLACEHOLDER]` with the real value
3. Delete rows/features that don't apply
4. Paste the filled document as a prompt to Claude
5. Place all asset files in the same folder as the generated HTML files
6. Open `index.html` in a browser to preview
7. Deploy by dragging the folder to [Netlify Drop](https://app.netlify.com/drop)
