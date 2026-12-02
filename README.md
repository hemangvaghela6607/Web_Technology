<div align="center">

# 🌐 Web Technology (`01CE1306`)

### Complete Coursework, Lab Practicals, Classroom Exercises & Final E-Commerce Project

*Department of Computer Science & Engineering • Semester III • Marwadi University*

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4.3.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome_6.5-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)](https://fontawesome.com/)

[Final Project](#-final-project--shoe-nexus) •
[Lab Practicals](#-lab-practicals-precticals) •
[Classwork](#-classwork--topic-exercises-class_works) •
[Lab Manuals](#-lab-manuals--outputs-lab_pdfs) •
[Getting Started](#️-getting-started)

</div>

---

## 📌 About This Repository

This repository is a complete portfolio of my coursework for **Web Technology (`01CE1306`)** during **Semester III** at **Marwadi University** (Faculty of Engineering and Technology, Department of Computer Science & Engineering).

It progresses step by step from core **HTML5** semantics and **CSS3** styling to responsive frameworks (**Bootstrap 5** and **Tailwind CSS**), interactive **Vanilla JavaScript** applications, and a full **13-page E-Commerce Storefront + Admin Console (`SHOE NEXUS`)**.

### 🛠️ Skills & Concepts Covered

| Area | Topics & Implementation Details |
| :--- | :--- |
| **HTML5** | Semantic structure, complex tables (`rowspan` / `colspan`), multi-field registration & checkout forms, media embedding |
| **CSS3** | Inline/Internal/External CSS, basic & attribute selectors, pseudo-classes & pseudo-elements, backgrounds, positioning, 2D/3D transforms, transitions, `@keyframes` animations, Flexbox, CSS Grid, Multi-column layout, `@media` responsiveness |
| **UI Frameworks** | **Bootstrap 5.3** (Navbar, Grid, Cards, Buttons, Scrollspy, Tables) & **Tailwind CSS 4** (Utility-first responsive product pages) |
| **JavaScript** | DOM manipulation, form validation with Regular Expressions, show/hide password toggles, quiz timer & score tracking, interactive checkout modals, `alert`/`prompt`/`confirm` dialogs |

---

## 📁 Repository Structure

```text
Web_Technology/
├── WT_Final_Project_shoes_nexus/      # 🏆 Final Project: SHOE NEXUS E-Commerce & Admin Panel
│   ├── admin/                         # Admin Console (6 HTML pages)
│   │   ├── css/admin.css              # Admin layout & component styling (661 lines)
│   │   ├── dashboard.html             # Executive Overview metrics & tables
│   │   ├── products.html              # Products Catalog Management
│   │   ├── orders.html                # Orders & Shipment Tracking
│   │   ├── users.html                 # Customer Accounts & VIP Members
│   │   ├── messages.html              # Customer Inquiries & Feedback
│   │   └── login.html                 # Admin Portal Sign In
│   ├── css/                           # Modular Storefront Stylesheets
│   │   ├── style.css                  # Master white-theme design system (1,430 lines)
│   │   ├── home.css                   # Homepage sections & campaign styles (516 lines)
│   │   ├── shop.css                   # Catalog & filter styles (328 lines)
│   │   ├── cart.css                   # Shopping bag & checkout styles (353 lines)
│   │   ├── login.css                  # Auth form styles (273 lines)
│   │   ├── contact.css                # Contact & FAQ styles (274 lines)
│   │   ├── about.css                  # Brand story styles (193 lines)
│   │   └── blog.css                   # Blog layout styles (157 lines)
│   ├── images/                        # Storefront media & UI preview screenshots
│   ├── index.html                     # Landing Page
│   ├── shop.html                      # Footwear Catalog
│   ├── about.html                     # About Us
│   ├── blog.html                      # Sneaker Care & Blog
│   ├── cart.html                      # Shopping Cart, Checkout & JS Order Success Modal
│   ├── contact.html                   # Contact Us & FAQs
│   └── login.html                     # Customer Login & Register
│
├── Precticals/                        # 🧪 Lab Practicals (Labs 1–14) & Mini-Projects
│   ├── Lab_1_A.html – Lab_14_A.html   # Graded lab exercises
│   ├── demo.html                      # Bootstrap Student Dashboard practice
│   └── PAC.html                       # Kyoto Escape | Travel Planner (482 lines)
│
├── Class_works/                       # 📚 Classroom Practice & Unit Exercises
│   ├── unit_1/                        # CSS3 fundamentals, selectors, backgrounds, animations & Gaming Overlay
│   ├── unit_2/                        # Flexbox, multi-column layout, login card & Bootstrap grid/forms
│   ├── Jigar_dave/                    # Brew & Bean Coffee UI & Bootstrap Scrollspy extra lab
│   └── extraBox.html                  # JavaScript alert/prompt/confirm demo
│
├── Lab_PDF'S/                         # 📄 Official Lab Manuals & Merged Outputs
│   ├── 01CE1306_WT_LabManualpdf__2026_07_21_11_31_38 (1).pdf
│   ├── WT_LabManual - For Portal (1).pdf
│   └── Lab_Out_Puts_merged.pdf
│
├── images/                            # 🖼️ Shared campus/event images
├── package.json                       # Project dependencies (Bootstrap, Tailwind CSS, @tailwindcss/vite)
└── package-lock.json
```

---

## 🏆 Final Project — `SHOE NEXUS`

Located in [`WT_Final_Project_shoes_nexus/`](./WT_Final_Project_shoes_nexus), **SHOE NEXUS** is a 13-page **Premium Footwear & Sneakers** e-commerce frontend featuring a clean white-theme design system, a dark luxury campaign banner, CSS-only mobile drawer navigation, and a dedicated Admin Console.

### 🛍️ Customer Storefront (7 Pages)

| Page | File | Key Sections & Functionality |
| :--- | :--- | :--- |
| **Homepage** | [`index.html`](./WT_Final_Project_shoes_nexus/index.html) | Hero (*Engineered For Speed, Crafted For Style.*), *Shop by Category*, *The Black & Gold Heritage Drop* campaign banner, *Trending Footwear*, and *What Runners Say* testimonials |
| **Shop Catalog** | [`shop.html`](./WT_Final_Project_shoes_nexus/shop.html) | Full footwear catalog layout, category links, search icon, and responsive mobile drawer navigation |
| **Shopping Cart & Checkout** | [`cart.html`](./WT_Final_Project_shoes_nexus/cart.html) | *Your Shopping Bag*, checkout form, newsletter signup, and interactive JavaScript order confirmation popup (`showOrderSuccess()`, `closeOrderSuccess()`) |
| **About Us** | [`about.html`](./WT_Final_Project_shoes_nexus/about.html) | *Our Story & Mission*, *Redefining Everyday Footwear Comfort*, *Built for Performance*, and *What Drives Us* |
| **Sneaker Blog** | [`blog.html`](./WT_Final_Project_shoes_nexus/blog.html) | *Footwear Care & Trends* editorial articles and guides |
| **Contact & FAQs** | [`contact.html`](./WT_Final_Project_shoes_nexus/contact.html) | *Get in Touch with Our Team* contact form and customer FAQ section |
| **Login & Register** | [`login.html`](./WT_Final_Project_shoes_nexus/login.html) | Customer authentication & registration forms |

### 🛠️ Admin Console (6 Pages — `admin/`)

| Page | File | Key Features |
| :--- | :--- | :--- |
| **Admin Sign In** | [`admin/login.html`](./WT_Final_Project_shoes_nexus/admin/login.html) | Dedicated admin portal login screen |
| **Dashboard** | [`admin/dashboard.html`](./WT_Final_Project_shoes_nexus/admin/dashboard.html) | *Executive Overview* sidebar layout with KPI metric cards (Total Revenue `₹48,24,500`, Total Orders `1,280`, Active Models `36`) and summary tables |
| **Products Catalog** | [`admin/products.html`](./WT_Final_Project_shoes_nexus/admin/products.html) | *Products Catalog Management* with product forms and management action tables |
| **Orders & Delivery** | [`admin/orders.html`](./WT_Final_Project_shoes_nexus/admin/orders.html) | *Orders & Shipment Tracking* management table |
| **Customers** | [`admin/users.html`](./WT_Final_Project_shoes_nexus/admin/users.html) | *Customer Accounts & VIP Members* management table |
| **Messages** | [`admin/messages.html`](./WT_Final_Project_shoes_nexus/admin/messages.html) | *Customer Inquiries & Feedback* inbox with reply/action forms |

<details>
<summary><strong>📸 UI Preview Screenshots (Stored in <code>WT_Final_Project_shoes_nexus/images/</code>)</strong></summary>

| Storefront Previews | Admin Console Previews |
| :--- | :--- |
| [`index.html.png`](./WT_Final_Project_shoes_nexus/images/index.html.png) — Home | [`login.ht.png`](./WT_Final_Project_shoes_nexus/images/login.ht.png) — Admin Login |
| [`shop.html.png`](./WT_Final_Project_shoes_nexus/images/shop.html.png) — Shop Catalog | [`dashboar.png`](./WT_Final_Project_shoes_nexus/images/dashboar.png) — Dashboard |
| [`cart.html.png`](./WT_Final_Project_shoes_nexus/images/cart.html.png) — Cart & Checkout | [`products.png`](./WT_Final_Project_shoes_nexus/images/products.png) — Products |
| [`about.html.png`](./WT_Final_Project_shoes_nexus/images/about.html.png) — About Us | [`orders.h.png`](./WT_Final_Project_shoes_nexus/images/orders.h.png) — Orders |
| [`blog.html.png`](./WT_Final_Project_shoes_nexus/images/blog.html.png) — Blog | [`users.ht.png`](./WT_Final_Project_shoes_nexus/images/users.ht.png) — Users |
| [`contact.html.png`](./WT_Final_Project_shoes_nexus/images/contact.html.png) — Contact | [`messages.png`](./WT_Final_Project_shoes_nexus/images/messages.png) — Messages |
| [`login.html.png`](./WT_Final_Project_shoes_nexus/images/login.html.png) & [`reg.html.png`](./WT_Final_Project_shoes_nexus/images/reg.html.png) — Auth | |

</details>

---

## 🧪 Lab Practicals (`Precticals/`)

### Core HTML5 & CSS3 (Labs 1 – 6)

| Lab | File | Title & Description | Key Concepts |
| :--- | :--- | :--- | :--- |
| **Lab 1** | [`Lab_1_A.html`](./Precticals/Lab_1_A.html) | **Marwadi University CSE Timetable** — Semester III Division EV1 schedule | HTML `<table>`, `rowspan`, `colspan`, `cellpadding` |
| **Lab 2A** | [`Lab_2_A.html`](./Precticals/Lab_2_A.html) | **Student Registration Form** — Structured multi-input academic registration form | HTML `<form>`, inputs, labels, selects |
| **Lab 2B** | [`Lab_2_B.html`](./Precticals/Lab_2_B.html) | **Employee Registration Form** — Multi-field employee onboarding form | HTML `<form>`, radio/checkbox/date inputs |
| **Lab 3** | [`Lab_3_A.html`](./Precticals/Lab_3_A.html) | **Placement Dashboard** — Responsive dashboard with KPI cards (`250`, `40`, `180`, `72%`) and placement table | Gradients, box shadows, `@media`, HTML tables |
| **Lab 4** | [`Lab_4_A.html`](./Precticals/Lab_4_A.html) | **Marwadi University Portal** — Hero banner, *Program Specific Outcomes* (PSO 1–3), *Courses Offered* (B.Tech CE/IT, M.Tech CE, MBA), *Event Gallery*, and *Top Recruiters* | CSS Flexbox, hero overlay, responsive navigation |
| **Lab 5** | [`Lab_5_A.html`](./Precticals/Lab_5_A.html) | **Personal Portfolio (`Hemang Vaghela`)** — Sections for *About Me*, *Education*, *Skills*, *Projects* (*Online Shoe Store* & *Internship Finder System*), and *Contact Me* | CSS layout, cards, hover navigation |
| **Lab 6A** | [`Lab_6_A.html`](./Precticals/Lab_6_A.html) | **Animations & Flex Showcase** — *Bouncing Loader*, *Photo Gallery*, and *Flex Container & Child* | `@keyframes` animations, Flexbox |
| **Lab 6B** | [`Lab_6_B.html`](./Precticals/Lab_6_B.html) | **Photo Gallery** — Dedicated gallery grid layout | CSS image gallery |
| **Lab 6C** | [`Lab_6_C.html`](./Precticals/Lab_6_C.html) | **Flex Container & Flex Child** — Demonstrating proportional flex sizing (`flex: 1`, `flex: 2`) | CSS Flexbox alignment |

### CSS Frameworks & JavaScript Apps (Labs 7 – 14 & Practice)

| Lab | File | Title & Description | Tech Stack |
| :--- | :--- | :--- | :--- |
| **Lab 7** | [`Lab_7_A.html`](./Precticals/Lab_7_A.html) | **Student Dashboard** — Profile card (*Hemang Vaghela*, CSE Sem 3), KPI cards (`85%`, `5`, `3`, `8.2`), *Semester Subjects* table, and *Exam Information* | Bootstrap 5.3, JS |
| **Lab 8** | [`Lab_8_A.html`](./Precticals/Lab_8_A.html) | **Responsive Marwadi University Page** — Collapsible navbar, Vision & Mission cards, PSOs, Courses, Gallery, and Top Recruiters | Bootstrap 5.3, JS |
| **Lab 9** | [`Lab_9_A.html`](./Precticals/Lab_9_A.html) | **Product Card with Checkout** — Interactive product showcase cards paired with a checkout form | Bootstrap 5.3, CSS3, JS |
| **Lab 10** | [`Lab_10_A.html`](./Precticals/Lab_10_A.html) | **ROLEX Watch Product Page** — Luxury product showcase (*Premium Materials*, *Reliable Movement*, *Built to Last*, *Loved by thousands*) | Tailwind CSS, JS |
| **Lab 11** | [`Lab_11_A.html`](./Precticals/Lab_11_A.html) | **ROLEX Watch Product Page (Refined)** — Streamlined Tailwind CSS product showcase variant | Tailwind CSS, JS |
| **Lab 13** | [`Lab_13_A.html`](./Precticals/Lab_13_A.html) | **Student Registration with Live Validation** — Validated form checking Enrollment No., Name, Email, 10-digit Indian mobile number, strong Password rules, Confirm Password, Address, Gender, and Branch, plus Show/Hide password toggle | HTML5, CSS3 Grid, Vanilla JS (RegEx) |
| **Lab 14** | [`Lab_14_A.html`](./Precticals/Lab_14_A.html) | **Quiz Quest** — 10-question timed quiz app (`15s` per question) with live progress bar, instant visual answer feedback, score counter, and results summary screen | HTML5, CSS3, Vanilla JS |
| **Demo** | [`demo.html`](./Precticals/demo.html) | **Student Dashboard Practice** — Extended Bootstrap dashboard layout | Bootstrap 5.3, JS |
| **Practice** | [`PAC.html`](./Precticals/PAC.html) | **Kyoto Escape \| Travel Planner** — Multi-section responsive travel site with *Fushimi Inari*, *Historic Gion*, *Arashiyama*, itinerary, trip budget, packing checklist, and trip planner form | HTML5, CSS3 Variables, `@media` |

---

## 📚 Classwork & Topic Exercises (`Class_works/`)

### Unit 1 — CSS3 Fundamentals, Effects & Custom Demos (`Class_works/unit_1/`)

| Category | Files | Concepts Covered |
| :--- | :--- | :--- |
| **CSS Integration** | `1_inlineCss.html`, `2_internalCss.html`, `3_externalCss.html` | Inline `style=""`, `<style>` block, external `.css` linking |
| **Selectors & Pseudo** | `4_BasicSelctor.html`, `4_class_id.html`, `5_PseudoClass.html`, `6_PseudoElement.html`, `7_PseudoAttribute.html` | Tag, `.class`, `#id`, `:hover`/`:link`, `::first-line`/`::before`, `[attr]` selectors |
| **Backgrounds** | `8_backgroundcolor.html`, `9_background-image_url.html`, `10_background-size.html`, `11_background-attachment.html`, `12_background-image.html` | Named/RGB/Hex colors, `url()`, `auto`/`contain`/`cover`, `fixed`/`scroll` |
| **Transforms & Motion** | `17_transform.html`, `17_transform1.html`, `18_transition.html`, `19_animation.html` | `translate`, `rotate`, `scale`, smooth `transition`, `@keyframes` |
| **Positioning** | `20_position.html` | `static`, `relative`, `absolute`, `fixed`, `sticky` positioning |
| **Custom Project** | [`demo.html`](./Class_works/unit_1/demo.html) | **Hemang Gaming Overlay** — Custom animated dark-theme stream overlay (`1,464` lines of HTML/CSS/JS) |

### Unit 2 — Layout & Bootstrap (`Class_works/unit_2/`)

| File | Topic |
| :--- | :--- |
| `btn.html` | Bootstrap button classes and variants |
| `grid.html` | Bootstrap responsive column grid system |
| `reg.html` | Bootstrap-styled Student Registration form |
| `pro1.html` | CSS Flexbox container & box spacing |
| `pro2.html` | CSS multi-column text layout (`column-count: 3`, `column-gap: 30px`) |
| `pro3.html` | Centered Login Card UI in HTML & CSS |

### Extra Classwork (`Class_works/Jigar_dave/` & `extraBox.html`)

- [`Jigar_dave/Coffee.html`](./Class_works/Jigar_dave/Coffee.html) & [`style.css`](./Class_works/Jigar_dave/style.css) — **Brew & Bean** (*Good Coffee. Good Mood.*) landing page
- [`Jigar_dave/Lab_8_extra.html`](./Class_works/Jigar_dave/Lab_8_extra.html) — Bootstrap **Scrollspy** navigation demo
- [`extraBox.html`](./Class_works/extraBox.html) — JavaScript built-in dialog boxes (`alert()`, `prompt()`, `confirm()`)

---

## 📄 Lab Manuals & Outputs (`Lab_PDF'S/`)

| File | Description |
| :--- | :--- |
| [`01CE1306_WT_LabManualpdf__2026_07_21_11_31_38 (1).pdf`](./Lab_PDF'S/01CE1306_WT_LabManualpdf__2026_07_21_11_31_38%20(1).pdf) | Official Web Technology (`01CE1306`) Lab Manual |
| [`WT_LabManual - For Portal (1).pdf`](./Lab_PDF'S/WT_LabManual%20-%20For%20Portal%20(1).pdf) | Portal reference copy of the WT Lab Manual |
| [`Lab_Out_Puts_merged.pdf`](./Lab_PDF'S/Lab_Out_Puts_merged.pdf) | Merged PDF of lab practical output screenshots |

---

## ⚙️ Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/hemangvaghela6607/Web_Technology.git
   cd Web_Technology
   ```

2. **Open in browser or Live Server**
   - **Storefront:** Open [`WT_Final_Project_shoes_nexus/index.html`](./WT_Final_Project_shoes_nexus/index.html)
   - **Admin Console:** Open [`WT_Final_Project_shoes_nexus/admin/login.html`](./WT_Final_Project_shoes_nexus/admin/login.html)
   - **Lab Practicals / Classwork:** Open any `.html` file inside [`Precticals/`](./Precticals) or [`Class_works/`](./Class_works) directly in your browser (or launch via VS Code **Live Server**).

3. **Install npm dependencies (optional)**
   ```bash
   npm install
   ```
   > Includes `bootstrap` (`^5.3.8`), `tailwindcss` (`^4.3.3`), and `@tailwindcss/vite` (`^4.3.3`).

---

<div align="center">

### 👤 Author

**Hemang Vaghela**  
B.Tech Computer Science & Engineering • Marwadi University  
[![GitHub](https://img.shields.io/badge/GitHub-hemangvaghela6607-181717?style=flat-square&logo=github)](https://github.com/hemangvaghela6607)

</div>
