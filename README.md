# eye-care-optical- 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#102b46">
  <title>Eye Care Optical | Clear Vision. Better Life.</title>
  <style>
    :root{
      --navy:#102b46;--blue:#1d5279;--teal:#149481;--mint:#e7f5f2;
      --ink:#172536;--muted:#5e6f82;--line:#e1e9f0;--paper:#f6f9fc;
      --gold:#d5a654;--white:#fff;--shadow:0 18px 46px #122d4614;
      --cardShadow:0 10px 28px #122d460a
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{margin:0;background:var(--paper);color:var(--ink);font:15px/1.6 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}
    button,input,textarea,select{font:inherit}
    button,a{cursor:pointer}
    a{color:inherit;text-decoration:none}
    .wrap{width:min(1160px,calc(100% - 36px));margin:auto}

    /* Top bar & Nav */
    .top{background:var(--navy);color:#e4eff8;font-size:12px;padding:9px 0}
    .top .wrap{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
    .top a:hover{text-decoration:underline}
    .nav{position:sticky;top:0;z-index:20;background:#fffffff2;backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
    .navin{height:76px;display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px;font-weight:850;color:var(--navy);letter-spacing:-.4px;min-width:0}
    .brandTitle{display:block;font-size:15px;line-height:1.2;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:300px}
    .brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:1.2px;text-transform:uppercase;font-weight:750;margin-top:2px}
    .logo{width:42px;height:42px;flex-shrink:0;border-radius:13px;background:linear-gradient(145deg,#dff2ef,#fff);display:grid;place-items:center;color:var(--teal);border:1px solid #cfe6e1}
    .links{display:flex;align-items:center;gap:24px;color:#4a5c70;font-size:13px;font-weight:750}
    .links a:hover{color:var(--navy)}
    .navActions{display:flex;align-items:center;gap:10px}
    .menuBtn{display:none;background:#f0f5f8;border:1px solid var(--line);border-radius:10px;width:40px;height:40px;place-items:center;color:var(--navy);font-size:18px}
    .mobileNav{display:none;background:#fff;border-bottom:1px solid var(--line);padding:12px 0}
    .mobileNav.open{display:block}
    .mobileNav a{display:block;padding:10px 0;font-weight:750;color:var(--navy);border-bottom:1px solid #f0f4f8}
    .mobileNav a:last-child{border-bottom:0}

    /* Buttons */
    .btn{border:0;border-radius:999px;padding:12px 20px;font-weight:800;font-size:14px;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:.2s ease}
    .btn:hover{transform:translateY(-1px)}
    .primary{background:var(--navy);color:#fff}
    .primary:hover{background:#163859}
    .wa{background:#18b066;color:#fff}
    .wa:hover{background:#149958}
    .outline{border:1px solid #cbd7e2;background:#fff;color:var(--navy)}
    .outline:hover{border-color:var(--navy)}
    .small{padding:9px 15px;font-size:12px}

    /* Hero */
    .hero{padding:58px 0 48px;background:radial-gradient(circle at 82% 20%,#d8efea 0,transparent 34%),linear-gradient(135deg,#f8fbfc,#ecf3f7)}
    .heroGrid{display:grid;grid-template-columns:1.12fr .88fr;gap:42px;align-items:center}
    .eyebrow{color:var(--teal);font-size:11px;font-weight:900;letter-spacing:2px;text-transform:uppercase}
    .hero h1{font-size:clamp(40px,5.8vw,64px);line-height:1.03;letter-spacing:-2.4px;color:var(--navy);margin:14px 0}
    .hero p{max-width:560px;color:#57697d;font-size:16.5px;margin:0}
    .heroActions{display:flex;gap:12px;flex-wrap:wrap;margin-top:26px}
    .heroArt{min-height:340px;border-radius:30px;background:linear-gradient(145deg,#113754,#18687d);position:relative;overflow:hidden;display:grid;place-items:center;box-shadow:var(--shadow);padding:28px}
    .heroArt:before,.heroArt:after{content:"";position:absolute;border:1px solid #ffffff29;border-radius:50%;width:340px;height:340px}
    .heroArt:after{width:230px;height:230px}
    .heroBadge{position:relative;z-index:1;text-align:center;color:#fff}
    .heroBadge svg{width:130px;height:70px;filter:drop-shadow(0 16px 18px #06182666)}
    .heroBadge strong{display:block;margin-top:16px;font-size:18px;letter-spacing:-.3px}
    .heroBadge span{display:block;font-size:12px;color:#cae7eb;margin-top:4px}
    .artTag{position:absolute;bottom:20px;left:22px;color:#e7f5f6;font-size:11px;letter-spacing:1.3px;text-transform:uppercase;font-weight:800;opacity:.9}
    .trust{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:34px}
    .trust div{border-left:2.5px solid var(--gold);padding-left:12px}
    .trust b{display:block;color:var(--navy);font-size:16px}
    .trust span{color:var(--muted);font-size:12px}

    /* Sections & Products */
    .section{padding:64px 0}
    .sectionHead{display:flex;justify-content:space-between;align-items:flex-end;gap:20px;margin-bottom:24px}
    .section h2{font-size:clamp(27px,3.8vw,38px);line-height:1.12;letter-spacing:-1.2px;color:var(--navy);margin:6px 0}
    .sub{color:var(--muted);max-width:600px;margin:0}
    .filters{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0 24px}
    .filter{border:1px solid var(--line);background:#fff;border-radius:999px;padding:8px 15px;color:#546578;font-weight:750;font-size:12.5px;transition:.15s}
    .filter:hover{border-color:#b9c8d6}
    .filter.on{background:var(--navy);color:#fff;border-color:var(--navy)}
    .products{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .product{background:#fff;border:1px solid var(--line);border-radius:22px;overflow:hidden;box-shadow:var(--cardShadow);display:flex;flex-direction:column;transition:.2s ease}
    .product:hover{transform:translateY(-3px);box-shadow:0 16px 36px #122d4612}
    .productTop{height:142px;background:linear-gradient(145deg,#e4f1f2,#f4f8fa);display:grid;place-items:center;color:var(--blue);position:relative}
    .productTop .catPill{position:absolute;top:14px;left:14px;background:#fff;padding:5px 10px;border-radius:30px;font-size:10.5px;font-weight:850;color:var(--teal);border:1px solid #d7eae6}
    .productTop svg{width:58px;height:58px}
    .productBody{padding:20px;display:flex;flex-direction:column;flex:1}
    .product h3{margin:0;color:var(--navy);font-size:18px;line-height:1.3}
    .priceRow{display:flex;align-items:baseline;gap:8px;flex-wrap:wrap;margin-top:10px}
    .price{font-size:21px;font-weight:900;color:var(--blue)}
    .mrp{font-size:12.5px;color:#8a97a5;text-decoration:line-through}
    .desc{font-size:13.5px;color:var(--muted);margin:10px 0}
    .features{padding:0;margin:4px 0 18px;list-style:none;color:#415264;font-size:12.5px}
    .features li{margin:6px 0;display:flex;gap:7px;align-items:flex-start}
    .features li:before{content:"✓";color:var(--teal);font-weight:900}
    .product .btn{width:100%;margin-top:auto}

    /* About, Services, Steps, Contact */
    .aboutGrid{display:grid;grid-template-columns:.82fr 1.18fr;gap:32px;align-items:center}
    .ownerVisual{min-height:270px;border-radius:26px;background:linear-gradient(145deg,#e4f2ef,#d6e6ee);display:grid;place-items:center;color:var(--navy);padding:24px;text-align:center}
    .ownerVisual svg{width:90px;height:90px;color:var(--blue)}
    .ownerVisual span{display:block;margin-top:12px;font-size:12px;font-weight:800;letter-spacing:1px;text-transform:uppercase;color:var(--teal)}
    .panel{background:#fff;border:1px solid var(--line);border-radius:24px;padding:28px;box-shadow:var(--shadow)}
    .services{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:22px}
    .service{padding:22px;border:1px solid var(--line);border-radius:18px;background:#fff}
    .service .ico{width:44px;height:44px;border-radius:12px;background:var(--mint);color:var(--teal);display:grid;place-items:center;font-size:20px;font-weight:800}
    .service h3{margin:14px 0 6px;color:var(--navy);font-size:17px}
    .service p{font-size:13.5px;color:var(--muted);margin:0}
    .steps{background:var(--navy);color:#fff;border-radius:26px;padding:34px}
    .steps h2{color:#fff}
    .stepGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:22px}
    .stepGrid b{font-size:28px;color:#9edbd3}
    .stepGrid h3{font-size:16px;margin:6px 0}
    .stepGrid p{font-size:13px;color:#c7d6e2;margin:0}
    .contactGrid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-top:20px}
    .contactCard{background:#fff;border:1px solid var(--line);border-radius:22px;padding:26px}
    .contactCard h3{margin-top:0;color:var(--navy)}
    .contactCard p{color:var(--muted);font-size:13.5px}
    .footer{background:#0d2439;color:#dbe7ef;padding:34px 0;margin-top:26px}
    .footer .wrap{display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}
    .muted{color:var(--muted)}
    .floatWa{position:fixed;right:20px;bottom:20px;z-index:15;border-radius:50px;box-shadow:0 10px 28px #063b254d}

    /* Owner workspace */
    .ownerShell{min-height:100vh;background:#f3f6f9}
    .ownerBar{background:var(--navy);color:#fff;padding:16px 0}
    .ownerBar .wrap{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
    .ownerLayout{display:grid;grid-template-columns:230px 1fr;gap:22px;padding:26px 0}
    .side{background:#fff;border:1px solid var(--line);border-radius:18px;padding:14px;height:max-content;position:sticky;top:24px}
    .side button{width:100%;text-align:left;padding:11px 12px;border:0;background:transparent;border-radius:10px;color:#526477;font-weight:750;margin-bottom:2px}
    .side button:hover{background:#f4f8fa}
    .side button.on{background:#e8f3f5;color:var(--navy)}
    .dash{min-width:0}
    .dashHead{display:flex;justify-content:space-between;align-items:center;gap:15px;margin-bottom:18px;flex-wrap:wrap}
    .dashHead h1{margin:4px 0;color:var(--navy);font-size:28px}
    .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:18px}
    .stat{background:#fff;border:1px solid var(--line);border-radius:16px;padding:16px}
    .stat b{font-size:24px;color:var(--navy);display:block}
    .stat span{font-size:12px;color:var(--muted)}
    .tableWrap{overflow:auto;background:#fff;border:1px solid var(--line);border-radius:16px}
    .table{width:100%;border-collapse:collapse;min-width:580px}
    .table th,.table td{text-align:left;padding:13px 15px;border-bottom:1px solid var(--line);font-size:13px}
    .table th{color:#6d7c8f;background:#f9fbfc;font-size:11px;letter-spacing:.5px}
    .table td b{color:var(--navy)}
    .actions{display:flex;gap:7px}
    .editBtn{background:#edf3f7;border:0;border-radius:8px;padding:7px 10px;color:var(--navy);font-weight:800;font-size:11.5px}
    .danger{color:#b42318;background:#fff0ee}
    .formGrid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
    .field{display:flex;flex-direction:column;gap:6px}
    .field.full{grid-column:1/-1}
    .field label{font-size:11.5px;font-weight:850;color:#516276}
    .field input,.field textarea,.field select{width:100%;border:1px solid #d5dfe8;border-radius:10px;padding:11px;background:#fff;color:var(--ink);outline:none}
    .field input:focus,.field textarea:focus,.field select:focus{border-color:var(--teal);box-shadow:0 0 0 3px #14948118}
    .field textarea{min-height:85px;resize:vertical}
    .notice{padding:12px 15px;border-radius:12px;background:#fff7e8;color:#7a5417;font-size:12.5px;margin-bottom:16px;border:1px solid #f4e2bc}
    .login{max-width:420px;margin:64px auto;padding:30px}
    .login h1{color:var(--navy);margin:6px 0 8px}
    .pill{font-size:11px;padding:4px 9px;border-radius:20px;background:#e8f5ef;color:#16764d;font-weight:800}
    .toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%);background:#102b46;color:#fff;padding:11px 18px;border-radius:30px;z-index:40;box-shadow:var(--shadow);font-size:13px}

    @media(max-width:850px){
      .heroGrid,.aboutGrid,.contactGrid{grid-template-columns:1fr}
      .heroArt{min-height:240px}
      .products,.services{grid-template-columns:repeat(2,1fr)}
      .links{display:none}
      .menuBtn{display:grid}
      .ownerLayout{grid-template-columns:1fr}
      .side{position:static;display:flex;overflow:auto;gap:6px}
      .side button{white-space:nowrap;width:auto;margin-bottom:0}
      .stepGrid{grid-template-columns:1fr}
    }
    @media(max-width:560px){
      .wrap{width:min(100% - 24px,1160px)}
      .navin{height:66px}
      .brandTitle{max-width:170px;font-size:14px}
      .hero{padding:36px 0 28px}
      .hero h1{letter-spacing:-1.8px}
      .heroArt{min-height:210px}
      .trust{gap:10px}
      .trust b{font-size:14px}
      .trust span{font-size:11px}
      .section{padding:46px 0}
      .sectionHead{display:block}
      .sectionHead .btn{margin-top:12px}
      .products{grid-template-columns:1fr}
      .services{grid-template-columns:1fr}
      .panel,.steps,.contactCard{padding:20px}
      .formGrid{grid-template-columns:1fr}
      .field.full{grid-column:auto}
      .stats{grid-template-columns:1fr 1fr}
      .floatWa{right:12px;bottom:12px;padding:11px 16px;font-size:13px}
      .footer .wrap{display:block}
      .footer .wrap>div+div{margin-top:8px}
    }
  </style>
</head>
<body>
<div id="app"></div>

<script>
// === EDIT YOUR STORE CATALOGUE & DETAILS HERE BEFORE PUSHING TO GITHUB ===
const DEFAULT_PRODUCTS = [
  {
    id: "p1",
    name: "Progressive Lens – Premium",
    price: "₹2,499",
    mrp: "MRP ₹4,999",
    category: "Lenses",
    description: "Seamless distance, intermediate, and reading vision in a single pair—no visible bifocal line.",
    features: ["Smooth multi-distance focus", "Lightweight everyday comfort"],
    active: true
  },
  {
    id: "p2",
    name: "Progressive + Blue-Cut",
    price: "₹3,499",
    mrp: "",
    category: "Lenses",
    description: "All-day progressive clarity paired with blue-light filtering for heavy mobile and laptop users.",
    features: ["Blue-light screen protection", "Ideal for office & reading"],
    active: true
  },
  {
    id: "p3",
    name: "Crizal Coated Lenses",
    price: "Price on WhatsApp",
    mrp: "",
    category: "Lenses",
    description: "Original coated lenses engineered for sharper night driving, reduced glare, and scratch resistance.",
    features: ["Anti-reflective coating", "Smudge & scratch resistant"],
    active: true
  },
  {
    id: "p4",
    name: "Everyday & Designer Frames",
    price: "Starting ₹999",
    mrp: "",
    category: "Frames",
    description: "Over 200 modern frames in metal, acetate, and rimless designs tailored to your face shape.",
    features: ["200+ curated styles", "Lightweight & durable fit"],
    active: true
  },
  {
    id: "p5",
    name: "Polarized Sunglasses",
    price: "₹1,299",
    mrp: "",
    category: "Sunglasses",
    description: "Glare-cutting sunglasses built for harsh sunlight, travel, and daytime driving.",
    features: ["100% UV400 protection", "Polarized glare reduction"],
    active: true
  },
  {
    id: "p6",
    name: "Contact Lens Clinic",
    price: "Price on WhatsApp",
    mrp: "",
    category: "Contact lenses",
    description: "One-on-one fitting and prescription guidance for daily, monthly, and toric contact lenses.",
    features: ["Optometrist consultation", "Custom fitting support"],
    active: true
  }
];

const DEFAULT_SETTINGS = {
  shop: "Eye Care Optical and Contact Lens Clinic",
  tagline: "Clear Vision. Better Life.",
  owner: "Arshad Yusuf",
  qualification: "Qualified Optometrist (AMU)",
  phone: "919634899287",
  alternate: "919634899997",
  email: "arshuyusuf@gmail.com",
  instagram: "@eyecareoptical2023",
  location: "Message us on WhatsApp for exact store location and daily timings.",
  intro: "Every lens and frame recommendation is guided by your prescription, work routine, and everyday visual comfort.",
  returnPolicy: "No return or exchange after order confirmation, as prescription lenses are custom-made for your power and cannot be resold. Please confirm your power, lens type, and frame before ordering. For any manufacturing defect, message us on WhatsApp within 7 days with clear photos.",
  pin: "2468"
};
// =========================================================================

const read = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d; } catch { return d; } };
let products = read("eco_products", DEFAULT_PRODUCTS);
let settings = { ...DEFAULT_SETTINGS, ...read("eco_settings", {}) };
let category = "All";
let ownerTab = "products";
let editingId = null;
let isAuthed = false;

const $ = s => document.querySelector(s);
const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

function cleanDigits(num){ return String(num || "").replace(/\D/g, ""); }
function formatPhone(raw){
  const d = cleanDigits(raw);
  if(d.length === 12 && d.startsWith("91")) return `+91 ${d.slice(2,7)} ${d.slice(7)}`;
  if(d.length === 10) return `+91 ${d.slice(0,5)} ${d.slice(5)}`;
  return d ? `+${d}` : "";
}
function wa(msg){
  const d = cleanDigits(settings.phone);
  const num = d.length === 10 ? "91" + d : d;
  return `https://wa.me/${num}?text=${encodeURIComponent(msg)}`;
}
function save(){
  localStorage.setItem("eco_products", JSON.stringify(products));
  localStorage.setItem("eco_settings", JSON.stringify(settings));
}
function toast(t){
  const n = document.createElement("div");
  n.className = "toast";
  n.textContent = t;
  document.body.append(n);
  setTimeout(() => n.remove(), 2400);
}

const ICONS = {
  wa: `<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12.04 2a9.9 9.9 0 0 0-8.44 15.1L2 22l5.05-1.56A9.92 9.92 0 1 0 12.04 2Zm5.77 14.07c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.14.11-1.84-.12-.43-.14-.98-.32-1.69-.63-2.97-1.28-4.91-4.27-5.06-4.47-.15-.2-1.21-1.61-1.21-3.07 0-1.46.77-2.18 1.04-2.48.27-.3.6-.37.8-.37h.58c.19 0 .44-.07.69.52.25.6.86 2.08.93 2.23.08.15.13.33.03.53-.1.2-.15.33-.3.5-.15.18-.32.4-.45.53-.15.15-.3.31-.13.61.18.3.78 1.29 1.68 2.09 1.16 1.03 2.13 1.35 2.43 1.5.3.15.48.13.66-.08.18-.2.76-.88.96-1.18.2-.3.4-.25.67-.15.27.1 1.74.82 2.04.97.3.15.5.22.58.35.07.12.07.72-.17 1.4Z"/></svg>`,
  glasses: `<svg viewBox="0 0 64 36" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="16" cy="19" r="11"/><circle cx="48" cy="19" r="11"/><path d="M27 18c2-2.5 8-2.5 10 0M5 17l-2-4M59 17l2-4"/></svg>`,
  sun: `<svg viewBox="0 0 64 36" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="4" y="9" width="22" height="16" rx="7" fill="currentColor" fill-opacity=".16"/><rect x="38" y="9" width="22" height="16" rx="7" fill="currentColor" fill-opacity=".16"/><path d="M26 16c2-2 10-2 12 0M4 15H1M60 15h3"/></svg>`,
  eye: `<svg viewBox="0 0 48 48" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 24s7.5-12 20-12 20 12 20 12-7.5 12-20 12S4 24 4 24Z"/><circle cx="24" cy="24" r="6"/><circle cx="24" cy="24" r="2" fill="currentColor"/></svg>`
};

function goOwner(){
  history.pushState({owner:true}, "", "#owner");
  if(isAuthed) renderOwner();
  else showLogin();
}
function goShop(){
  history.pushState({owner:false}, "", "#home");
  renderShop();
}
function signOut(){
  isAuthed = false;
  toast("Signed out");
  goShop();
}
function selectCategory(c){
  category = c;
  renderShop();
}
function toggleMobileMenu(){
  const m = $("#mobileNav");
  if(m) m.classList.toggle("open");
}

function catIcon(cat){
  if(cat === "Sunglasses") return ICONS.sun;
  if(cat === "Contact lenses") return ICONS.eye;
  return ICONS.glasses;
}

function productCard(p){
  const msg = `Hell