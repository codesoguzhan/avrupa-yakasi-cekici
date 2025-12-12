# 🚨 Avrupa Yakası Çekici – Next.js SEO-Optimized Web Project

A fully SEO-optimized, high-performance towing service website built with **Next.js**, designed for real client use.  
This project focuses on **local SEO**, **dynamic routing**, **structured data**, and **conversion-oriented UI design**, making it ideal for service businesses.

Live Demo: *(Vercel linkini buraya ekleyebilirsin)*

---

## 🚀 Features

- **Next.js App Router** architecture
- **Dynamic district pages** (`/ilce/[slug]`)
- **Full SEO integration**
  - Dynamic metadata per page
  - Canonical URLs
  - OpenGraph tags
  - JSON-LD (LocalBusiness + FAQ + Service schemas)
  - Sitemap & robots auto-generation
- **Responsive UI** with TailwindCSS
- **Smooth animations** using Framer Motion
- **Google Analytics + Tag Manager** integration
- **Vercel deployment ready**
- **High conversion layout** (CTA buttons, call now, trust badges)

---

## 🛠️ Tech Stack

- **Next.js 14+**
- **React**
- **TailwindCSS**
- **Framer Motion**
- **TypeScript**
- **Vercel**
- **Google Tag Manager / Analytics**

---

## 📁 Project Structure

app/
├─ ilce/
│ ├─ [slug]/
│ │ ├─ page.tsx
│ │ ├─ IlceContent.tsx
├─ _components/
│ ├─ PageShell.tsx
│ ├─ IpGuard.tsx
├─ layout.tsx
├─ sitemap.ts
├─ robots.ts
  public/
├─ oto-kurtarma.png

---

## 🌍 SEO Highlights

This project was built with real-world SEO requirements:

### ✔ Local SEO  
Dynamic pages for each district of Istanbul.

### ✔ Structured Data  
- LocalBusiness schema  
- FAQ schema  
- Service schema  

### ✔ High Google visibility  
- Fast load times  
- Clean routing  
- Optimized meta hierarchy  

### ✔ Conversion-optimized layout  
- Sticky phone CTA  
- Trust badges  
- Clear service explanation  
- Google Maps integration  

---

## 📦 Installation & Setup

```sh
git clone https://github.com/codesoguzhan/avrupa-yakasi-cekici
cd avrupa-yakasi-cekici
npm install
npm run dev

Project will run on:
http://localhost:3000

🚀 Deployment

This project is fully optimized for Vercel.

To deploy:
vercel --prod

🧩 Environment Variables

Not required for basic usage.
Google Analytics / Tag Manager IDs can be added inside layout.tsx.

🧑‍💻 Author

Oğuzhan Özçelik
Frontend Developer (React & Next.js)
📍 Istanbul, Turkey
💼 Open to European relocation
📧 oguzzozclkk@gmail.com

⭐ Additional Notes

This project was built as a real customer-facing website, focusing on:

Speed

SEO

UX

Lead generation

It serves as a strong portfolio piece demonstrating real-world capabilities in React, Next.js, web performance, and business-ready development.
---



