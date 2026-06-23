# O2 Taxi – airport.o2taxi.com
### Complete GitHub Pages Website

**Phone:** 07923 360048  
**Email:** info@o2taxi.com  
**Domain:** airport.o2taxi.com  

---

## 📁 Full Website File Structure

```
airport.o2taxi.com/
│
├── index.html                    ← Homepage (DONE ✅)
├── airports.html                 ← All airports hub page
├── services.html                 ← Services overview
├── areas.html                    ← All areas hub page
├── about.html                    ← About O2 Taxi
├── contact.html                  ← Contact page
├── privacy.html                  ← Privacy policy
├── terms.html                    ← Terms of service
│
├── heathrow.html                 ← Heathrow transfers (DONE ✅)
├── gatwick.html                  ← Gatwick transfers
├── luton.html                    ← Luton transfers
├── stansted.html                 ← Stansted transfers
├── birmingham.html               ← Birmingham transfers
├── oxford.html                   ← Oxford airport
│
├── heathrow-thame.html           ← Heathrow from Thame (long-tail SEO)
├── heathrow-chinnor.html         ← Heathrow from Chinnor
├── heathrow-watlington.html      ← Heathrow from Watlington
├── heathrow-princes-risborough.html
├── heathrow-long-crendon.html
├── heathrow-haddenham.html
├── heathrow-aston-rowant.html
├── heathrow-benson.html
├── gatwick-thame.html
├── gatwick-chinnor.html
├── gatwick-watlington.html
├── luton-thame.html
├── luton-princes-risborough.html
├── stansted-thame.html
├── birmingham-thame.html
│
├── areas/
│   ├── thame.html               ← Taxi in Thame (DONE ✅)
│   ├── chinnor.html             ← Taxi in Chinnor
│   ├── watlington.html          ← Taxi in Watlington
│   ├── princes-risborough.html
│   ├── great-milton.html
│   ├── lewknor.html
│   ├── haddenham.html
│   ├── tetsworth.html
│   ├── towersey.html
│   ├── long-crendon.html
│   ├── worminghall.html
│   ├── oakley.html
│   ├── milton-common.html
│   ├── sydenham.html
│   ├── aston-rowant.html
│   ├── kingston-blount.html
│   ├── bledlow.html
│   ├── bledlow-ridge.html
│   ├── radnage.html
│   ├── benson.html
│   ├── nettlebed.html
│   ├── ewelme.html
│   └── britwell-salome.html
│
├── blog/
│   ├── index.html               ← Blog hub
│   ├── best-way-thame-heathrow.html
│   ├── heathrow-terminal-guide.html
│   └── taxi-vs-train-oxfordshire-airports.html
│
└── assets/
    ├── logo.png
    ├── og-image.jpg
    └── favicon.ico
```

---

## 🚀 GitHub Pages Setup (Step-by-Step)

### Step 1 – Create GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **New Repository**
3. Name it: `o2taxi-airport`
4. Set to **Public**
5. Click **Create Repository**

### Step 2 – Upload Files

**Option A (Easy – via browser):**
1. Open your new repository
2. Click **Add file → Upload files**
3. Drag all the website files in
4. Click **Commit changes**

**Option B (via Git command line):**
```bash
git init
git add .
git commit -m "Initial O2 Taxi website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/o2taxi-airport.git
git push -u origin main
```

### Step 3 – Enable GitHub Pages

1. In your repository, go to **Settings**
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main** / Folder: **/ (root)**
5. Click **Save**
6. GitHub will give you a URL like: `https://yourusername.github.io/o2taxi-airport`

---

## 🌐 Cloudflare DNS Setup (airport.o2taxi.com)

### Step 1 – Get your GitHub Pages IP addresses
GitHub Pages uses these IP addresses:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

### Step 2 – In Cloudflare Dashboard

1. Log in to [cloudflare.com](https://cloudflare.com)
2. Select your domain **o2taxi.com**
3. Go to **DNS → Records**
4. Add these records:

| Type  | Name    | Content             | Proxy  |
|-------|---------|---------------------|--------|
| A     | airport | 185.199.108.153     | ✅ ON  |
| A     | airport | 185.199.109.153     | ✅ ON  |
| A     | airport | 185.199.110.153     | ✅ ON  |
| A     | airport | 185.199.111.153     | ✅ ON  |

### Step 3 – Add CNAME in GitHub

1. In your repository, create a file named exactly: `CNAME`
2. Inside it, put ONLY this text (nothing else):
```
airport.o2taxi.com
```
3. Commit the file

### Step 4 – Enable HTTPS in GitHub Pages

1. Repository → Settings → Pages
2. Tick **Enforce HTTPS**
3. Wait 10–15 minutes for SSL to activate

---

## 📊 SEO Strategy Summary

### Priority Pages to Build First (Highest Traffic Potential)

1. **Homepage** – General airport transfers Oxfordshire
2. **heathrow.html** – Heathrow is the #1 searched airport
3. **areas/thame.html** – Biggest local town
4. **heathrow-thame.html** – High-intent long-tail keyword
5. **areas/chinnor.html** – Second biggest area
6. **gatwick.html** – Second most searched airport
7. **heathrow-chinnor.html** – Long-tail
8. **areas/watlington.html**
9. **luton.html** – Good for north Oxon
10. **areas/princes-risborough.html**

### Google Business Profile (CRITICAL)

Set up at: **business.google.com**
- Business name: **O2 Taxi**
- Category: **Taxi service**
- Phone: 07923 360048
- Website: airport.o2taxi.com
- Service area: Add all your villages and towns
- This is what makes you appear in Google Maps searches

### Blog Content Plan (Boosts Rankings)

Write one blog post per month. Start with:
1. "Best Way to Get from Thame to Heathrow Airport"
2. "Heathrow Terminal Guide – Which Terminal Is Your Airline?"
3. "Taxi vs Train from Chinnor to London Airports"
4. "How to Book an Airport Transfer in Oxfordshire"
5. "Early Morning Heathrow Transfers – What to Know"

---

## 📱 WhatsApp Business Setup

1. Download **WhatsApp Business** app
2. Set business name: **O2 Taxi**
3. Set phone: **07923 360048**
4. Add business description and hours
5. Create Quick Replies for common messages:
   - `/quote` → "Hi! To get a quote please tell us: pickup location, destination/airport, date, time and number of passengers."
   - `/book` → "To confirm your booking, please send: name, full pickup address, destination, date, time, passengers, and flight number."

---

## ✅ Pages Included in This Package

| File | Status | Description |
|------|--------|-------------|
| index.html | ✅ Complete | Full homepage with hero, booking form, airports, services, areas, reviews, contact |
| heathrow.html | ✅ Complete | Heathrow transfers page with all terminals, routes, FAQ, booking form |
| areas/thame.html | ✅ Complete | Thame local SEO page — use as template for all other area pages |

---

## 🔄 How to Create Remaining Area Pages

Each village page follows the **areas/thame.html** template. To create e.g. `areas/chinnor.html`:

1. Copy `areas/thame.html`
2. Find and replace all instances of "Thame" → "Chinnor"
3. Find and replace "OX9" → "OX39"  
4. Update the `<title>` and `<meta description>`
5. Update the `link rel="canonical"`
6. Update driving times to airports (Chinnor is closer to Heathrow)
7. Update nearby villages list
8. Save as `areas/chinnor.html`

Repeat for every village. Once you have 20+ area pages, you will dominate local search.

---

## 📞 Contact Details (Already Embedded)

- **Phone:** 07923 360048
- **WhatsApp:** wa.me/447923360048
- **Email:** info@o2taxi.com
- **Website:** airport.o2taxi.com
