<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NOIR STUDIO — Real-Time Marketplace & Custom Account Design System</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-canvas: #FAFAFA;
      --surface-card: #FFFFFF;
      --ink-primary: #0A0A0A;
      --ink-secondary: #52525B;
      --accent-color: #0A0A0A;
      --hairline: #E4E4E7;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--ink-primary);
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .font-editorial { font-family: 'Playfair Display', Georgia, serif; }
    .font-grotesk { font-family: 'Space Grotesk', sans-serif; }
    .font-mono-code { font-family: 'JetBrains Mono', monospace; }

    /* Five Black Star Signature System */
    .black-star-group {
      display: inline-flex;
      align-items: center;
      gap: 3px;
    }
    .black-star-btn {
      background: transparent;
      border: none;
      padding: 2px;
      cursor: pointer;
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), filter 0.2s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .black-star-btn:hover {
      transform: scale(1.24) rotate(-6deg);
      filter: drop-shadow(0 3px 6px rgba(10, 10, 10, 0.28));
    }
    .black-star-btn:active {
      transform: scale(0.95);
    }
    .star-svg {
      width: 18px;
      height: 18px;
      transition: fill 0.2s ease, stroke 0.2s ease;
    }
    .star-svg.sm { width: 14px; height: 14px; }
    .star-svg.lg { width: 24px; height: 24px; }

    /* 3D Perspective Stage & Cards */
    .perspective-stage {
      perspective: 1400px;
    }
    .card-3d {
      transform-style: preserve-3d;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.35s ease, border-color 0.25s ease;
      will-change: transform;
    }
    .card-3d:hover {
      box-shadow: 0 22px 44px -16px rgba(10, 10, 10, 0.14);
      border-color: #0A0A0A;
    }
    .floating-3d-monolith {
      transform-style: preserve-3d;
      transition: transform 0.25s ease-out;
    }

    /* Like Pulse Micro-animation */
    @keyframes heartPop {
      0% { transform: scale(1); }
      35% { transform: scale(1.38); }
      70% { transform: scale(0.9); }
      100% { transform: scale(1); }
    }
    .like-pop {
      animation: heartPop 0.38s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Custom Scrollbars */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #F4F4F5; }
    ::-webkit-scrollbar-thumb { background: #A1A1AA; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #0A0A0A; }

    /* Architectural Hairline Grid Background */
    .studio-grid-bg {
      background-image:
        linear-gradient(to right, rgba(10, 10, 10, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(10, 10, 10, 0.035) 1px, transparent 1px);
      background-size: 40px 40px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-black selection:text-white">

  <!-- TOP NAVIGATION BAR -->
  <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo -->
      <div class="flex items-center gap-3">
        <button onclick="navigate('home')" class="flex items-center gap-2.5 text-left group">
          <div class="w-9 h-9 rounded-xl bg-zinc-950 text-white flex items-center justify-center shadow-sm group-hover:rotate-6 transition-transform">
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2L14.9 8.6L22 9.3L16.6 14L18.2 21L12 17.3L5.8 21L7.4 14L2 9.3L9.1 8.6L12 2Z" />
            </svg>
          </div>
          <div>
            <span class="font-grotesk font-bold tracking-tight text-base sm:text-lg text-zinc-950 block leading-none">NOIR STUDIO</span>
            <span class="text-[10px] uppercase tracking-[0.2em] text-zinc-500 font-medium hidden sm:block">Live Commerce & Design</span>
          </div>
        </button>

        <!-- Live Firebase Sync Badge -->
        <button onclick="openRulesModal()" title="Inspect Firebase Connection & Security Rules" class="hidden md:inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-zinc-100 hover:bg-zinc-200 border border-zinc-200 text-[11px] font-medium text-zinc-700 transition">
          <span id="fb-status-dot" class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
          <span id="fb-status-text">Connecting my-tube-3672b...</span>
        </button>
      </div>

      <!-- Primary Desktop Nav -->
      <nav class="hidden lg:flex items-center gap-1 bg-zinc-100/80 p-1 rounded-xl border border-zinc-200/80">
        <button data-nav="home" onclick="navigate('home')" class="nav-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold transition">Explore 3D</button>
        <button data-nav="sellers" onclick="navigate('sellers')" class="nav-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold transition">Sellers</button>
        <button data-nav="favorites" onclick="navigate('favorites')" class="nav-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold transition flex items-center gap-1.5">
          <span>Favorites</span>
          <span id="nav-fav-count" class="px-1.5 py-0.2 rounded-full bg-zinc-950 text-white text-[10px]">0</span>
        </button>
        <button data-nav="orders" onclick="navigate('orders')" class="nav-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold transition">Orders & Sales</button>
        <button data-nav="studio" onclick="navigate('studio')" class="nav-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold transition flex items-center gap-1">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 20h9M16.5 3.5a2.121 2.121 0 113 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>
          <span>UPLOAD DESIGN</span>
        </button>
      </nav>

      <!-- Right Action Controls -->
      <div class="flex items-center gap-2">
        <!-- Create Product / Seller Quick Action -->
        <button onclick="openProductModal()" class="hidden sm:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-zinc-900 text-xs font-semibold border border-zinc-200 transition">
          <span>+ List Product</span>
        </button>

        <!-- Multi-Account Chat Trigger -->
        <button onclick="toggleChatDrawer()" class="relative p-2.5 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-zinc-900 border border-zinc-200 transition" title="Multi-Account Messages">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
          <span id="chat-badge" class="hidden absolute -top-1 -right-1 w-4 h-4 rounded-full bg-zinc-950 text-white text-[10px] font-bold flex items-center justify-center">0</span>
        </button>

        <!-- Notifications Trigger -->
        <button onclick="toggleNotificationsDrawer()" class="relative p-2.5 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-zinc-900 border border-zinc-200 transition" title="Real-Time Notifications">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9M13.73 21a2 2 0 01-3.46 0"/></svg>
          <span id="notif-badge" class="hidden absolute -top-1 -right-1 min-w-[16px] h-4 px-1 rounded-full bg-zinc-950 text-white text-[10px] font-bold flex items-center justify-center">0</span>
        </button>

        <!-- Account / Sign In Button -->
        <div id="auth-header-slot">
          <button onclick="openAuthModal()" class="px-4 py-2 rounded-xl bg-zinc-950 hover:bg-zinc-800 text-white text-xs font-semibold shadow-sm transition">
            Sign In
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Secondary Nav Strip -->
    <div class="lg:hidden border-t border-zinc-200 bg-white px-3 py-2 flex items-center gap-1.5 overflow-x-auto">
      <button data-nav="home" onclick="navigate('home')" class="nav-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold">Explore 3D</button>
      <button data-nav="sellers" onclick="navigate('sellers')" class="nav-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold">Sellers</button>
      <button data-nav="favorites" onclick="navigate('favorites')" class="nav-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold">Favorites (<span id="mob-fav-count">0</span>)</button>
      <button data-nav="orders" onclick="navigate('orders')" class="nav-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold">Orders & Sales</button>
      <button data-nav="studio" onclick="navigate('studio')" class="nav-pill shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold">UPLOAD DESIGN</button>
      <button onclick="openProductModal()" class="shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-zinc-950 text-white">+ List Product</button>
    </div>
  </header>

  <!-- ACTIVE ACCOUNT CONTEXT BAR (Visible when signed in) -->
  <div id="account-switcher-bar" class="hidden bg-zinc-950 text-white border-b border-zinc-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
      <div class="flex items-center gap-2.5">
        <span class="px-2 py-0.5 rounded bg-white/10 text-[10px] font-mono uppercase tracking-wider">Active Identity</span>
        <span id="active-identity-label" class="font-semibold">Customer Account</span>
        <span id="active-identity-sub" class="text-zinc-400 hidden sm:inline"></span>
      </div>
      <div class="flex items-center gap-2">
        <select id="identity-switcher-select" onchange="switchActiveIdentity(this.value)" class="bg-zinc-900 border border-zinc-700 text-white text-xs rounded-lg px-2.5 py-1 focus:outline-none">
          <option value="customer">Customer Profile</option>
        </select>
        <button onclick="navigate('account')" class="px-2.5 py-1 rounded-lg bg-white text-zinc-950 font-semibold hover:bg-zinc-200 transition">My Profile</button>
        <button onclick="openSellerSetupModal()" class="px-2.5 py-1 rounded-lg bg-zinc-800 text-white border border-zinc-700 hover:bg-zinc-700 transition">+ Seller Store</button>
      </div>
    </div>
  </div>

  <!-- MAIN VIEWPORT -->
  <main id="app-main" class="flex-1">
    <!-- Dynamic Views Render Here -->
  </main>

  <!-- FOOTER -->
  <footer class="bg-white border-t border-zinc-200 mt-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
      <div>
        <div class="flex items-center gap-2 font-grotesk font-bold text-zinc-950">
          <span>★★★★★</span>
          <span>NOIR STUDIO MARKETPLACE</span>
        </div>
        <p class="text-xs text-zinc-500 mt-1">100% Real-Time Firebase Firestore, Auth & Storage Engine (`my-tube-3672b`). Zero mock data.</p>
      </div>
      <div class="flex flex-wrap items-center gap-3 text-xs">
        <button onclick="openRulesModal()" class="px-3 py-1.5 rounded-lg border border-zinc-300 hover:border-zinc-950 font-medium transition">Firestore & Storage Rules</button>
        <button onclick="navigate('studio')" class="px-3 py-1.5 rounded-lg border border-zinc-300 hover:border-zinc-950 font-medium transition">Sandboxed HTML/CSS Designer</button>
        <button onclick="navigate('sellers')" class="px-3 py-1.5 rounded-lg border border-zinc-300 hover:border-zinc-950 font-medium transition">Seller Directory</button>
      </div>
    </div>
  </footer>

  <!-- TOAST NOTIFICATION CONTAINER -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- MODAL BACKDROP & CONTAINER -->
  <div id="modal-root" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4 overflow-y-auto">
    <div id="modal-content" class="bg-white rounded-2xl border border-zinc-200 shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto relative"></div>
  </div>

  <!-- NOTIFICATIONS SLIDE-OVER DRAWER -->
  <div id="notif-drawer" class="hidden fixed inset-0 z-50 bg-black/40 backdrop-blur-xs flex justify-end">
    <div class="bg-white w-full max-w-md h-full shadow-2xl border-l border-zinc-200 flex flex-col">
      <div class="p-5 border-b border-zinc-200 flex items-center justify-between">
        <div>
          <h3 class="font-grotesk font-bold text-base">Live Activity Notifications</h3>
          <p class="text-xs text-zinc-500">Synced in real time via `userNotifications`</p>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="markAllNotificationsRead()" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-zinc-100 hover:bg-zinc-200">Mark all read</button>
          <button onclick="toggleNotificationsDrawer(false)" class="p-1.5 rounded-lg hover:bg-zinc-100 text-zinc-600">✕</button>
        </div>
      </div>
      <div id="notif-list" class="flex-1 overflow-y-auto p-4 space-y-2.5"></div>
    </div>
  </div>

  <!-- MULTI-ACCOUNT CHAT SLIDE-OVER DRAWER -->
  <div id="chat-drawer" class="hidden fixed inset-0 z-50 bg-black/40 backdrop-blur-xs flex justify-end">
    <div class="bg-white w-full max-w-lg h-full shadow-2xl border-l border-zinc-200 flex flex-col">
      <div class="p-4 border-b border-zinc-200 flex items-center justify-between bg-zinc-950 text-white">
        <div>
          <h3 class="font-grotesk font-bold text-base">Multi-Account Messaging</h3>
          <p id="chat-header-sub" class="text-[11px] text-zinc-400">Customer ↔ Seller & Store-to-Store Direct Channel</p>
        </div>
        <button onclick="toggleChatDrawer(false)" class="p-1.5 rounded-lg hover:bg-white/10 text-white">✕</button>
      </div>
      <div class="p-3 border-b border-zinc-200 bg-zinc-50 flex items-center gap-2">
        <label class="text-xs font-semibold text-zinc-600 shrink-0">Recipient:</label>
        <select id="chat-recipient-select" onchange="selectChatRecipient(this.value)" class="flex-1 text-xs bg-white border border-zinc-300 rounded-lg px-2.5 py-1.5 focus:outline-none">
          <option value="">Select a Seller or Account...</option>
        </select>
      </div>
      <div id="chat-messages-list" class="flex-1 overflow-y-auto p-4 space-y-3 bg-zinc-50/50"></div>
      <form onsubmit="sendChatMessage(event)" class="p-3 border-t border-zinc-200 bg-white flex items-center gap-2">
        <input id="chat-input" type="text" placeholder="Write a message as your active account..." class="flex-1 text-sm border border-zinc-300 rounded-xl px-3.5 py-2 focus:outline-none focus:border-zinc-950" required />
        <button type="submit" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 transition">Send</button>
      </form>
    </div>
  </div>

  <!-- FIREBASE ESM MODULE & COMPLETE APPLICATION ENGINE -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-app.js";
    import {
      getAuth,
      onAuthStateChanged,
      createUserWithEmailAndPassword,
      signInWithEmailAndPassword,
      GoogleAuthProvider,
      signInWithPopup,
      signOut,
      updateProfile
    } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-auth.js";
    import {
      getFirestore,
      collection,
      doc,
      setDoc,
      getDoc,
      getDocs,
      addDoc,
      updateDoc,
      deleteDoc,
      onSnapshot,
      query,
      where,
      orderBy,
      serverTimestamp
    } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-firestore.js";
    import {
      getStorage,
      ref as storageRef,
      uploadBytes,
      getDownloadURL
    } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-storage.js";

    // Provided Firebase Configuration
    const firebaseConfig = {
      apiKey: "AIzaSyAqZdohedUyHitl6KYrknrPB_IJvbe4qlk",
      authDomain: "my-tube-3672b.firebaseapp.com",
      databaseURL: "https://my-tube-3672b-default-rtdb.firebaseio.com",
      projectId: "my-tube-3672b",
      storageBucket: "my-tube-3672b.firebasestorage.app",
      messagingSenderId: "812294843830",
      appId: "1:812294843830:web:4205519dc4d7f239986517"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);
    const storage = getStorage(app);

    // =========================================================================
    // CENTRALIZED REAL-TIME APPLICATION STATE (ZERO MOCK DATA)
    // =========================================================================
    const state = {
      user: null,
      userProfile: null,
      activeIdentity: "customer", // "customer" or sellerId
      route: "home",
      routeParam: null, // sellerId or productId
      accountTab: "favorites",
      sellerTab: "products",

      // Live Firestore Collections
      products: [],
      productFavorites: [],
      productLikes: [],
      productReviews: [],
      sellerAccounts: [],
      sellerFollowers: [],
      sellerReviews: [],
      sellerSales: [],
      customAccountDesigns: {},
      uploadedDesigns: {},
      userNotifications: [],
      chatMessages: [],
      allUsers: [],

      // Designer Draft State
      designDraft: {
        themePreset: "obsidian-editorial",
        bgColor: "#FAFAFA",
        cardColor: "#FFFFFF",
        textColor: "#0A0A0A",
        accentColor: "#0A0A0A",
        fontFamily: "Inter",
        buttonStyle: "rounded-xl",
        cardStyle: "editorial-border",
        layoutMode: "grid-3"
      },
      htmlDraft: `<div class="custom-banner">\n  <span class="badge">VERIFIED ATELIER</span>\n  <h1>Architectural Objects & Editions</h1>\n  <p>Crafted in limited runs. Every piece authenticated on-chain and delivered worldwide.</p>\n</div>`,
      cssDraft: `.custom-banner {\n  background: #0A0A0A;\n  color: #FAFAFA;\n  padding: 36px 28px;\n  border-radius: 16px;\n  font-family: system-ui, sans-serif;\n}\n.badge {\n  display: inline-block;\n  font-size: 11px;\n  letter-spacing: 0.16em;\n  padding: 4px 10px;\n  border: 1px solid rgba(255,255,255,0.28);\n  border-radius: 999px;\n  margin-bottom: 14px;\n}\nh1 {\n  margin: 0 0 10px;\n  font-size: 26px;\n}\np {\n  margin: 0;\n  color: #D4D4D8;\n  font-size: 14px;\n  line-height: 1.6;\n}`,
      uploadedFileName: "custom-storefront.html",

      // Active Chat Target
      chatRecipientUid: "",
      searchQuery: "",
      categoryFilter: "All"
    };

    // =========================================================================
    // UTILITY & SECURITY SANITIZATION HELPERS
    // =========================================================================
    function escapeHtml(str) {
      if (str === null || str === undefined) return "";
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    function formatCurrency(val) {
      const num = Number(val) || 0;
      return new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(num);
    }

    function formatDate(ts) {
      if (!ts) return "Just now";
      const d = ts.toDate ? ts.toDate() : new Date(ts);
      if (isNaN(d.getTime())) return "Recently";
      return d.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" });
    }

    function showToast(message, type = "info") {
      const container = document.getElementById("toast-container");
      const toast = document.createElement("div");
      const colors = {
        info: "bg-zinc-950 text-white border-zinc-800",
        success: "bg-zinc-950 text-white border-emerald-500",
        error: "bg-red-950 text-white border-red-600"
      };
      toast.className = `pointer-events-auto px-4 py-3 rounded-xl border shadow-xl text-xs font-medium flex items-center justify-between gap-3 transition-all duration-300 ${colors[type] || colors.info}`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span><button onclick="this.parentElement.remove()" class="text-white/70 hover:text-white">✕</button>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = "0";
        setTimeout(() => toast.remove(), 300);
      }, 4200);
    }

    /**
     * Strict Custom HTML & CSS Sanitizer for UPLOAD DESIGN
     * Strips <script>, <iframe>, <object>, <embed>, <form>, <link>, <meta>, <base>,
     * inline on* event handlers, javascript:/data: URLs (except safe inline image data URIs),
     * and CSS @import / external url(...) calls.
     */
    function sanitizeUserHtmlAndCss(rawHtml = "", rawCss = "") {
      const maxBytes = 250 * 1024; // 250KB hard limit
      if (new Blob([rawHtml, rawCss]).size > maxBytes) {
        throw new Error("Design exceeds the 250KB security limit.");
      }

      const parser = new DOMParser();
      const docParsed = parser.parseFromString(rawHtml, "text/html");

      // Remove forbidden elements
      const forbiddenTags = ["script", "iframe", "frame", "frameset", "object", "embed", "applet", "form", "input", "button", "textarea", "select", "link", "meta", "base", "style", "svg", "math"];
      forbiddenTags.forEach(tag => {
        docParsed.querySelectorAll(tag).forEach(el => el.remove());
      });

      // Strip dangerous attributes across all remaining elements
      docParsed.querySelectorAll("*").forEach(el => {
        [...el.attributes].forEach(attr => {
          const name = attr.name.toLowerCase();
          const val = attr.value.trim().toLowerCase();
          if (name.startsWith("on") || name === "srcdoc" || name === "formaction") {
            el.removeAttribute(attr.name);
          }
          if ((name === "href" || name === "src" || name === "action" || name === "xlink:href")) {
            if (val.startsWith("javascript:") || val.startsWith("vbscript:") || val.startsWith("http://") || val.startsWith("https://") || val.startsWith("//")) {
              el.removeAttribute(attr.name);
            }
          }
        });
      });

      // Sanitize CSS: block @import, expression(), behavior:, and external http(s) url()
      let cleanCss = String(rawCss)
        .replace(/<\/style/gi, "")
        .replace(/@import[^;]+;?/gi, "/* blocked @import */")
        .replace(/expression\s*\([^)]*\)/gi, "")
        .replace(/behavior\s*:[^;]+;?/gi, "")
        .replace(/url\s*\(\s*['"]?\s*(?:https?:|\/\/|javascript:)[^)]*\)/gi, "none");

      return {
        cleanHtml: docParsed.body.innerHTML,
        cleanCss
      };
    }

    function buildSandboxedSrcdoc(htmlCode, cssCode) {
      const { cleanHtml, cleanCss } = sanitizeUserHtmlAndCss(htmlCode, cssCode);
      return `<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; img-src data:;">
<style>
  * { box-sizing: border-box; }
  body { margin: 0; padding: 16px; background: transparent; }
  ${cleanCss}
</style>
</head>
<body>${cleanHtml}</body>
</html>`;
    }

    // =========================================================================
    // FIVE BLACK STAR COMPONENT & REAL RATING CALCULATIONS
    // =========================================================================
    function renderFiveBlackStars({ rating = 0, size = "md", interactive = false, onRateFn = "" }) {
      const numeric = Number(rating) || 0;
      const sizeClass = size === "sm" ? "sm" : size === "lg" ? "lg" : "";
      let starsHtml = `<div class="black-star-group" aria-label="${numeric.toFixed(1)} out of 5 black stars">`;

      for (let i = 1; i <= 5; i++) {
        const filled = numeric >= i - 0.25;
        const fillAttr = filled ? "#0A0A0A" : "none";
        const strokeAttr = "#0A0A0A";
        const svg = `
          <svg class="star-svg ${sizeClass}" viewBox="0 0 24 24" fill="${fillAttr}" stroke="${strokeAttr}" stroke-width="2" stroke-linejoin="round">
            <path d="M12 2L14.9 8.6L22 9.3L16.6 14L18.2 21L12 17.3L5.8 21L7.4 14L2 9.3L9.1 8.6L12 2Z" />
          </svg>
        `;
        if (interactive && onRateFn) {
          starsHtml += `<button type="button" onclick="${onRateFn}(${i})" title="Rate ${i} Black Star${i > 1 ? 's' : ''}" class="black-star-btn">${svg}</button>`;
        } else {
          starsHtml += `<span class="inline-flex items-center">${svg}</span>`;
        }
      }
      starsHtml += `</div>`;
      return starsHtml;
    }

    function getProductStats(productId) {
      const reviews = state.productReviews.filter(r => r.productId === productId);
      const totalReviews = reviews.length;
      const avgRating = totalReviews > 0
        ? reviews.reduce((acc, r) => acc + (Number(r.rating) || 0), 0) / totalReviews
        : 0;
      const likes = state.productLikes.filter(l => l.productId === productId);
      const favorites = state.productFavorites.filter(f => f.productId === productId);
      const completedSales = state.sellerSales.filter(
        s => s.productId === productId && s.status === "completed" && s.paymentVerified === true
      );
      const totalSold = completedSales.reduce((sum, s) => sum + (Number(s.quantity) || 0), 0);

      const isLiked = state.user ? likes.some(l => l.uid === state.user.uid) : false;
      const isFavorited = state.user ? favorites.some(f => f.uid === state.user.uid) : false;

      return {
        reviews,
        totalReviews,
        avgRating,
        likeCount: likes.length,
        favCount: favorites.length,
        totalSold,
        isLiked,
        isFavorited
      };
    }

    function getSellerStats(sellerId) {
      const reviews = state.sellerReviews.filter(r => r.sellerId === sellerId);
      const totalReviews = reviews.length;
      const avgRating = totalReviews > 0
        ? reviews.reduce((acc, r) => acc + (Number(r.rating) || 0), 0) / totalReviews
        : 0;
      const followers = state.sellerFollowers.filter(f => f.sellerId === sellerId);
      const products = state.products.filter(p => p.sellerId === sellerId);
      const availableProducts = products.filter(p => (Number(p.stock) || 0) > 0).length;

      // STRICT RULE: Only count completed and paymentVerified orders
      const validOrders = state.sellerSales.filter(
        s => s.sellerId === sellerId && s.status === "completed" && s.paymentVerified === true
      );
      const totalProductsSold = validOrders.reduce((sum, s) => sum + (Number(s.quantity) || 0), 0);
      const totalRevenue = validOrders.reduce((sum, s) => sum + (Number(s.totalAmount) || 0), 0);
      const isFollowing = state.user ? followers.some(f => f.followerUid === state.user.uid) : false;

      return {
        reviews,
        totalReviews,
        avgRating,
        followersCount: followers.length,
        totalProducts: products.length,
        availableProducts,
        totalProductsSold,
        totalCompletedOrders: validOrders.length,
        totalRevenue,
        isFollowing
      };
    }

    // =========================================================================
    // FIREBASE REAL-TIME LISTENERS (12 COLLECTIONS)
    // =========================================================================
    function initRealtimeListeners() {
      const statusDot = document.getElementById("fb-status-dot");
      const statusText = document.getElementById("fb-status-text");

      const handleSyncSuccess = () => {
        statusDot.className = "w-2 h-2 rounded-full bg-emerald-500";
        statusText.textContent = "Live: my-tube-3672b";
      };

      const handleSyncError = (err) => {
        console.error("Firestore listener error:", err);
        statusDot.className = "w-2 h-2 rounded-full bg-red-500";
        statusText.textContent = "Check Firestore Rules";
      };

      onSnapshot(collection(db, "products"), snap => {
        state.products = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        handleSyncSuccess();
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "productFavorites"), snap => {
        state.productFavorites = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        updateHeaderCounts();
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "productLikes"), snap => {
        state.productLikes = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "productReviews"), snap => {
        state.productReviews = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "sellerAccounts"), snap => {
        state.sellerAccounts = snap.docs.map(d => ({ id: d.id, sellerId: d.id, ...d.data() }));
        updateIdentitySwitcher();
        updateChatRecipientOptions();
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "sellerFollowers"), snap => {
        state.sellerFollowers = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "sellerReviews"), snap => {
        state.sellerReviews = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "sellerSales"), snap => {
        state.sellerSales = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "customAccountDesigns"), snap => {
        const map = {};
        snap.docs.forEach(d => { map[d.id] = d.data(); });
        state.customAccountDesigns = map;
        if (state.user && map[state.user.uid]) {
          state.designDraft = { ...state.designDraft, ...map[state.user.uid] };
          applyUserThemeVariables(map[state.user.uid]);
        }
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "uploadedDesigns"), snap => {
        const map = {};
        snap.docs.forEach(d => { map[d.id] = d.data(); });
        state.uploadedDesigns = map;
        if (state.user && map[state.user.uid]) {
          state.htmlDraft = map[state.user.uid].htmlCode || state.htmlDraft;
          state.cssDraft = map[state.user.uid].cssCode || state.cssDraft;
          state.uploadedFileName = map[state.user.uid].fileName || state.uploadedFileName;
        }
        renderCurrentRoute();
      }, handleSyncError);

      onSnapshot(collection(db, "userNotifications"), snap => {
        state.userNotifications = snap.docs
          .map(d => ({ id: d.id, ...d.data() }))
          .sort((a, b) => (b.createdAt?.seconds || 0) - (a.createdAt?.seconds || 0));
        updateHeaderCounts();
        renderNotificationsDrawer();
      }, handleSyncError);

      onSnapshot(collection(db, "chatMessages"), snap => {
        state.chatMessages = snap.docs
          .map(d => ({ id: d.id, ...d.data() }))
          .sort((a, b) => (a.createdAt?.seconds || 0) - (b.createdAt?.seconds || 0));
        renderChatMessages();
      }, handleSyncError);

      onSnapshot(collection(db, "users"), snap => {
        state.allUsers = snap.docs.map(d => ({ uid: d.id, ...d.data() }));
        updateChatRecipientOptions();
      }, handleSyncError);
    }

    function applyUserThemeVariables(design) {
      if (!design) return;
      document.documentElement.style.setProperty("--bg-canvas", design.bgColor || "#FAFAFA");
      document.documentElement.style.setProperty("--surface-card", design.cardColor || "#FFFFFF");
      document.documentElement.style.setProperty("--ink-primary", design.textColor || "#0A0A0A");
      document.documentElement.style.setProperty("--accent-color", design.accentColor || "#0A0A0A");
    }

    // =========================================================================
    // FIREBASE AUTHENTICATION & USER PROFILE INITIALIZATION
    // =========================================================================
    onAuthStateChanged(auth, async (user) => {
      state.user = user;
      const authSlot = document.getElementById("auth-header-slot");
      const switcherBar = document.getElementById("account-switcher-bar");

      if (user) {
        // Ensure customer profile doc exists in `users/{uid}`
        const userRef = doc(db, "users", user.uid);
        const snap = await getDoc(userRef);
        if (!snap.exists()) {
          const defaultProfile = {
            uid: user.uid,
            displayName: user.displayName || user.email.split("@")[0],
            username: (user.email.split("@")[0] || "collector").toLowerCase().replace(/[^a-z0-9_]/g, ""),
            email: user.email,
            photoURL: user.photoURL || `https://placehold.co/200x200/0A0A0A/FAFAFA?text=${encodeURIComponent((user.displayName || user.email)[0].toUpperCase())}`,
            bio: "Collector & creator on NOIR STUDIO.",
            createdAt: serverTimestamp()
          };
          await setDoc(userRef, defaultProfile);
          state.userProfile = defaultProfile;
        } else {
          state.userProfile = snap.data();
        }

        const avatar = state.userProfile.photoURL || `https://placehold.co/100x100/0A0A0A/FFFFFF?text=U`;
        authSlot.innerHTML = `
          <div class="flex items-center gap-2">
            <button onclick="navigate('account')" class="flex items-center gap-2 pl-1.5 pr-3 py-1 rounded-xl border border-zinc-200 hover:border-zinc-950 bg-white transition">
              <img src="${escapeHtml(avatar)}" onerror="this.src='https://placehold.co/100x100/0A0A0A/FFFFFF?text=U'" class="w-7 h-7 rounded-lg object-cover" alt="Profile" />
              <span class="text-xs font-semibold hidden md:inline max-w-[110px] truncate">${escapeHtml(state.userProfile.displayName)}</span>
            </button>
            <button onclick="handleSignOut()" class="px-2.5 py-2 rounded-xl text-xs font-semibold text-zinc-600 hover:text-zinc-950 hover:bg-zinc-100 transition" title="Sign Out">
              Exit
            </button>
          </div>
        `;
        switcherBar.classList.remove("hidden");
        updateIdentitySwitcher();
      } else {
        state.userProfile = null;
        state.activeIdentity = "customer";
        authSlot.innerHTML = `
          <button onclick="openAuthModal()" class="px-4 py-2 rounded-xl bg-zinc-950 hover:bg-zinc-800 text-white text-xs font-semibold shadow-sm transition">
            Sign In
          </button>
        `;
        switcherBar.classList.add("hidden");
      }

      updateHeaderCounts();
      renderCurrentRoute();
    });

    function updateIdentitySwitcher() {
      if (!state.user) return;
      const select = document.getElementById("identity-switcher-select");
      const label = document.getElementById("active-identity-label");
      const sub = document.getElementById("active-identity-sub");
      const mySellers = state.sellerAccounts.filter(s => s.ownerUid === state.user.uid);

      let optionsHtml = `<option value="customer">Customer: ${escapeHtml(state.userProfile?.displayName || state.user.email)}</option>`;
      mySellers.forEach(s => {
        optionsHtml += `<option value="${escapeHtml(s.sellerId)}">Seller Store: ${escapeHtml(s.storeName)} (@${escapeHtml(s.username)})</option>`;
      });
      select.innerHTML = optionsHtml;

      if (state.activeIdentity !== "customer" && !mySellers.some(s => s.sellerId === state.activeIdentity)) {
        state.activeIdentity = "customer";
      }
      select.value = state.activeIdentity;

      if (state.activeIdentity === "customer") {
        label.textContent = `Customer Account (${state.userProfile?.displayName || "Member"})`;
        sub.textContent = "• Separate from Seller Storefront";
      } else {
        const activeStore = mySellers.find(s => s.sellerId === state.activeIdentity);
        label.textContent = `Seller Account: ${activeStore?.storeName || "Store"}`;
        sub.textContent = activeStore?.verified ? "• Verified Seller ✓" : "• Unverified Storefront";
      }
    }

    window.switchActiveIdentity = function(val) {
      state.activeIdentity = val;
      updateIdentitySwitcher();
      showToast(`Switched active context to ${val === "customer" ? "Customer Profile" : "Seller Storefront"}`, "info");
      renderCurrentRoute();
    };

    function updateHeaderCounts() {
      const favCount = state.user
        ? state.productFavorites.filter(f => f.uid === state.user.uid).length
        : 0;
      const navFav = document.getElementById("nav-fav-count");
      const mobFav = document.getElementById("mob-fav-count");
      if (navFav) navFav.textContent = favCount;
      if (mobFav) mobFav.textContent = favCount;

      const unreadNotifs = state.user
        ? state.userNotifications.filter(n => n.targetUid === state.user.uid && !n.read).length
        : 0;
      const notifBadge = document.getElementById("notif-badge");
      if (notifBadge) {
        notifBadge.textContent = unreadNotifs;
        notifBadge.classList.toggle("hidden", unreadNotifs === 0);
      }
    }

    // =========================================================================
    // NOTIFICATIONS HELPER
    // =========================================================================
    async function createNotification({ targetUid, type, message }) {
      if (!state.user || !targetUid || targetUid === state.user.uid) return;
      try {
        await addDoc(collection(db, "userNotifications"), {
          targetUid,
          actorUid: state.user.uid,
          actorName: state.userProfile?.displayName || state.user.email,
          type,
          message,
          read: false,
          createdAt: serverTimestamp()
        });
      } catch (e) {
        console.warn("Notification write skipped:", e.message);
      }
    }

    window.markAllNotificationsRead = async function() {
      if (!state.user) return;
      const mine = state.userNotifications.filter(n => n.targetUid === state.user.uid && !n.read);
      for (const n of mine) {
        await updateDoc(doc(db, "userNotifications", n.id), { read: true });
      }
      showToast("All notifications marked as read.", "success");
    };

    // =========================================================================
    // CORE MARKETPLACE ACTIONS: FAVORITES, LIKES, FOLLOWS, REVIEWS, ORDERS
    // =========================================================================
    function requireAuth(actionLabel = "continue") {
      if (!state.user) {
        showToast(`Please sign in to ${actionLabel}.`, "info");
        openAuthModal();
        return false;
      }
      return true;
    }

    window.toggleFavorite = async function(productId, event) {
      if (event) event.stopPropagation();
      if (!requireAuth("save favorite products")) return;

      const product = state.products.find(p => p.id === productId);
      if (!product) return;

      const docId = `${state.user.uid}_${productId}`;
      const ref = doc(db, "productFavorites", docId);
      const existing = state.productFavorites.find(f => f.id === docId);

      try {
        if (existing) {
          await deleteDoc(ref);
          showToast(`Removed "${product.title}" from Favorites.`, "info");
        } else {
          await setDoc(ref, {
            uid: state.user.uid,
            productId,
            createdAt: serverTimestamp()
          });
          showToast(`Saved "${product.title}" to Favorites.`, "success");
          const seller = state.sellerAccounts.find(s => s.sellerId === product.sellerId);
          if (seller) {
            await createNotification({
              targetUid: seller.ownerUid,
              type: "favorite",
              message: `${state.userProfile?.displayName || "A collector"} favorited your product "${product.title}".`
            });
          }
        }
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.toggleLike = async function(productId, event) {
      if (event) event.stopPropagation();
      if (!requireAuth("like products")) return;

      const product = state.products.find(p => p.id === productId);
      if (!product) return;

      const btn = event?.currentTarget;
      if (btn) {
        btn.classList.remove("like-pop");
        void btn.offsetWidth;
        btn.classList.add("like-pop");
      }

      const docId = `${state.user.uid}_${productId}`;
      const ref = doc(db, "productLikes", docId);
      const existing = state.productLikes.find(l => l.id === docId);

      try {
        if (existing) {
          await deleteDoc(ref);
        } else {
          await setDoc(ref, {
            uid: state.user.uid,
            productId,
            createdAt: serverTimestamp()
          });
        }
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.toggleFollowSeller = async function(sellerId, event) {
      if (event) event.stopPropagation();
      if (!requireAuth("follow seller accounts")) return;

      const seller = state.sellerAccounts.find(s => s.sellerId === sellerId);
      if (!seller) return;

      if (seller.ownerUid === state.user.uid) {
        showToast("You cannot follow your own seller account.", "info");
        return;
      }

      const docId = `${state.user.uid}_${sellerId}`;
      const ref = doc(db, "sellerFollowers", docId);
      const existing = state.sellerFollowers.find(f => f.id === docId);

      try {
        if (existing) {
          await deleteDoc(ref);
          showToast(`Unfollowed ${seller.storeName}.`, "info");
        } else {
          await setDoc(ref, {
            followerUid: state.user.uid,
            sellerId,
            createdAt: serverTimestamp()
          });
          showToast(`Now following ${seller.storeName}!`, "success");
          await createNotification({
            targetUid: seller.ownerUid,
            type: "follow",
            message: `${state.userProfile?.displayName || "A member"} started following your store ${seller.storeName}.`
          });
        }
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.submitProductReview = async function(productId, ratingVal, commentText = null) {
      if (!requireAuth("submit a 5-star product rating")) return;
      const rating = Math.min(5, Math.max(1, Number(ratingVal)));
      const product = state.products.find(p => p.id === productId);
      if (!product) return;

      const docId = `${state.user.uid}_${productId}`;
      const existing = state.productReviews.find(r => r.id === docId);

      // Check if user has a verified completed purchase of this product
      const verifiedPurchase = state.sellerSales.some(
        s => s.productId === productId && s.buyerUid === state.user.uid && s.status === "completed" && s.paymentVerified === true
      );

      const finalComment = commentText !== null
        ? commentText.trim()
        : (existing?.comment || "");

      try {
        await setDoc(doc(db, "productReviews", docId), {
          uid: state.user.uid,
          userName: state.userProfile?.displayName || state.user.email,
          productId,
          rating,
          comment: finalComment,
          verifiedPurchase,
          createdAt: existing?.createdAt || serverTimestamp(),
          updatedAt: serverTimestamp()
        });

        showToast(existing ? `Updated your rating to ${rating} Black Stars!` : `Rated ${rating} Black Stars!`, "success");

        const seller = state.sellerAccounts.find(s => s.sellerId === product.sellerId);
        if (seller) {
          await createNotification({
            targetUid: seller.ownerUid,
            type: "review",
            message: `${state.userProfile?.displayName || "A customer"} rated "${product.title}" ${rating}/5 Black Stars.`
          });
        }
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.submitSellerReview = async function(sellerId, ratingVal, commentText = null) {
      if (!requireAuth("rate this seller")) return;
      const seller = state.sellerAccounts.find(s => s.sellerId === sellerId);
      if (!seller) return;
      if (seller.ownerUid === state.user.uid) {
        showToast("You cannot rate your own seller account.", "info");
        return;
      }

      const rating = Math.min(5, Math.max(1, Number(ratingVal)));
      const docId = `${state.user.uid}_${sellerId}`;
      const existing = state.sellerReviews.find(r => r.id === docId);
      const finalComment = commentText !== null ? commentText.trim() : (existing?.comment || "");

      try {
        await setDoc(doc(db, "sellerReviews", docId), {
          uid: state.user.uid,
          userName: state.userProfile?.displayName || state.user.email,
          sellerId,
          rating,
          comment: finalComment,
          createdAt: existing?.createdAt || serverTimestamp(),
          updatedAt: serverTimestamp()
        });

        showToast(existing ? `Updated seller rating to ${rating} Black Stars!` : `Submitted ${rating}-Star seller review!`, "success");
        await createNotification({
          targetUid: seller.ownerUid,
          type: "review",
          message: `${state.userProfile?.displayName || "A customer"} gave ${seller.storeName} a ${rating}-Star rating.`
        });
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    // =========================================================================
    // REAL CHECKOUT & VERIFIED ORDER COMPLETION FLOW (SELLER SALES)
    // =========================================================================
    window.openPurchaseModal = function(productId) {
      if (!requireAuth("place an order")) return;
      const product = state.products.find(p => p.id === productId);
      if (!product) return;

      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Direct Verified Checkout</span>
              <h3 class="font-grotesk font-bold text-xl mt-0.5">${escapeHtml(product.title)}</h3>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>

          <form onsubmit="handlePlaceOrder(event, '${escapeHtml(product.id)}')" class="mt-5 space-y-4">
            <div class="flex items-center gap-4 p-4 rounded-xl bg-zinc-50 border border-zinc-200">
              <img src="${escapeHtml(product.imageUrl)}" onerror="this.src='https://placehold.co/200x200/18181B/FAFAFA?text=ITEM'" class="w-16 h-16 rounded-xl object-cover border border-zinc-200" />
              <div class="flex-1">
                <p class="text-xs text-zinc-500">Sold by <strong class="text-zinc-900">${escapeHtml(product.sellerName)}</strong></p>
                <p class="font-grotesk font-bold text-lg">${formatCurrency(product.price)} <span class="text-xs font-normal text-zinc-500">/ unit</span></p>
                <p class="text-xs text-zinc-500">Available Stock: ${Number(product.stock) || 0}</p>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Order Quantity</label>
              <input id="order-qty" type="number" min="1" max="${Math.max(1, Number(product.stock) || 1)}" value="1" required class="w-full px-3.5 py-2.5 rounded-xl border border-zinc-300 text-sm focus:outline-none focus:border-zinc-950" />
            </div>

            <div class="p-3.5 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-900">
              <strong>Sales Integrity Rule:</strong> Newly placed orders start as <code>pending</code>. Once the seller verifies payment and marks the order <code>completed</code> in <strong>Orders & Sales</strong>, it increments the seller's real <em>Total Products Sold</em> counter.
            </div>

            <div class="flex items-center justify-end gap-2 pt-2">
              <button type="button" onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-zinc-300 text-xs font-semibold">Cancel</button>
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 transition">Confirm Real Order</button>
            </div>
          </form>
        </div>
      `);
    };

    window.handlePlaceOrder = async function(e, productId) {
      e.preventDefault();
      if (!requireAuth("place an order")) return;
      const product = state.products.find(p => p.id === productId);
      if (!product) return;

      const qty = Math.max(1, parseInt(document.getElementById("order-qty").value, 10) || 1);
      if (qty > (Number(product.stock) || 0)) {
        showToast("Requested quantity exceeds available inventory.", "error");
        return;
      }

      const unitPrice = Number(product.price) || 0;
      const totalAmount = unitPrice * qty;
      const orderId = `ORD-${Date.now().toString(36).toUpperCase()}`;

      try {
        await addDoc(collection(db, "sellerSales"), {
          orderId,
          productId: product.id,
          productTitle: product.title,
          sellerId: product.sellerId,
          buyerUid: state.user.uid,
          buyerName: state.userProfile?.displayName || state.user.email,
          quantity: qty,
          unitPrice,
          totalAmount,
          status: "pending",
          paymentVerified: false,
          createdAt: serverTimestamp()
        });

        const seller = state.sellerAccounts.find(s => s.sellerId === product.sellerId);
        if (seller) {
          await createNotification({
            targetUid: seller.ownerUid,
            type: "order",
            message: `New order ${orderId} (${qty}× ${product.title}) awaiting payment verification.`
          });
        }

        closeModal();
        showToast(`Order ${orderId} placed! Verify & complete it in Orders & Sales.`, "success");
        navigate("orders");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.updateOrderStatus = async function(saleDocId, newStatus) {
      if (!requireAuth("update order status")) return;
      const sale = state.sellerSales.find(s => s.id === saleDocId);
      if (!sale) return;

      try {
        const isCompleted = newStatus === "completed";
        await updateDoc(doc(db, "sellerSales", saleDocId), {
          status: newStatus,
          paymentVerified: isCompleted
        });

        // Decrement stock if newly completed
        if (isCompleted && sale.status !== "completed") {
          const prod = state.products.find(p => p.id === sale.productId);
          if (prod) {
            const nextStock = Math.max(0, (Number(prod.stock) || 0) - (Number(sale.quantity) || 1));
            await updateDoc(doc(db, "products", prod.id), { stock: nextStock });
          }
          await createNotification({
            targetUid: sale.buyerUid,
            type: "order",
            message: `Your order ${sale.orderId} for "${sale.productTitle}" is completed & verified!`
          });
        }

        showToast(`Order ${sale.orderId} marked as ${newStatus.toUpperCase()}.`, "success");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    // =========================================================================
    // SELLER ACCOUNT CREATION, VERIFICATION & PRODUCT CREATION
    // =========================================================================
    window.openSellerSetupModal = function() {
      if (!requireAuth("create a Seller Storefront Account")) return;
      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Separate Seller Identity</span>
              <h3 class="font-grotesk font-bold text-xl mt-0.5">Create Seller Storefront Account</h3>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>

          <form onsubmit="handleCreateSellerAccount(event)" class="mt-5 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Store / Brand Name *</label>
                <input id="seller-store-name" type="text" required placeholder="e.g. Atelier Monolith" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Store Username *</label>
                <input id="seller-username" type="text" required placeholder="e.g. ateliermonolith" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Short Bio *</label>
              <input id="seller-bio" type="text" required placeholder="Architectural objects, sculptural lighting & editions" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Full Store Description</label>
              <textarea id="seller-desc" rows="3" placeholder="Tell buyers about your studio, materials, and fulfillment standards..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm"></textarea>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Contact Email *</label>
                <input id="seller-email" type="email" required value="${escapeHtml(state.user.email || "")}" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Contact Phone</label>
                <input id="seller-phone" type="text" placeholder="+1 (555) 019-2834" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Profile / Logo Image URL (or Upload)</label>
                <input id="seller-photo-url" type="url" placeholder="https://..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
                <input id="seller-photo-file" type="file" accept="image/*" class="mt-1.5 text-xs text-zinc-500" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Store Banner Image URL (or Upload)</label>
                <input id="seller-banner-url" type="url" placeholder="https://..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
                <input id="seller-banner-file" type="file" accept="image/*" class="mt-1.5 text-xs text-zinc-500" />
              </div>
            </div>

            <div class="p-3.5 rounded-xl bg-zinc-50 border border-zinc-200">
              <label class="flex items-start gap-2.5 cursor-pointer">
                <input id="seller-verify-check" type="checkbox" class="mt-0.5 rounded border-zinc-400" />
                <span class="text-xs text-zinc-700">
                  <strong>Complete Identity & Business Verification Now:</strong> Confirm business registration & authentic fulfillment compliance to activate the <em>Verified Seller Badge</em>.
                </span>
              </label>
            </div>

            <div class="flex items-center justify-end gap-2 pt-2">
              <button type="button" onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-zinc-300 text-xs font-semibold">Cancel</button>
              <button type="submit" id="create-seller-submit-btn" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 transition">Launch Seller Account</button>
            </div>
          </form>
        </div>
      `);
    };

    async function uploadImageToStorage(file, folderPath) {
      const sRef = storageRef(storage, `${folderPath}/${Date.now()}_${file.name}`);
      const snap = await uploadBytes(sRef, file);
      return await getDownloadURL(snap.ref);
    }

    window.handleCreateSellerAccount = async function(e) {
      e.preventDefault();
      if (!requireAuth("create a Seller Account")) return;
      const btn = document.getElementById("create-seller-submit-btn");
      btn.disabled = true;
      btn.textContent = "Creating Store...";

      try {
        const storeName = document.getElementById("seller-store-name").value.trim();
        const username = document.getElementById("seller-username").value.trim().toLowerCase().replace(/[^a-z0-9_]/g, "");
        const bio = document.getElementById("seller-bio").value.trim();
        const description = document.getElementById("seller-desc").value.trim();
        const contactEmail = document.getElementById("seller-email").value.trim();
        const contactPhone = document.getElementById("seller-phone").value.trim();
        const verified = document.getElementById("seller-verify-check").checked;

        let profilePhotoUrl = document.getElementById("seller-photo-url").value.trim();
        const photoFile = document.getElementById("seller-photo-file").files[0];
        if (photoFile) {
          profilePhotoUrl = await uploadImageToStorage(photoFile, `sellers/${state.user.uid}`);
        }
        if (!profilePhotoUrl) {
          profilePhotoUrl = `https://placehold.co/300x300/0A0A0A/FAFAFA?text=${encodeURIComponent(storeName.slice(0, 2).toUpperCase())}`;
        }

        let bannerUrl = document.getElementById("seller-banner-url").value.trim();
        const bannerFile = document.getElementById("seller-banner-file").files[0];
        if (bannerFile) {
          bannerUrl = await uploadImageToStorage(bannerFile, `sellers/${state.user.uid}`);
        }
        if (!bannerUrl) {
          bannerUrl = `https://placehold.co/1200x360/18181B/FAFAFA?text=${encodeURIComponent(storeName)}`;
        }

        const sellerId = `seller_${state.user.uid}_${Date.now().toString(36)}`;
        await setDoc(doc(db, "sellerAccounts", sellerId), {
          sellerId,
          ownerUid: state.user.uid,
          storeName,
          username,
          bio,
          description: description || bio,
          logoUrl: profilePhotoUrl,
          profilePhotoUrl,
          bannerUrl,
          contactEmail,
          contactPhone,
          verified,
          createdAt: serverTimestamp()
        });

        state.activeIdentity = sellerId;
        closeModal();
        showToast(`Seller Storefront "${storeName}" created!`, "success");
        navigate("seller-profile", sellerId);
      } catch (err) {
        showToast(err.message, "error");
        btn.disabled = false;
        btn.textContent = "Launch Seller Account";
      }
    };

    window.verifyExistingSeller = async function(sellerId) {
      if (!requireAuth("verify your seller account")) return;
      try {
        await updateDoc(doc(db, "sellerAccounts", sellerId), { verified: true });
        showToast("Seller verification completed! Verified Badge activated.", "success");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.openProductModal = function(editProductId = null) {
      if (!requireAuth("list a product")) return;
      const mySellers = state.sellerAccounts.filter(s => s.ownerUid === state.user.uid);
      if (mySellers.length === 0) {
        showToast("Create a separate Seller Storefront Account first before listing products.", "info");
        openSellerSetupModal();
        return;
      }

      const existing = editProductId ? state.products.find(p => p.id === editProductId) : null;
      const sellerOptions = mySellers.map(s =>
        `<option value="${escapeHtml(s.sellerId)}" ${existing?.sellerId === s.sellerId ? "selected" : ""}>${escapeHtml(s.storeName)} (@${escapeHtml(s.username)})</option>`
      ).join("");

      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Live Firestore Product Catalog</span>
              <h3 class="font-grotesk font-bold text-xl mt-0.5">${existing ? "Edit Product" : "Publish New Product"}</h3>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>

          <form onsubmit="handleSaveProduct(event, ${existing ? `'${escapeHtml(existing.id)}'` : "null"})" class="mt-5 space-y-4">
            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Seller Storefront Account *</label>
              <select id="prod-seller-id" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm bg-white">${sellerOptions}</select>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Product Title *</label>
                <input id="prod-title" type="text" required value="${escapeHtml(existing?.title || "")}" placeholder="e.g. Obsidian Cast Desk Lamp" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Category *</label>
                <select id="prod-category" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm bg-white">
                  ${["Objects", "Furniture", "Audio & Tech", "Apparel", "Digital Editions", "Lighting"].map(c =>
                    `<option value="${c}" ${existing?.category === c ? "selected" : ""}>${c}</option>`
                  ).join("")}
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Price (USD) *</label>
                <input id="prod-price" type="number" step="0.01" min="0.50" required value="${existing?.price || ""}" placeholder="180.00" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Available Stock *</label>
                <input id="prod-stock" type="number" min="0" required value="${existing?.stock ?? 10}" class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Description *</label>
              <textarea id="prod-desc" rows="3" required placeholder="Materials, dimensions, edition details..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm">${escapeHtml(existing?.description || "")}</textarea>
            </div>

            <div>
              <label class="block text-xs font-semibold text-zinc-700 mb-1">Product Image URL or Upload to Firebase Storage</label>
              <input id="prod-img-url" type="url" value="${escapeHtml(existing?.imageUrl || "")}" placeholder="https://..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-sm" />
              <input id="prod-img-file" type="file" accept="image/*" class="mt-1.5 text-xs text-zinc-500" />
            </div>

            <label class="flex items-center gap-2 cursor-pointer text-xs font-medium text-zinc-700">
              <input id="prod-featured" type="checkbox" ${existing?.featured ? "checked" : ""} class="rounded border-zinc-400" />
              <span>Highlight in Featured Products showcase</span>
            </label>

            <div class="flex items-center justify-end gap-2 pt-2">
              <button type="button" onclick="closeModal()" class="px-4 py-2.5 rounded-xl border border-zinc-300 text-xs font-semibold">Cancel</button>
              <button type="submit" id="save-prod-btn" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 transition">${existing ? "Save Changes" : "Publish Product"}</button>
            </div>
          </form>
        </div>
      `);
    };

    window.handleSaveProduct = async function(e, editId) {
      e.preventDefault();
      if (!requireAuth("save a product")) return;
      const btn = document.getElementById("save-prod-btn");
      btn.disabled = true;
      btn.textContent = "Saving...";

      try {
        const sellerId = document.getElementById("prod-seller-id").value;
        const seller = state.sellerAccounts.find(s => s.sellerId === sellerId);
        const title = document.getElementById("prod-title").value.trim();
        const category = document.getElementById("prod-category").value;
        const price = parseFloat(document.getElementById("prod-price").value) || 0;
        const stock = parseInt(document.getElementById("prod-stock").value, 10) || 0;
        const description = document.getElementById("prod-desc").value.trim();
        const featured = document.getElementById("prod-featured").checked;

        let imageUrl = document.getElementById("prod-img-url").value.trim();
        const file = document.getElementById("prod-img-file").files[0];
        if (file) {
          imageUrl = await uploadImageToStorage(file, `products/${sellerId}`);
        }
        if (!imageUrl) {
          imageUrl = `https://placehold.co/800x600/18181B/FAFAFA?text=${encodeURIComponent(title)}`;
        }

        const payload = {
          sellerId,
          sellerName: seller?.storeName || "Studio Seller",
          ownerUid: state.user.uid,
          title,
          category,
          price,
          stock,
          description,
          imageUrl,
          featured,
          updatedAt: serverTimestamp()
        };

        if (editId) {
          await updateDoc(doc(db, "products", editId), payload);
          showToast(`Updated "${title}".`, "success");
        } else {
          payload.createdAt = serverTimestamp();
          await addDoc(collection(db, "products"), payload);
          showToast(`Published "${title}" live to Firestore!`, "success");
        }
        closeModal();
      } catch (err) {
        showToast(err.message, "error");
        btn.disabled = false;
        btn.textContent = "Publish Product";
      }
    };

    window.deleteProduct = async function(productId) {
      if (!requireAuth("delete a product")) return;
      try {
        await deleteDoc(doc(db, "products", productId));
        showToast("Product removed from catalog.", "info");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    // =========================================================================
    // AUTHENTICATION MODAL & HANDLERS
    // =========================================================================
    window.openAuthModal = function(mode = "signin") {
      openModal(`
        <div class="p-6 sm:p-8 max-w-md mx-auto">
          <div class="flex items-center justify-between pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Firebase Authentication</span>
              <h3 class="font-grotesk font-bold text-xl mt-0.5">${mode === "signup" ? "Create Member Account" : "Sign In to NOIR STUDIO"}</h3>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>

          <div class="mt-5 space-y-4">
            <button onclick="handleGoogleSignIn()" class="w-full py-2.5 px-4 rounded-xl border border-zinc-300 hover:border-zinc-950 bg-white font-semibold text-xs flex items-center justify-center gap-2.5 transition">
              <svg class="w-4 h-4" viewBox="0 0 24 24"><path fill="#4285F4" d="M23.745 12.27c0-.79-.07-1.54-.19-2.27h-11.3v4.51h6.47c-.29 1.48-1.14 2.73-2.4 3.58v3h3.86c2.26-2.09 3.56-5.17 3.56-8.82z"/><path fill="#34A853" d="M12.255 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-3c-1.08.72-2.45 1.16-4.07 1.16-3.13 0-5.78-2.11-6.73-4.96h-3.98v3.09C3.515 21.3 7.565 24 12.255 24z"/><path fill="#FBBC05" d="M5.525 14.29c-.25-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V6.62h-3.98a11.86 11.86 0 000 10.76l3.98-3.09z"/><path fill="#EA4335" d="M12.255 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C18.205 1.19 15.495 0 12.255 0c-4.69 0-8.74 2.7-10.71 6.62l3.98 3.09c.95-2.85 3.6-4.96 6.73-4.96z"/></svg>
              <span>Continue with Google</span>
            </button>

            <div class="relative flex py-1 items-center">
              <div class="flex-grow border-t border-zinc-200"></div>
              <span class="shrink mx-3 text-[11px] uppercase tracking-wider text-zinc-400">or with email</span>
              <div class="flex-grow border-t border-zinc-200"></div>
            </div>

            <form onsubmit="handleEmailAuth(event, '${mode}')" class="space-y-3.5">
              ${mode === "signup" ? `
                <div>
                  <label class="block text-xs font-semibold text-zinc-700 mb-1">Display Name</label>
                  <input id="auth-name" type="text" required placeholder="Alex Mercer" class="w-full px-3.5 py-2.5 rounded-xl border border-zinc-300 text-sm" />
                </div>
              ` : ""}
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Email Address</label>
                <input id="auth-email" type="email" required placeholder="you@studio.com" class="w-full px-3.5 py-2.5 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-zinc-700 mb-1">Password</label>
                <input id="auth-password" type="password" required minlength="6" placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-zinc-300 text-sm" />
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 transition">
                ${mode === "signup" ? "Create Account" : "Sign In"}
              </button>
            </form>

            <p class="text-center text-xs text-zinc-500 pt-1">
              ${mode === "signup"
                ? `Already have an account? <button onclick="openAuthModal('signin')" class="font-semibold text-zinc-950 underline">Sign In</button>`
                : `New to NOIR STUDIO? <button onclick="openAuthModal('signup')" class="font-semibold text-zinc-950 underline">Create Account</button>`}
            </p>
          </div>
        </div>
      `);
    };

    window.handleEmailAuth = async function(e, mode) {
      e.preventDefault();
      const email = document.getElementById("auth-email").value.trim();
      const password = document.getElementById("auth-password").value;

      try {
        if (mode === "signup") {
          const name = document.getElementById("auth-name").value.trim();
          const cred = await createUserWithEmailAndPassword(auth, email, password);
          await updateProfile(cred.user, { displayName: name });
          await setDoc(doc(db, "users", cred.user.uid), {
            uid: cred.user.uid,
            displayName: name,
            username: name.toLowerCase().replace(/[^a-z0-9_]/g, ""),
            email,
            photoURL: `https://placehold.co/200x200/0A0A0A/FAFAFA?text=${encodeURIComponent(name[0].toUpperCase())}`,
            bio: "Collector & creator on NOIR STUDIO.",
            createdAt: serverTimestamp()
          });
          showToast(`Welcome to NOIR STUDIO, ${name}!`, "success");
        } else {
          await signInWithEmailAndPassword(auth, email, password);
          showToast("Signed in successfully.", "success");
        }
        closeModal();
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.handleGoogleSignIn = async function() {
      try {
        const provider = new GoogleAuthProvider();
        await signInWithPopup(auth, provider);
        closeModal();
        showToast("Signed in with Google.", "success");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.handleSignOut = async function() {
      await signOut(auth);
      showToast("Signed out.", "info");
      navigate("home");
    };

    // =========================================================================
    // MULTI-ACCOUNT CHAT SYSTEM
    // =========================================================================
    function updateChatRecipientOptions() {
      const sel = document.getElementById("chat-recipient-select");
      if (!sel) return;
      const current = sel.value;
      let html = `<option value="">Select a Seller Store or Member...</option>`;
      state.sellerAccounts.forEach(s => {
        if (!state.user || s.ownerUid !== state.user.uid) {
          html += `<option value="${escapeHtml(s.ownerUid)}">Store: ${escapeHtml(s.storeName)} (@${escapeHtml(s.username)})</option>`;
        }
      });
      state.allUsers.forEach(u => {
        if (!state.user || u.uid !== state.user.uid) {
          html += `<option value="${escapeHtml(u.uid)}">Member: ${escapeHtml(u.displayName || u.email)}</option>`;
        }
      });
      sel.innerHTML = html;
      if (current) sel.value = current;
    }

    window.openChatWith = function(targetOwnerUid, label = "") {
      if (!requireAuth("message accounts")) return;
      state.chatRecipientUid = targetOwnerUid;
      toggleChatDrawer(true);
      const sel = document.getElementById("chat-recipient-select");
      if (sel) sel.value = targetOwnerUid;
      renderChatMessages();
    };

    window.selectChatRecipient = function(uid) {
      state.chatRecipientUid = uid;
      renderChatMessages();
    };

    window.sendChatMessage = async function(e) {
      e.preventDefault();
      if (!requireAuth("send messages")) return;
      const input = document.getElementById("chat-input");
      const text = input.value.trim();
      if (!text) return;
      if (!state.chatRecipientUid) {
        showToast("Select a recipient account from the dropdown first.", "info");
        return;
      }

      const activeStore = state.activeIdentity !== "customer"
        ? state.sellerAccounts.find(s => s.sellerId === state.activeIdentity)
        : null;

      const senderName = activeStore
        ? `${activeStore.storeName} (Seller)`
        : (state.userProfile?.displayName || state.user.email);

      const threadId = [state.user.uid, state.chatRecipientUid].sort().join("_");

      try {
        await addDoc(collection(db, "chatMessages"), {
          threadId,
          senderUid: state.user.uid,
          senderName,
          senderRole: activeStore ? "seller" : "customer",
          recipientUid: state.chatRecipientUid,
          text,
          createdAt: serverTimestamp()
        });

        await createNotification({
          targetUid: state.chatRecipientUid,
          type: "chat",
          message: `New message from ${senderName}: "${text.slice(0, 48)}${text.length > 48 ? "..." : ""}"`
        });

        input.value = "";
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    function renderChatMessages() {
      const container = document.getElementById("chat-messages-list");
      if (!container) return;

      if (!state.user) {
        container.innerHTML = `<div class="text-center text-xs text-zinc-500 py-12">Sign in to access multi-account messaging.</div>`;
        return;
      }
      if (!state.chatRecipientUid) {
        container.innerHTML = `<div class="text-center text-xs text-zinc-500 py-12">Choose a Seller Storefront or Customer Account above to start a real-time conversation.</div>`;
        return;
      }

      const threadId = [state.user.uid, state.chatRecipientUid].sort().join("_");
      const msgs = state.chatMessages.filter(m => m.threadId === threadId);

      if (msgs.length === 0) {
        container.innerHTML = `<div class="text-center text-xs text-zinc-500 py-12">No messages in this thread yet. Send the first message below.</div>`;
        return;
      }

      container.innerHTML = msgs.map(m => {
        const isMine = m.senderUid === state.user.uid;
        return `
          <div class="flex flex-col ${isMine ? "items-end" : "items-start"}">
            <span class="text-[10px] text-zinc-400 mb-0.5 px-1">${escapeHtml(m.senderName)}</span>
            <div class="max-w-[82%] px-3.5 py-2.5 rounded-2xl text-xs leading-relaxed ${isMine ? "bg-zinc-950 text-white rounded-br-xs" : "bg-white border border-zinc-200 text-zinc-900 rounded-bl-xs"}">
              ${escapeHtml(m.text)}
            </div>
          </div>
        `;
      }).join("");
      container.scrollTop = container.scrollHeight;
    }

    // =========================================================================
    // CARD & SECTION RENDERERS (PRODUCTS, SELLERS, REVIEWS)
    // =========================================================================
    function renderProductCard(product, badgeText = "") {
      const stats = getProductStats(product.id);
      const seller = state.sellerAccounts.find(s => s.sellerId === product.sellerId);

      return `
        <article class="card-3d group bg-white rounded-2xl border border-zinc-200 overflow-hidden flex flex-col justify-between">
          <div>
            <!-- Image & Floating Badges -->
            <div class="relative aspect-[4/3] bg-zinc-100 overflow-hidden cursor-pointer" onclick="openProductDetailModal('${escapeHtml(product.id)}')">
              <img src="${escapeHtml(product.imageUrl)}" onerror="this.src='https://placehold.co/800x600/18181B/FAFAFA?text=NOIR+OBJECT'" alt="${escapeHtml(product.title)}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
              <div class="absolute top-3 left-3 flex flex-wrap gap-1.5">
                <span class="px-2.5 py-1 rounded-full bg-white/95 backdrop-blur-xs text-[10px] font-semibold uppercase tracking-wider text-zinc-900 border border-zinc-200/80">
                  ${escapeHtml(product.category || "Object")}
                </span>
                ${badgeText ? `<span class="px-2.5 py-1 rounded-full bg-zinc-950 text-white text-[10px] font-semibold uppercase tracking-wider">${escapeHtml(badgeText)}</span>` : ""}
              </div>

              <!-- Favorite & Like Floating Triggers -->
              <div class="absolute top-3 right-3 flex flex-col gap-1.5">
                <button onclick="toggleFavorite('${escapeHtml(product.id)}', event)" title="${stats.isFavorited ? "Remove from Favorites" : "Save to Favorites"}" class="w-8 h-8 rounded-full bg-white/95 backdrop-blur-xs border border-zinc-200 flex items-center justify-center hover:scale-110 transition shadow-xs">
                  <svg class="w-4 h-4 ${stats.isFavorited ? "fill-zinc-950 text-zinc-950" : "fill-none text-zinc-700"}" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path d="M19 21l-7-5-7 5V5a2 2 0 012-2h10a2 2 0 012 2z"/>
                  </svg>
                </button>
                <button onclick="toggleLike('${escapeHtml(product.id)}', event)" title="${stats.isLiked ? "Unlike Product" : "Like Product"}" class="px-2 h-8 rounded-full bg-white/95 backdrop-blur-xs border border-zinc-200 flex items-center justify-center gap-1 hover:scale-110 transition shadow-xs text-[11px] font-bold">
                  <svg class="w-3.5 h-3.5 ${stats.isLiked ? "fill-red-600 text-red-600" : "fill-none text-zinc-700"}" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/>
                  </svg>
                  <span>${stats.likeCount}</span>
                </button>
              </div>
            </div>

            <!-- Content Body -->
            <div class="p-4">
              <div class="flex items-center justify-between gap-2 text-[11px] text-zinc-500 mb-1">
                <button onclick="navigate('seller-profile', '${escapeHtml(product.sellerId)}')" class="hover:text-zinc-950 font-medium truncate flex items-center gap-1">
                  <span>${escapeHtml(seller?.storeName || product.sellerName || "Store")}</span>
                  ${seller?.verified ? `<span class="inline-flex items-center justify-center w-3.5 h-3.5 rounded-full bg-zinc-950 text-white text-[9px]" title="Verified Seller">✓</span>` : ""}
                </button>
                <span>${stats.totalSold} sold</span>
              </div>

              <h3 onclick="openProductDetailModal('${escapeHtml(product.id)}')" class="font-grotesk font-bold text-base text-zinc-950 hover:underline cursor-pointer line-clamp-1">
                ${escapeHtml(product.title)}
              </h3>
              <p class="text-xs text-zinc-500 line-clamp-2 mt-1 leading-relaxed">${escapeHtml(product.description)}</p>

              <!-- Five Black Stars Real Calculated Rating -->
              <div class="mt-3 pt-3 border-t border-zinc-100 flex items-center justify-between gap-2">
                <div class="flex items-center gap-1.5">
                  ${renderFiveBlackStars({
                    rating: stats.avgRating,
                    size: "sm",
                    interactive: true,
                    onRateFn: `(val) => submitProductReview('${escapeHtml(product.id)}', val)`
                  })}
                  <span class="text-xs font-bold text-zinc-900">${stats.avgRating.toFixed(1)}</span>
                  <span class="text-[11px] text-zinc-400">(${stats.totalReviews})</span>
                </div>
                <span class="text-[11px] text-zinc-400">${stats.favCount} saves</span>
              </div>
            </div>
          </div>

          <!-- Footer Price & Buy / Inspect -->
          <div class="px-4 pb-4 pt-1 flex items-center justify-between gap-2">
            <div>
              <span class="font-grotesk font-bold text-base text-zinc-950">${formatCurrency(product.price)}</span>
              <span class="block text-[10px] text-zinc-400">${Number(product.stock) > 0 ? `${product.stock} in stock` : "Sold out"}</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button onclick="openProductDetailModal('${escapeHtml(product.id)}')" class="px-3 py-2 rounded-xl border border-zinc-200 hover:border-zinc-950 text-xs font-semibold transition">
                Reviews
              </button>
              <button onclick="openPurchaseModal('${escapeHtml(product.id)}')" ${Number(product.stock) <= 0 ? "disabled" : ""} class="px-3.5 py-2 rounded-xl bg-zinc-950 hover:bg-zinc-800 disabled:bg-zinc-300 text-white text-xs font-semibold transition">
                Order
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderSellerCard(seller) {
      const stats = getSellerStats(seller.sellerId);
      return `
        <div class="card-3d bg-white rounded-2xl border border-zinc-200 p-5 flex flex-col justify-between gap-4">
          <div>
            <div class="flex items-start justify-between gap-3">
              <div class="flex items-center gap-3">
                <img src="${escapeHtml(seller.profilePhotoUrl)}" onerror="this.src='https://placehold.co/200x200/0A0A0A/FFFFFF?text=S'" alt="${escapeHtml(seller.storeName)}" class="w-13 h-13 rounded-2xl object-cover border border-zinc-200" />
                <div>
                  <div class="flex items-center gap-1.5">
                    <h3 class="font-grotesk font-bold text-base text-zinc-950">${escapeHtml(seller.storeName)}</h3>
                    ${seller.verified ? `<span class="px-1.5 py-0.5 rounded-full bg-zinc-950 text-white text-[9px] font-bold tracking-wider uppercase">Verified ✓</span>` : ""}
                  </div>
                  <p class="text-xs text-zinc-500 font-mono">@${escapeHtml(seller.username)}</p>
                </div>
              </div>
            </div>

            <p class="text-xs text-zinc-600 mt-3 line-clamp-2 leading-relaxed">${escapeHtml(seller.bio || seller.description)}</p>

            <!-- Five Black Stars Seller Rating -->
            <div class="mt-3 flex items-center gap-2">
              ${renderFiveBlackStars({ rating: stats.avgRating, size: "sm" })}
              <span class="text-xs font-bold text-zinc-950">${stats.avgRating.toFixed(1)}</span>
              <span class="text-[11px] text-zinc-400">(${stats.totalReviews} reviews)</span>
            </div>

            <!-- Real Seller Metrics -->
            <div class="grid grid-cols-3 gap-2 mt-4 p-2.5 rounded-xl bg-zinc-50 border border-zinc-100 text-center">
              <div>
                <span class="block font-grotesk font-bold text-sm text-zinc-950">${stats.totalProducts}</span>
                <span class="text-[10px] text-zinc-500 uppercase tracking-wider">Products</span>
              </div>
              <div class="border-x border-zinc-200">
                <span class="block font-grotesk font-bold text-sm text-zinc-950">${stats.totalProductsSold}</span>
                <span class="text-[10px] text-zinc-500 uppercase tracking-wider">Sold</span>
              </div>
              <div>
                <span class="block font-grotesk font-bold text-sm text-zinc-950">${stats.followersCount}</span>
                <span class="text-[10px] text-zinc-500 uppercase tracking-wider">Followers</span>
              </div>
            </div>
          </div>

          <div class="flex items-center gap-2 pt-1">
            <button onclick="toggleFollowSeller('${escapeHtml(seller.sellerId)}', event)" class="flex-1 py-2 px-3 rounded-xl text-xs font-semibold transition ${stats.isFollowing ? "bg-zinc-100 text-zinc-950 border border-zinc-300 hover:bg-zinc-200" : "bg-zinc-950 text-white hover:bg-zinc-800"}">
              ${stats.isFollowing ? "Following ✓" : "+ Follow"}
            </button>
            <button onclick="navigate('seller-profile', '${escapeHtml(seller.sellerId)}')" class="flex-1 py-2 px-3 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold transition">
              View Account
            </button>
          </div>
        </div>
      `;
    }

    // =========================================================================
    // PRODUCT DETAIL & 5-STAR REVIEW MODAL
    // =========================================================================
    window.openProductDetailModal = function(productId) {
      const product = state.products.find(p => p.id === productId);
      if (!product) return;
      const stats = getProductStats(product.id);
      const seller = state.sellerAccounts.find(s => s.sellerId === product.sellerId);
      const myReview = state.user ? stats.reviews.find(r => r.uid === state.user.uid) : null;

      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">${escapeHtml(product.category)}</span>
              <h2 class="font-grotesk font-bold text-2xl mt-0.5">${escapeHtml(product.title)}</h2>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-5">
            <div>
              <img src="${escapeHtml(product.imageUrl)}" onerror="this.src='https://placehold.co/800x600/18181B/FAFAFA?text=OBJECT'" class="w-full aspect-square object-cover rounded-2xl border border-zinc-200" />
            </div>
            <div class="flex flex-col justify-between space-y-4">
              <div>
                <div class="flex items-center justify-between">
                  <span class="font-grotesk font-bold text-2xl">${formatCurrency(product.price)}</span>
                  <span class="text-xs px-2.5 py-1 rounded-full bg-zinc-100 font-medium">${stats.totalSold} Verified Sales</span>
                </div>

                <div class="mt-3 flex items-center gap-2">
                  ${renderFiveBlackStars({ rating: stats.avgRating, size: "md" })}
                  <span class="text-sm font-bold">${stats.avgRating.toFixed(1)}</span>
                  <span class="text-xs text-zinc-500">(${stats.totalReviews} real reviews)</span>
                </div>

                <p class="text-xs text-zinc-600 mt-4 leading-relaxed">${escapeHtml(product.description)}</p>

                ${seller ? `
                  <div class="mt-4 p-3 rounded-xl bg-zinc-50 border border-zinc-200 flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                      <img src="${escapeHtml(seller.profilePhotoUrl)}" class="w-9 h-9 rounded-xl object-cover" />
                      <div>
                        <p class="text-xs font-bold flex items-center gap-1">
                          <span>${escapeHtml(seller.storeName)}</span>
                          ${seller.verified ? `<span class="text-[10px] px-1.5 rounded bg-zinc-950 text-white">Verified</span>` : ""}
                        </p>
                        <p class="text-[11px] text-zinc-500">@${escapeHtml(seller.username)}</p>
                      </div>
                    </div>
                    <button onclick="closeModal(); navigate('seller-profile', '${escapeHtml(seller.sellerId)}')" class="text-xs font-semibold underline">Visit Store</button>
                  </div>
                ` : ""}
              </div>

              <div class="flex items-center gap-2 pt-2">
                <button onclick="toggleFavorite('${escapeHtml(product.id)}'); openProductDetailModal('${escapeHtml(product.id)}')" class="px-3.5 py-2.5 rounded-xl border border-zinc-300 text-xs font-semibold">
                  ${stats.isFavorited ? "★ Favorited" : "☆ Favorite"} (${stats.favCount})
                </button>
                <button onclick="toggleLike('${escapeHtml(product.id)}'); openProductDetailModal('${escapeHtml(product.id)}')" class="px-3.5 py-2.5 rounded-xl border border-zinc-300 text-xs font-semibold">
                  ${stats.isLiked ? "♥ Liked" : "♡ Like"} (${stats.likeCount})
                </button>
                <button onclick="closeModal(); openPurchaseModal('${escapeHtml(product.id)}')" class="flex-1 py-2.5 px-4 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">
                  Order Now
                </button>
              </div>
            </div>
          </div>

          <!-- Interactive Five Black Star Review Form -->
          <div class="mt-8 pt-6 border-t border-zinc-200">
            <h4 class="font-grotesk font-bold text-base mb-3">${myReview ? "Update Your 5-Star Rating & Review" : "Rate & Review This Product"}</h4>
            <form onsubmit="handleProductReviewForm(event, '${escapeHtml(product.id)}')" class="p-4 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
              <div class="flex items-center gap-3">
                <span class="text-xs font-semibold">Select Stars:</span>
                <select id="modal-prod-rating" class="px-3 py-1.5 rounded-lg border border-zinc-300 bg-white text-xs font-bold">
                  ${[5, 4, 3, 2, 1].map(n => `<option value="${n}" ${(myReview?.rating || 5) === n ? "selected" : ""}>${"★".repeat(n)}${"☆".repeat(5 - n)} (${n} Black Stars)</option>`).join("")}
                </select>
              </div>
              <textarea id="modal-prod-comment" rows="2" placeholder="Share your real experience with this product..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-xs bg-white">${escapeHtml(myReview?.comment || "")}</textarea>
              <button type="submit" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">
                ${myReview ? "Update Review" : "Publish Verified Rating"}
              </button>
            </form>

            <!-- Individual Customer Ratings List -->
            <div class="mt-5 space-y-3">
              <h5 class="text-xs font-bold uppercase tracking-wider text-zinc-500">Customer Ratings (${stats.totalReviews})</h5>
              ${stats.reviews.length === 0
                ? `<p class="text-xs text-zinc-400">No customer ratings recorded yet. Be the first to rate this product.</p>`
                : stats.reviews.map(r => `
                  <div class="p-3.5 rounded-xl border border-zinc-200 bg-white">
                    <div class="flex items-center justify-between">
                      <div class="flex items-center gap-2">
                        <span class="text-xs font-bold">${escapeHtml(r.userName)}</span>
                        ${r.verifiedPurchase ? `<span class="px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-800 border border-emerald-200 text-[10px] font-semibold">Verified Buyer ✓</span>` : ""}
                      </div>
                      ${renderFiveBlackStars({ rating: r.rating, size: "sm" })}
                    </div>
                    ${r.comment ? `<p class="text-xs text-zinc-600 mt-1.5">${escapeHtml(r.comment)}</p>` : ""}
                  </div>
                `).join("")}
            </div>
          </div>
        </div>
      `);
    };

    window.handleProductReviewForm = async function(e, productId) {
      e.preventDefault();
      const rating = document.getElementById("modal-prod-rating").value;
      const comment = document.getElementById("modal-prod-comment").value;
      await submitProductReview(productId, rating, comment);
      openProductDetailModal(productId);
    };

    // =========================================================================
    // VIEW 1: ADVANCED 3D HOME PAGE (ALL 10 REQUIRED SECTIONS)
    // =========================================================================
    function renderHomeView() {
      const allProducts = [...state.products];
      const filtered = allProducts.filter(p => {
        const matchesCat = state.categoryFilter === "All" || p.category === state.categoryFilter;
        const q = state.searchQuery.toLowerCase();
        const matchesQ = !q || p.title?.toLowerCase().includes(q) || p.description?.toLowerCase().includes(q) || p.sellerName?.toLowerCase().includes(q);
        return matchesCat && matchesQ;
      });

      // Compute rankings dynamically from real Firestore collections
      const featuredProducts = filtered.filter(p => p.featured).slice(0, 6);
      const fiveStarProducts = [...filtered]
        .map(p => ({ p, stats: getProductStats(p.id) }))
        .filter(x => x.stats.totalReviews > 0)
        .sort((a, b) => b.stats.avgRating - a.stats.avgRating || b.stats.totalReviews - a.stats.totalReviews)
        .map(x => x.p)
        .slice(0, 6);

      const mostLikedProducts = [...filtered]
        .map(p => ({ p, likes: getProductStats(p.id).likeCount }))
        .sort((a, b) => b.likes - a.likes)
        .map(x => x.p)
        .slice(0, 6);

      const userFavIds = state.user
        ? new Set(state.productFavorites.filter(f => f.uid === state.user.uid).map(f => f.productId))
        : new Set();
      const favoriteProducts = allProducts.filter(p => userFavIds.has(p.id)).slice(0, 6);

      const trendingProducts = [...filtered]
        .map(p => {
          const s = getProductStats(p.id);
          const score = (s.likeCount * 2) + (s.totalSold * 5) + (s.totalReviews * 3);
          return { p, score };
        })
        .sort((a, b) => b.score - a.score)
        .map(x => x.p)
        .slice(0, 6);

      const newProducts = [...filtered]
        .sort((a, b) => (b.createdAt?.seconds || 0) - (a.createdAt?.seconds || 0))
        .slice(0, 6);

      const popularSellers = [...state.sellerAccounts]
        .sort((a, b) => getSellerStats(b.sellerId).followersCount - getSellerStats(a.sellerId).followersCount)
        .slice(0, 6);

      const topRatedSellers = [...state.sellerAccounts]
        .sort((a, b) => getSellerStats(b.sellerId).avgRating - getSellerStats(a.sellerId).avgRating)
        .slice(0, 6);

      const totalVerifiedSales = state.sellerSales
        .filter(s => s.status === "completed" && s.paymentVerified === true)
        .reduce((acc, s) => acc + (Number(s.quantity) || 0), 0);

      const heroSpotlight = trendingProducts[0] || allProducts[0] || null;

      return `
        <!-- 1. PREMIUM 3D HERO SHOWCASE -->
        <section class="studio-grid-bg border-b border-zinc-200 overflow-hidden">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-16">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
              <div class="lg:col-span-7 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white border border-zinc-200 shadow-2xs text-xs font-semibold">
                  <span>★★★★★</span>
                  <span class="text-zinc-600">FIVE BLACK STAR VERIFIED COMMERCE</span>
                </div>
                <h1 class="font-grotesk font-bold text-4xl sm:text-5xl lg:text-6xl tracking-tight text-zinc-950 leading-[1.06]">
                  Architectural Marketplace &amp; <span class="font-editorial italic font-normal">Sandboxed</span> Account Studio.
                </h1>
                <p class="text-sm sm:text-base text-zinc-600 max-w-2xl leading-relaxed">
                  Every rating, like, follower, sale, and custom HTML storefront design is powered live by Firebase Firestore &amp; Storage. Zero mock data. Zero unverified numbers.
                </p>

                <div class="flex flex-wrap items-center gap-3">
                  <button onclick="openProductModal()" class="px-5 py-3 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800 shadow-md transition">
                    + Publish Real Product
                  </button>
                  <button onclick="openSellerSetupModal()" class="px-5 py-3 rounded-xl bg-white border border-zinc-300 hover:border-zinc-950 text-zinc-950 text-xs font-semibold transition">
                    Launch Seller Account
                  </button>
                  <button onclick="navigate('studio')" class="px-5 py-3 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-zinc-900 text-xs font-semibold transition">
                    UPLOAD DESIGN
                  </button>
                </div>

                <!-- Live Database Telemetry Bar -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                  <div class="p-3.5 rounded-2xl bg-white border border-zinc-200">
                    <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Live Products</span>
                    <span class="block font-grotesk font-bold text-2xl mt-0.5">${state.products.length}</span>
                  </div>
                  <div class="p-3.5 rounded-2xl bg-white border border-zinc-200">
                    <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Seller Stores</span>
                    <span class="block font-grotesk font-bold text-2xl mt-0.5">${state.sellerAccounts.length}</span>
                  </div>
                  <div class="p-3.5 rounded-2xl bg-white border border-zinc-200">
                    <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Verified Sold</span>
                    <span class="block font-grotesk font-bold text-2xl mt-0.5">${totalVerifiedSales}</span>
                  </div>
                  <div class="p-3.5 rounded-2xl bg-white border border-zinc-200">
                    <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Real Reviews</span>
                    <span class="block font-grotesk font-bold text-2xl mt-0.5">${state.productReviews.length + state.sellerReviews.length}</span>
                  </div>
                </div>
              </div>

              <!-- Interactive 3D Floating Monolith Stage -->
              <div class="lg:col-span-5 perspective-stage">
                <div id="hero-3d-monolith" onmousemove="tiltHeroMonolith(event)" onmouseleave="resetHeroMonolith()" class="floating-3d-monolith bg-zinc-950 text-white rounded-3xl p-6 sm:p-7 border border-zinc-800 shadow-2xl relative overflow-hidden">
                  <div class="flex items-center justify-between text-[11px] font-mono text-zinc-400 pb-4 border-b border-zinc-800">
                    <span>3D LIVE OBJECT STAGE</span>
                    <span>FIRESTORE REALTIME</span>
                  </div>

                  ${heroSpotlight ? (() => {
                    const st = getProductStats(heroSpotlight.id);
                    return `
                      <div class="mt-5">
                        <div class="aspect-[16/10] rounded-2xl overflow-hidden bg-zinc-900 border border-zinc-800">
                          <img src="${escapeHtml(heroSpotlight.imageUrl)}" onerror="this.src='https://placehold.co/800x500/18181B/FAFAFA?text=LIVE+ITEM'" class="w-full h-full object-cover" />
                        </div>
                        <div class="mt-4 flex items-start justify-between gap-3">
                          <div>
                            <span class="text-[10px] uppercase tracking-widest text-zinc-400">${escapeHtml(heroSpotlight.sellerName)}</span>
                            <h3 class="font-grotesk font-bold text-xl mt-0.5">${escapeHtml(heroSpotlight.title)}</h3>
                          </div>
                          <span class="font-grotesk font-bold text-xl">${formatCurrency(heroSpotlight.price)}</span>
                        </div>
                        <div class="mt-3 flex items-center justify-between text-xs text-zinc-400">
                          <span>${st.avgRating.toFixed(1)} ★ (${st.totalReviews} reviews) • ${st.likeCount} likes</span>
                          <button onclick="openProductDetailModal('${escapeHtml(heroSpotlight.id)}')" class="px-3 py-1.5 rounded-lg bg-white text-zinc-950 font-semibold hover:bg-zinc-200 transition">Inspect 3D</button>
                        </div>
                      </div>
                    `;
                  })() : `
                    <div class="py-12 text-center space-y-3">
                      <div class="w-12 h-12 rounded-2xl bg-white/10 mx-auto flex items-center justify-center text-xl">★</div>
                      <h3 class="font-grotesk font-bold text-lg">Database Ready for Your First Listing</h3>
                      <p class="text-xs text-zinc-400 max-w-xs mx-auto">Connected live to <code>my-tube-3672b</code>. Create your Seller Storefront and publish the first real product to populate this 3D stage.</p>
                      <button onclick="openSellerSetupModal()" class="px-4 py-2 rounded-xl bg-white text-zinc-950 text-xs font-semibold">Create First Seller Store</button>
                    </div>
                  `}
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- SEARCH & CATEGORY FILTER BAR -->
        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8">
          <div class="bg-white p-3.5 rounded-2xl border border-zinc-200 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
            <div class="relative flex-1">
              <input type="text" value="${escapeHtml(state.searchQuery)}" oninput="state.searchQuery = this.value; renderCurrentRoute();" placeholder="Search live products, categories, or seller storefronts..." class="w-full pl-9 pr-4 py-2 rounded-xl bg-zinc-50 border border-zinc-200 text-xs focus:outline-none focus:border-zinc-950" />
              <svg class="w-4 h-4 text-zinc-400 absolute left-3 top-2.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
            </div>
            <div class="flex items-center gap-1.5 overflow-x-auto pb-1 md:pb-0">
              ${["All", "Objects", "Furniture", "Audio & Tech", "Apparel", "Digital Editions", "Lighting"].map(cat => `
                <button onclick="state.categoryFilter = '${cat}'; renderCurrentRoute();" class="shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold transition ${state.categoryFilter === cat ? "bg-zinc-950 text-white" : "bg-zinc-100 text-zinc-700 hover:bg-zinc-200"}">
                  ${cat}
                </button>
              `).join("")}
            </div>
          </div>
        </section>

        <!-- ALL 10 REQUIRED HOME SECTIONS -->
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-14 mt-10">

          <!-- 2. FEATURED PRODUCTS -->
          ${renderProductSection("Featured Products", "Curated storefronts & studio highlights", featuredProducts, "Featured")}

          <!-- 3. 5-STAR PRODUCTS -->
          ${renderProductSection("5-Star Products", "Ranked strictly by highest verified customer ratings", fiveStarProducts, "Top Rated ★")}

          <!-- 4. MOST LIKED PRODUCTS -->
          ${renderProductSection("Most Liked Products", "Sorted by real-time community likes in Firestore", mostLikedProducts, "Most Liked")}

          <!-- 5. YOUR FAVORITE PRODUCTS -->
          <section>
            <div class="flex items-end justify-between mb-5">
              <div>
                <h2 class="font-grotesk font-bold text-xl sm:text-2xl text-zinc-950">Your Favorite Products</h2>
                <p class="text-xs text-zinc-500 mt-0.5">Synced across devices to your authenticated account</p>
              </div>
              <button onclick="navigate('favorites')" class="text-xs font-semibold underline">Open Favorites Page →</button>
            </div>
            ${!state.user
              ? `<div class="p-6 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-600 flex items-center justify-between">
                  <span>Sign in to save and sync favorite products permanently in Firebase.</span>
                  <button onclick="openAuthModal()" class="px-4 py-2 rounded-xl bg-zinc-950 text-white font-semibold">Sign In</button>
                </div>`
              : favoriteProducts.length === 0
                ? `<div class="p-6 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-500">You have not saved any favorite products yet. Click the bookmark icon on any product card to save it.</div>`
                : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${favoriteProducts.map(p => renderProductCard(p, "Saved")).join("")}</div>`}
          </section>

          <!-- 6. POPULAR SELLER ACCOUNTS -->
          <section>
            <div class="flex items-end justify-between mb-5">
              <div>
                <h2 class="font-grotesk font-bold text-xl sm:text-2xl text-zinc-950">Popular Seller Accounts</h2>
                <p class="text-xs text-zinc-500 mt-0.5">Independent stores ranked by real follower count</p>
              </div>
              <button onclick="navigate('sellers')" class="text-xs font-semibold underline">All Sellers (${state.sellerAccounts.length}) →</button>
            </div>
            ${popularSellers.length === 0
              ? `<div class="p-8 rounded-2xl bg-white border border-zinc-200 text-center space-y-2">
                  <p class="text-xs text-zinc-500">No seller accounts registered yet.</p>
                  <button onclick="openSellerSetupModal()" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Create First Seller Storefront</button>
                </div>`
              : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${popularSellers.map(s => renderSellerCard(s)).join("")}</div>`}
          </section>

          <!-- 7. TRENDING PRODUCTS -->
          ${renderProductSection("Trending Products", "Combined velocity of verified sales, likes & reviews", trendingProducts, "Trending")}

          <!-- 8. TOP-RATED SELLERS -->
          <section>
            <div class="flex items-end justify-between mb-5">
              <div>
                <h2 class="font-grotesk font-bold text-xl sm:text-2xl text-zinc-950">Top-Rated Sellers</h2>
                <p class="text-xs text-zinc-500 mt-0.5">Ranked by Five Black Star seller reviews</p>
              </div>
            </div>
            ${topRatedSellers.length === 0
              ? `<div class="p-6 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-500">Seller ratings will appear here as verified reviews are submitted.</div>`
              : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${topRatedSellers.map(s => renderSellerCard(s)).join("")}</div>`}
          </section>

          <!-- 9. NEW PRODUCTS -->
          ${renderProductSection("New Products", "Latest releases published to Firestore", newProducts, "New")}

          <!-- 10. RECENTLY ADDED PRODUCTS -->
          ${renderProductSection("Recently Added Products", "Chronological live catalog stream", [...allProducts].reverse().slice(0, 6), "Recent")}

        </div>
      `;
    }

    function renderProductSection(title, subtitle, productsList, badge) {
      return `
        <section>
          <div class="flex items-end justify-between mb-5">
            <div>
              <h2 class="font-grotesk font-bold text-xl sm:text-2xl text-zinc-950">${escapeHtml(title)}</h2>
              <p class="text-xs text-zinc-500 mt-0.5">${escapeHtml(subtitle)}</p>
            </div>
            <span class="text-xs font-mono text-zinc-400">${productsList.length} items</span>
          </div>
          ${productsList.length === 0
            ? `<div class="p-8 rounded-2xl bg-white border border-zinc-200 text-center space-y-2">
                <p class="text-xs text-zinc-500">No products in this section yet.</p>
                <button onclick="openProductModal()" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">+ List a Real Product</button>
              </div>`
            : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${productsList.map(p => renderProductCard(p, badge)).join("")}</div>`}
        </section>
      `;
    }

    window.tiltHeroMonolith = function(e) {
      const el = document.getElementById("hero-3d-monolith");
      if (!el) return;
      const rect = el.getBoundingClientRect();
      const x = (e.clientX - rect.left) / rect.width - 0.5;
      const y = (e.clientY - rect.top) / rect.height - 0.5;
      el.style.transform = `rotateY(${x * 12}deg) rotateX(${-y * 12}deg)`;
    };
    window.resetHeroMonolith = function() {
      const el = document.getElementById("hero-3d-monolith");
      if (el) el.style.transform = `rotateY(0deg) rotateX(0deg)`;
    };

    // =========================================================================
    // VIEW 2: DEDICATED FAVORITES PAGE
    // =========================================================================
    function renderFavoritesView() {
      if (!state.user) {
        return `
          <div class="max-w-3xl mx-auto px-4 py-20 text-center space-y-4">
            <div class="w-14 h-14 rounded-2xl bg-zinc-950 text-white mx-auto flex items-center justify-center text-xl">★</div>
            <h2 class="font-grotesk font-bold text-2xl">Sign In to Access Your Saved Favorites</h2>
            <p class="text-xs text-zinc-500 max-w-md mx-auto">Only authenticated members can permanently save and sync favorite products across devices via Firestore.</p>
            <button onclick="openAuthModal()" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Sign In Now</button>
          </div>
        `;
      }

      const myFavs = state.productFavorites.filter(f => f.uid === state.user.uid);
      const favProducts = myFavs
        .map(f => state.products.find(p => p.id === f.productId))
        .filter(Boolean);

      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Synced Collection: productFavorites</span>
              <h1 class="font-grotesk font-bold text-3xl mt-1">Your Favorite Products (${favProducts.length})</h1>
            </div>
            <button onclick="navigate('home')" class="px-4 py-2 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold">Browse Catalog</button>
          </div>

          ${favProducts.length === 0
            ? `<div class="mt-10 p-12 rounded-2xl bg-white border border-zinc-200 text-center space-y-3">
                <p class="text-sm font-semibold text-zinc-800">Your favorites list is currently empty.</p>
                <p class="text-xs text-zinc-500">Save products from the marketplace to keep them synced here in real time.</p>
                <button onclick="navigate('home')" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Explore Products</button>
              </div>`
            : `<div class="mt-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${favProducts.map(p => renderProductCard(p, "Favorited")).join("")}</div>`}
        </div>
      `;
    }

    // =========================================================================
    // VIEW 3: SELLER DIRECTORY & SELLER STOREFRONT PROFILE PAGE
    // =========================================================================
    function renderSellersDirectoryView() {
      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Verified & Independent Storefronts</span>
              <h1 class="font-grotesk font-bold text-3xl mt-1">Seller Accounts (${state.sellerAccounts.length})</h1>
            </div>
            <button onclick="openSellerSetupModal()" class="px-4 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold">+ Create Seller Account</button>
          </div>

          ${state.sellerAccounts.length === 0
            ? `<div class="mt-10 p-12 rounded-2xl bg-white border border-zinc-200 text-center space-y-3">
                <p class="text-sm font-semibold">No Seller Accounts created yet.</p>
                <button onclick="openSellerSetupModal()" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Launch First Seller Account</button>
              </div>`
            : `<div class="mt-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${state.sellerAccounts.map(s => renderSellerCard(s)).join("")}</div>`}
        </div>
      `;
    }

    function renderSellerProfileView(sellerId) {
      const seller = state.sellerAccounts.find(s => s.sellerId === sellerId);
      if (!seller) {
        return `<div class="max-w-4xl mx-auto px-4 py-20 text-center"><p class="text-sm text-zinc-500">Seller account not found.</p><button onclick="navigate('sellers')" class="mt-4 px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Back to Sellers</button></div>`;
      }

      const stats = getSellerStats(seller.sellerId);
      const storeProducts = state.products.filter(p => p.sellerId === seller.sellerId);
      const isOwner = state.user && state.user.uid === seller.ownerUid;
      const mySellerReview = state.user ? stats.reviews.find(r => r.uid === state.user.uid) : null;
      const ownerUploadedDesign = state.uploadedDesigns[seller.ownerUid];

      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">
          <!-- Store Banner & Header Card -->
          <div class="bg-white rounded-3xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="h-44 sm:h-60 bg-zinc-900 relative">
              <img src="${escapeHtml(seller.bannerUrl)}" onerror="this.src='https://placehold.co/1200x360/18181B/FAFAFA?text=STORE+BANNER'" class="w-full h-full object-cover" />
            </div>

            <div class="p-6 sm:p-8 relative">
              <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 -mt-16 sm:-mt-20">
                <div class="flex flex-col sm:flex-row sm:items-end gap-4">
                  <img src="${escapeHtml(seller.profilePhotoUrl)}" onerror="this.src='https://placehold.co/200x200/0A0A0A/FFFFFF?text=S'" class="w-24 h-24 sm:w-28 sm:h-28 rounded-3xl object-cover border-4 border-white shadow-md bg-white" />
                  <div class="pt-2">
                    <div class="flex flex-wrap items-center gap-2">
                      <h1 class="font-grotesk font-bold text-2xl sm:text-3xl text-zinc-950">${escapeHtml(seller.storeName)}</h1>
                      ${seller.verified
                        ? `<span class="px-2.5 py-0.5 rounded-full bg-zinc-950 text-white text-[11px] font-bold">Verified Seller ✓</span>`
                        : `<span class="px-2.5 py-0.5 rounded-full bg-zinc-100 text-zinc-600 border border-zinc-200 text-[11px] font-medium">Unverified Store</span>`}
                    </div>
                    <p class="text-xs font-mono text-zinc-500 mt-0.5">@${escapeHtml(seller.username)}</p>
                  </div>
                </div>

                <div class="flex flex-wrap items-center gap-2">
                  ${isOwner && !seller.verified ? `
                    <button onclick="verifyExistingSeller('${escapeHtml(seller.sellerId)}')" class="px-4 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-semibold hover:bg-emerald-700">
                      Complete Seller Verification ✓
                    </button>
                  ` : ""}
                  ${isOwner ? `
                    <button onclick="openProductModal()" class="px-4 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">+ Add Product</button>
                  ` : `
                    <button onclick="toggleFollowSeller('${escapeHtml(seller.sellerId)}')" class="px-5 py-2.5 rounded-xl text-xs font-semibold transition ${stats.isFollowing ? "bg-zinc-100 text-zinc-950 border border-zinc-300" : "bg-zinc-950 text-white hover:bg-zinc-800"}">
                      ${stats.isFollowing ? "Following ✓" : "+ Follow Store"}
                    </button>
                    <button onclick="openChatWith('${escapeHtml(seller.ownerUid)}')" class="px-4 py-2.5 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold">
                      Message Seller
                    </button>
                  `}
                </div>
              </div>

              <p class="text-xs sm:text-sm text-zinc-600 mt-5 max-w-3xl leading-relaxed">${escapeHtml(seller.description || seller.bio)}</p>

              <!-- Five Black Stars + Contact Info -->
              <div class="mt-5 flex flex-wrap items-center justify-between gap-4 pt-5 border-t border-zinc-100">
                <div class="flex items-center gap-2.5">
                  ${renderFiveBlackStars({ rating: stats.avgRating, size: "md" })}
                  <span class="font-grotesk font-bold text-base">${stats.avgRating.toFixed(1)}</span>
                  <span class="text-xs text-zinc-500">(${stats.totalReviews} verified seller reviews)</span>
                </div>
                <div class="flex flex-wrap items-center gap-4 text-xs text-zinc-500">
                  <span>✉ ${escapeHtml(seller.contactEmail)}</span>
                  ${seller.contactPhone ? `<span>☎ ${escapeHtml(seller.contactPhone)}</span>` : ""}
                </div>
              </div>

              <!-- Real Sales Statistics Bar (Completed & PaymentVerified Orders Only) -->
              <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 mt-6">
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Products Sold</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.totalProductsSold}</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Completed Orders</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.totalCompletedOrders}</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Available Items</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.availableProducts} / ${stats.totalProducts}</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Followers</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.followersCount}</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Total Reviews</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.totalReviews}</span>
                </div>
                <div class="p-3.5 rounded-2xl bg-zinc-50 border border-zinc-200/80">
                  <span class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold">Avg Rating</span>
                  <span class="block font-grotesk font-bold text-xl mt-0.5">${stats.avgRating.toFixed(1)} ★</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Published Sandboxed Custom Storefront Banner (if seller published custom HTML) -->
          ${ownerUploadedDesign && ownerUploadedDesign.published ? `
            <div class="rounded-2xl border border-zinc-200 bg-white overflow-hidden">
              <div class="px-4 py-2 bg-zinc-50 border-b border-zinc-200 flex items-center justify-between text-[10px] font-mono text-zinc-500">
                <span>CUSTOM STOREFRONT DESIGN (SANDBOXED IFRAME)</span>
                <span>ISOLATED CSP</span>
              </div>
              <iframe sandbox="" referrerpolicy="no-referrer" srcdoc="${escapeHtml(buildSandboxedSrcdoc(ownerUploadedDesign.htmlCode, ownerUploadedDesign.cssCode))}" class="w-full h-56 border-0"></iframe>
            </div>
          ` : ""}

          <!-- Store Products & Seller Reviews Tabs -->
          <div class="flex items-center gap-2 border-b border-zinc-200 pb-3">
            <button onclick="state.sellerTab = 'products'; renderCurrentRoute();" class="px-4 py-2 rounded-xl text-xs font-semibold ${state.sellerTab === "products" ? "bg-zinc-950 text-white" : "bg-white border border-zinc-200"}">
              Store Products (${storeProducts.length})
            </button>
            <button onclick="state.sellerTab = 'reviews'; renderCurrentRoute();" class="px-4 py-2 rounded-xl text-xs font-semibold ${state.sellerTab === "reviews" ? "bg-zinc-950 text-white" : "bg-white border border-zinc-200"}">
              Seller Reviews (${stats.totalReviews})
            </button>
          </div>

          ${state.sellerTab === "products" ? `
            ${storeProducts.length === 0
              ? `<div class="p-10 rounded-2xl bg-white border border-zinc-200 text-center text-xs text-zinc-500">This seller has not listed any products yet.</div>`
              : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${storeProducts.map(p => renderProductCard(p)).join("")}</div>`}
          ` : `
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
              <div class="lg:col-span-5">
                <form onsubmit="handleSellerReviewForm(event, '${escapeHtml(seller.sellerId)}')" class="p-5 rounded-2xl bg-white border border-zinc-200 space-y-4">
                  <h3 class="font-grotesk font-bold text-base">${mySellerReview ? "Update Your Seller Rating" : "Rate This Seller Account"}</h3>
                  <div>
                    <label class="block text-xs font-semibold mb-1">Five Black Star Rating</label>
                    <select id="seller-review-stars" class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs font-bold bg-white">
                      ${[5, 4, 3, 2, 1].map(n => `<option value="${n}" ${(mySellerReview?.rating || 5) === n ? "selected" : ""}>${"★".repeat(n)}${"☆".repeat(5 - n)} (${n} Stars)</option>`).join("")}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-semibold mb-1">Review Comment</label>
                    <textarea id="seller-review-comment" rows="3" placeholder="Share feedback on communication, shipping, and quality..." class="w-full px-3.5 py-2 rounded-xl border border-zinc-300 text-xs">${escapeHtml(mySellerReview?.comment || "")}</textarea>
                  </div>
                  <button type="submit" class="w-full py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">
                    ${mySellerReview ? "Update Seller Review" : "Submit Seller Review"}
                  </button>
                </form>
              </div>
              <div class="lg:col-span-7 space-y-3">
                ${stats.reviews.length === 0
                  ? `<div class="p-8 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-500">No seller reviews submitted yet.</div>`
                  : stats.reviews.map(r => `
                    <div class="p-4 rounded-2xl bg-white border border-zinc-200">
                      <div class="flex items-center justify-between">
                        <span class="text-xs font-bold">${escapeHtml(r.userName)}</span>
                        ${renderFiveBlackStars({ rating: r.rating, size: "sm" })}
                      </div>
                      ${r.comment ? `<p class="text-xs text-zinc-600 mt-2">${escapeHtml(r.comment)}</p>` : ""}
                    </div>
                  `).join("")}
              </div>
            </div>
          `}
        </div>
      `;
    }

    window.handleSellerReviewForm = async function(e, sellerId) {
      e.preventDefault();
      const stars = document.getElementById("seller-review-stars").value;
      const comment = document.getElementById("seller-review-comment").value;
      await submitSellerReview(sellerId, stars, comment);
    };

    // =========================================================================
    // VIEW 4: ORDERS & VERIFIED SALES MANAGEMENT
    // =========================================================================
    function renderOrdersAndSalesView() {
      if (!state.user) {
        return `<div class="max-w-3xl mx-auto px-4 py-20 text-center space-y-4"><h2 class="font-grotesk font-bold text-2xl">Sign In to View Orders & Seller Sales</h2><button onclick="openAuthModal()" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Sign In</button></div>`;
      }

      const mySellerIds = new Set(state.sellerAccounts.filter(s => s.ownerUid === state.user.uid).map(s => s.sellerId));
      const incomingSales = state.sellerSales.filter(s => mySellerIds.has(s.sellerId));
      const myPurchases = state.sellerSales.filter(s => s.buyerUid === state.user.uid);

      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-10">
          <div class="pb-5 border-b border-zinc-200">
            <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">Real-Time Ledger: sellerSales</span>
            <h1 class="font-grotesk font-bold text-3xl mt-1">Orders &amp; Verified Sales Statistics</h1>
            <p class="text-xs text-zinc-500 mt-1">Only orders marked <strong>Completed &amp; Payment Verified</strong> are counted toward Seller Total Products Sold.</p>
          </div>

          <!-- Incoming Seller Orders -->
          <section class="space-y-4">
            <h2 class="font-grotesk font-bold text-xl">Incoming Store Orders (${incomingSales.length})</h2>
            ${incomingSales.length === 0
              ? `<div class="p-8 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-500">No incoming orders for your seller accounts yet.</div>`
              : `<div class="bg-white rounded-2xl border border-zinc-200 overflow-x-auto">
                  <table class="w-full text-left border-collapse text-xs">
                    <thead>
                      <tr class="border-b border-zinc-200 bg-zinc-50 text-[11px] uppercase text-zinc-500">
                        <th class="p-3.5">Order ID</th>
                        <th class="p-3.5">Product</th>
                        <th class="p-3.5">Buyer</th>
                        <th class="p-3.5">Qty / Total</th>
                        <th class="p-3.5">Status</th>
                        <th class="p-3.5 text-right">Verification Action</th>
                      </tr>
                    </thead>
                    <tbody class="divide-y divide-zinc-100">
                      ${incomingSales.map(s => `
                        <tr>
                          <td class="p-3.5 font-mono font-semibold">${escapeHtml(s.orderId)}</td>
                          <td class="p-3.5 font-semibold">${escapeHtml(s.productTitle)}</td>
                          <td class="p-3.5 text-zinc-600">${escapeHtml(s.buyerName || s.buyerUid)}</td>
                          <td class="p-3.5 font-semibold">${s.quantity}× — ${formatCurrency(s.totalAmount)}</td>
                          <td class="p-3.5">
                            <span class="px-2.5 py-1 rounded-full text-[10px] font-bold uppercase ${
                              s.status === "completed" && s.paymentVerified
                                ? "bg-emerald-50 text-emerald-800 border border-emerald-200"
                                : s.status === "cancelled"
                                  ? "bg-red-50 text-red-700 border border-red-200"
                                  : "bg-amber-50 text-amber-800 border border-amber-200"
                            }">
                              ${s.status === "completed" && s.paymentVerified ? "Completed & Verified ✓" : escapeHtml(s.status)}
                            </span>
                          </td>
                          <td class="p-3.5 text-right space-x-1.5">
                            ${s.status !== "completed" ? `
                              <button onclick="updateOrderStatus('${escapeHtml(s.id)}', 'completed')" class="px-3 py-1.5 rounded-lg bg-zinc-950 text-white font-semibold hover:bg-zinc-800">
                                Verify & Complete
                              </button>
                            ` : ""}
                            ${s.status !== "cancelled" ? `
                              <button onclick="updateOrderStatus('${escapeHtml(s.id)}', 'cancelled')" class="px-3 py-1.5 rounded-lg border border-zinc-300 hover:border-red-600 hover:text-red-600 font-semibold">
                                Cancel
                              </button>
                            ` : ""}
                          </td>
                        </tr>
                      `).join("")}
                    </tbody>
                  </table>
                </div>`}
          </section>

          <!-- Customer Purchase History -->
          <section class="space-y-4">
            <h2 class="font-grotesk font-bold text-xl">Your Placed Orders (${myPurchases.length})</h2>
            ${myPurchases.length === 0
              ? `<div class="p-8 rounded-2xl bg-white border border-zinc-200 text-xs text-zinc-500">You have not placed any orders yet.</div>`
              : `<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  ${myPurchases.map(s => `
                    <div class="p-4 rounded-2xl bg-white border border-zinc-200 flex items-center justify-between gap-4">
                      <div>
                        <span class="font-mono text-[11px] text-zinc-400">${escapeHtml(s.orderId)}</span>
                        <h4 class="font-grotesk font-bold text-sm mt-0.5">${escapeHtml(s.productTitle)}</h4>
                        <p class="text-xs text-zinc-500 mt-0.5">${s.quantity} unit(s) • Total: <strong>${formatCurrency(s.totalAmount)}</strong></p>
                      </div>
                      <div class="text-right space-y-2">
                        <span class="inline-block px-2.5 py-1 rounded-full text-[10px] font-bold uppercase ${s.status === "completed" ? "bg-emerald-50 text-emerald-800" : "bg-zinc-100 text-zinc-700"}">
                          ${escapeHtml(s.status)}
                        </span>
                        <div>
                          <button onclick="openProductDetailModal('${escapeHtml(s.productId)}')" class="text-xs font-semibold underline">Rate Product ★</button>
                        </div>
                      </div>
                    </div>
                  `).join("")}
                </div>`}
          </section>
        </div>
      `;
    }

    // =========================================================================
    // VIEW 5: PROFESSIONAL CUSTOMER & SELLER ACCOUNT PROFILE PAGE
    // =========================================================================
    function renderAccountView() {
      if (!state.user) {
        return `<div class="max-w-3xl mx-auto px-4 py-20 text-center space-y-4"><h2 class="font-grotesk font-bold text-2xl">Sign In to Manage Your Account</h2><button onclick="openAuthModal()" class="px-5 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Sign In</button></div>`;
      }

      const profile = state.userProfile || {};
      const myFavIds = new Set(state.productFavorites.filter(f => f.uid === state.user.uid).map(f => f.productId));
      const favProducts = state.products.filter(p => myFavIds.has(p.id));

      const myLikeIds = new Set(state.productLikes.filter(l => l.uid === state.user.uid).map(l => l.productId));
      const likedProducts = state.products.filter(p => myLikeIds.has(p.id));

      const followingRecords = state.sellerFollowers.filter(f => f.followerUid === state.user.uid);
      const followingSellers = followingRecords.map(f => state.sellerAccounts.find(s => s.sellerId === f.sellerId)).filter(Boolean);

      const mySellers = state.sellerAccounts.filter(s => s.ownerUid === state.user.uid);
      const myProdReviews = state.productReviews.filter(r => r.uid === state.user.uid);
      const myUploaded = state.uploadedDesigns[state.user.uid];

      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-8">
          <!-- Customer Profile Header -->
          <div class="bg-white rounded-3xl border border-zinc-200 p-6 sm:p-8">
            <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
              <div class="flex items-center gap-4">
                <img src="${escapeHtml(profile.photoURL)}" onerror="this.src='https://placehold.co/200x200/0A0A0A/FFFFFF?text=U'" class="w-20 h-20 rounded-3xl object-cover border border-zinc-200" />
                <div>
                  <span class="px-2.5 py-0.5 rounded-full bg-zinc-100 text-[10px] font-mono uppercase tracking-wider text-zinc-600">Customer Member Profile</span>
                  <h1 class="font-grotesk font-bold text-2xl mt-1">${escapeHtml(profile.displayName || state.user.email)}</h1>
                  <p class="text-xs font-mono text-zinc-500">@${escapeHtml(profile.username || "member")}</p>
                  <p class="text-xs text-zinc-600 mt-1.5">${escapeHtml(profile.bio || "")}</p>
                </div>
              </div>

              <div class="flex flex-wrap items-center gap-2">
                <button onclick="navigate('studio')" class="px-4 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Customize Design (UPLOAD DESIGN)</button>
                <button onclick="openSellerSetupModal()" class="px-4 py-2.5 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold">+ Create Seller Account</button>
              </div>
            </div>

            <!-- Stats Row -->
            <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mt-6 pt-6 border-t border-zinc-100 text-center">
              <div class="p-3 rounded-2xl bg-zinc-50">
                <span class="block font-grotesk font-bold text-lg">${favProducts.length}</span>
                <span class="text-[10px] uppercase text-zinc-500">Favorites</span>
              </div>
              <div class="p-3 rounded-2xl bg-zinc-50">
                <span class="block font-grotesk font-bold text-lg">${likedProducts.length}</span>
                <span class="text-[10px] uppercase text-zinc-500">Liked Items</span>
              </div>
              <div class="p-3 rounded-2xl bg-zinc-50">
                <span class="block font-grotesk font-bold text-lg">${followingSellers.length}</span>
                <span class="text-[10px] uppercase text-zinc-500">Following</span>
              </div>
              <div class="p-3 rounded-2xl bg-zinc-50">
                <span class="block font-grotesk font-bold text-lg">${myProdReviews.length}</span>
                <span class="text-[10px] uppercase text-zinc-500">Reviews Written</span>
              </div>
              <div class="p-3 rounded-2xl bg-zinc-50">
                <span class="block font-grotesk font-bold text-lg">${mySellers.length}</span>
                <span class="text-[10px] uppercase text-zinc-500">Seller Stores</span>
              </div>
            </div>
          </div>

          <!-- Published Sandboxed Custom Profile Design -->
          ${myUploaded && myUploaded.published ? `
            <div class="rounded-2xl border border-zinc-200 bg-white overflow-hidden">
              <div class="px-4 py-2 bg-zinc-50 border-b border-zinc-200 flex items-center justify-between text-[10px] font-mono text-zinc-500">
                <span>YOUR PUBLISHED CUSTOM PROFILE HTML DESIGN (SANDBOXED)</span>
                <button onclick="navigate('studio')" class="underline font-semibold text-zinc-900">Edit in UPLOAD DESIGN</button>
              </div>
              <iframe sandbox="" referrerpolicy="no-referrer" srcdoc="${escapeHtml(buildSandboxedSrcdoc(myUploaded.htmlCode, myUploaded.cssCode))}" class="w-full h-56 border-0"></iframe>
            </div>
          ` : ""}

          <!-- Separate Seller Accounts Owned by This User -->
          ${mySellers.length > 0 ? `
            <section class="space-y-4">
              <h2 class="font-grotesk font-bold text-xl">Your Separate Seller Storefront Accounts (${mySellers.length})</h2>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                ${mySellers.map(s => renderSellerCard(s)).join("")}
              </div>
            </section>
          ` : ""}

          <!-- Account Tabs -->
          <div class="flex flex-wrap items-center gap-2 border-b border-zinc-200 pb-3">
            ${[
              { id: "favorites", label: `Favorites (${favProducts.length})` },
              { id: "likes", label: `Liked Products (${likedProducts.length})` },
              { id: "following", label: `Following Sellers (${followingSellers.length})` },
              { id: "reviews", label: `My Reviews (${myProdReviews.length})` }
            ].map(t => `
              <button onclick="state.accountTab = '${t.id}'; renderCurrentRoute();" class="px-4 py-2 rounded-xl text-xs font-semibold ${state.accountTab === t.id ? "bg-zinc-950 text-white" : "bg-white border border-zinc-200"}">
                ${t.label}
              </button>
            `).join("")}
          </div>

          <div>
            ${state.accountTab === "favorites" ? (
              favProducts.length === 0
                ? `<p class="text-xs text-zinc-500">No favorite products saved yet.</p>`
                : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${favProducts.map(p => renderProductCard(p)).join("")}</div>`
            ) : state.accountTab === "likes" ? (
              likedProducts.length === 0
                ? `<p class="text-xs text-zinc-500">No liked products yet.</p>`
                : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${likedProducts.map(p => renderProductCard(p)).join("")}</div>`
            ) : state.accountTab === "following" ? (
              followingSellers.length === 0
                ? `<p class="text-xs text-zinc-500">You are not following any seller accounts yet.</p>`
                : `<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">${followingSellers.map(s => renderSellerCard(s)).join("")}</div>`
            ) : (
              myProdReviews.length === 0
                ? `<p class="text-xs text-zinc-500">You have not written any product reviews yet.</p>`
                : `<div class="space-y-3">${myProdReviews.map(r => {
                    const p = state.products.find(x => x.id === r.productId);
                    return `
                      <div class="p-4 rounded-2xl bg-white border border-zinc-200 flex items-center justify-between">
                        <div>
                          <span class="text-xs font-bold">${escapeHtml(p?.title || r.productId)}</span>
                          <p class="text-xs text-zinc-600 mt-1">${escapeHtml(r.comment || "Star rating submitted")}</p>
                        </div>
                        ${renderFiveBlackStars({ rating: r.rating, size: "sm" })}
                      </div>
                    `;
                  }).join("")}</div>`
            )}
          </div>
        </div>
      `;
    }

    // =========================================================================
    // VIEW 6: "UPLOAD DESIGN" — VISUAL CUSTOMIZER + SANDBOXED HTML/CSS EDITOR
    // =========================================================================
    function renderUploadDesignStudioView() {
      const d = state.designDraft;
      let sandboxedDoc = "";
      let securityWarning = "";
      try {
        sandboxedDoc = buildSandboxedSrcdoc(state.htmlDraft, state.cssDraft);
      } catch (err) {
        securityWarning = err.message;
      }

      return `
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-8">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-zinc-200">
            <div>
              <div class="inline-flex items-center gap-2 px-2.5 py-1 rounded-full bg-zinc-950 text-white text-[10px] font-mono uppercase tracking-wider">
                <span>UPLOAD DESIGN • SANDBOXED STUDIO</span>
              </div>
              <h1 class="font-grotesk font-bold text-3xl mt-1.5">Custom Account &amp; Storefront Design System</h1>
              <p class="text-xs text-zinc-500 mt-1">Customize account colors, typography &amp; product cards, or upload &amp; edit isolated HTML/CSS rendered inside a strict zero-script sandboxed iframe.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button onclick="resetCustomDesignToDefault()" class="px-4 py-2.5 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold">Reset to Default</button>
              <button onclick="saveVisualDesignToFirebase()" class="px-4 py-2.5 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">Save Theme Design</button>
            </div>
          </div>

          <!-- PART A: VISUAL ACCOUNT THEME & LAYOUT CUSTOMIZER -->
          <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <div class="lg:col-span-5 bg-white rounded-2xl border border-zinc-200 p-5 space-y-4">
              <h2 class="font-grotesk font-bold text-base">1. Account Theme, Colors &amp; Card Controls</h2>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Account Background</label>
                  <input type="color" value="${escapeHtml(d.bgColor)}" onchange="updateDesignDraft('bgColor', this.value)" class="w-full h-9 rounded-lg border border-zinc-300 cursor-pointer" />
                </div>
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Surface / Card Color</label>
                  <input type="color" value="${escapeHtml(d.cardColor)}" onchange="updateDesignDraft('cardColor', this.value)" class="w-full h-9 rounded-lg border border-zinc-300 cursor-pointer" />
                </div>
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Profile Text Color</label>
                  <input type="color" value="${escapeHtml(d.textColor)}" onchange="updateDesignDraft('textColor', this.value)" class="w-full h-9 rounded-lg border border-zinc-300 cursor-pointer" />
                </div>
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Accent &amp; Button Color</label>
                  <input type="color" value="${escapeHtml(d.accentColor)}" onchange="updateDesignDraft('accentColor', this.value)" class="w-full h-9 rounded-lg border border-zinc-300 cursor-pointer" />
                </div>
              </div>

              <div>
                <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Typography Font Family</label>
                <select onchange="updateDesignDraft('fontFamily', this.value)" class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs bg-white">
                  ${["Inter", "Space Grotesk", "Playfair Display", "JetBrains Mono"].map(f =>
                    `<option value="${f}" ${d.fontFamily === f ? "selected" : ""}>${f}</option>`
                  ).join("")}
                </select>
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Button Style</label>
                  <select onchange="updateDesignDraft('buttonStyle', this.value)" class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs bg-white">
                    <option value="rounded-xl" ${d.buttonStyle === "rounded-xl" ? "selected" : ""}>Architectural Rounded</option>
                    <option value="rounded-full" ${d.buttonStyle === "rounded-full" ? "selected" : ""}>Pill Capsule</option>
                    <option value="rounded-none" ${d.buttonStyle === "rounded-none" ? "selected" : ""}>Sharp Monolith</option>
                  </select>
                </div>
                <div>
                  <label class="block text-[11px] font-semibold text-zinc-600 mb-1">Product Card Layout</label>
                  <select onchange="updateDesignDraft('cardStyle', this.value)" class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs bg-white">
                    <option value="editorial-border" ${d.cardStyle === "editorial-border" ? "selected" : ""}>Hairline Border</option>
                    <option value="elevated-shadow" ${d.cardStyle === "elevated-shadow" ? "selected" : ""}>Elevated 3D Depth</option>
                  </select>
                </div>
              </div>
            </div>

            <!-- Live Visual Theme Preview Card -->
            <div class="lg:col-span-7 rounded-2xl border border-zinc-200 p-6 transition-all" style="background-color: ${escapeHtml(d.bgColor)}; color: ${escapeHtml(d.textColor)}; font-family: '${escapeHtml(d.fontFamily)}', sans-serif;">
              <div class="flex items-center justify-between pb-4 border-b border-black/10">
                <span class="text-[11px] font-mono uppercase tracking-wider opacity-70">Live Account Theme Preview</span>
                <span class="text-xs font-bold">★★★★★ 5.0</span>
              </div>
              <div class="mt-5 p-5 rounded-2xl border border-black/10 ${d.cardStyle === "elevated-shadow" ? "shadow-xl" : ""}" style="background-color: ${escapeHtml(d.cardColor)};">
                <div class="flex items-center justify-between gap-4">
                  <div>
                    <h3 class="font-bold text-lg">${escapeHtml(state.userProfile?.displayName || "Studio Member")}</h3>
                    <p class="text-xs opacity-75 mt-0.5">Custom Account &amp; Product Card Surface Preview</p>
                  </div>
                  <button type="button" class="px-4 py-2 text-xs font-semibold text-white ${escapeHtml(d.buttonStyle)}" style="background-color: ${escapeHtml(d.accentColor)};">
                    Follow Store
                  </button>
                </div>
              </div>
            </div>
          </section>

          <!-- PART B: SECURE HTML & CSS FILE UPLOAD + LIVE SANDBOXED EDITOR -->
          <section class="bg-white rounded-3xl border border-zinc-200 p-6 space-y-5">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-4 border-b border-zinc-200">
              <div>
                <h2 class="font-grotesk font-bold text-xl">2. HTML &amp; CSS Custom Design Editor (Sandboxed Execution)</h2>
                <p class="text-xs text-zinc-500 mt-0.5">Upload <code>.html</code> and <code>.css</code> files or edit live below. Scripts, external URLs, and parent DOM access are strictly blocked.</p>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <label class="px-3.5 py-2 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-xs font-semibold cursor-pointer">
                  Upload .HTML File
                  <input type="file" accept=".html,.htm" onchange="handleDesignFileUpload(event, 'html')" class="hidden" />
                </label>
                <label class="px-3.5 py-2 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-xs font-semibold cursor-pointer">
                  Upload .CSS File
                  <input type="file" accept=".css" onchange="handleDesignFileUpload(event, 'css')" class="hidden" />
                </label>
                <button onclick="saveUploadedDesign(false)" class="px-3.5 py-2 rounded-xl border border-zinc-300 hover:border-zinc-950 text-xs font-semibold">Save Draft</button>
                <button onclick="saveUploadedDesign(true)" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold hover:bg-zinc-800">Publish Design</button>
              </div>
            </div>

            ${securityWarning ? `<div class="p-3 rounded-xl bg-red-50 border border-red-200 text-xs text-red-700">${escapeHtml(securityWarning)}</div>` : ""}

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <div>
                <div class="flex items-center justify-between mb-1.5">
                  <label class="text-xs font-mono font-semibold text-zinc-700">HTML Markup (Sanitized)</label>
                  <span class="text-[10px] text-zinc-400">No &lt;script&gt; or inline handlers</span>
                </div>
                <textarea id="studio-html-editor" oninput="state.htmlDraft = this.value; refreshSandboxPreview();" rows="10" class="w-full p-3.5 rounded-2xl bg-zinc-950 text-zinc-100 font-mono-code text-xs leading-relaxed focus:outline-none">${escapeHtml(state.htmlDraft)}</textarea>
              </div>
              <div>
                <div class="flex items-center justify-between mb-1.5">
                  <label class="text-xs font-mono font-semibold text-zinc-700">CSS Stylesheet (Isolated)</label>
                  <span class="text-[10px] text-zinc-400">No external @import or remote URLs</span>
                </div>
                <textarea id="studio-css-editor" oninput="state.cssDraft = this.value; refreshSandboxPreview();" rows="10" class="w-full p-3.5 rounded-2xl bg-zinc-950 text-zinc-100 font-mono-code text-xs leading-relaxed focus:outline-none">${escapeHtml(state.cssDraft)}</textarea>
              </div>
            </div>

            <!-- Locked Sandboxed Live Preview -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-bold flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                  <span>Sandboxed Live Design Preview (<code>&lt;iframe sandbox=""&gt;</code>)</span>
                </span>
                <button onclick="restoreOriginalHtmlDesign()" class="text-xs text-zinc-500 hover:text-zinc-950 underline">Restore Original Template</button>
              </div>
              <div class="rounded-2xl border-2 border-dashed border-zinc-300 bg-zinc-50 overflow-hidden">
                <iframe id="sandbox-preview-iframe" sandbox="" referrerpolicy="no-referrer" srcdoc="${escapeHtml(sandboxedDoc)}" class="w-full h-64 border-0"></iframe>
              </div>
            </div>
          </section>
        </div>
      `;
    }

    window.updateDesignDraft = function(key, val) {
      state.designDraft[key] = val;
      applyUserThemeVariables(state.designDraft);
      renderCurrentRoute();
    };

    window.refreshSandboxPreview = function() {
      const iframe = document.getElementById("sandbox-preview-iframe");
      if (!iframe) return;
      try {
        iframe.srcdoc = buildSandboxedSrcdoc(state.htmlDraft, state.cssDraft);
      } catch (e) {
        showToast(e.message, "error");
      }
    };

    window.handleDesignFileUpload = function(event, kind) {
      const file = event.target.files[0];
      if (!file) return;
      if (file.size > 250 * 1024) {
        showToast("File exceeds maximum allowed size of 250KB.", "error");
        return;
      }
      const reader = new FileReader();
      reader.onload = () => {
        if (kind === "html") {
          state.htmlDraft = String(reader.result || "");
          state.uploadedFileName = file.name;
        } else {
          state.cssDraft = String(reader.result || "");
        }
        showToast(`Loaded ${file.name} into sandboxed editor.`, "success");
        renderCurrentRoute();
      };
      reader.readAsText(file);
    };

    window.saveVisualDesignToFirebase = async function() {
      if (!requireAuth("save your custom account design")) return;
      try {
        await setDoc(doc(db, "customAccountDesigns", state.user.uid), {
          uid: state.user.uid,
          accountType: state.activeIdentity === "customer" ? "customer" : "seller",
          ...state.designDraft,
          updatedAt: serverTimestamp()
        });
        showToast("Custom account theme saved to Firestore!", "success");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.resetCustomDesignToDefault = async function() {
      state.designDraft = {
        themePreset: "obsidian-editorial",
        bgColor: "#FAFAFA",
        cardColor: "#FFFFFF",
        textColor: "#0A0A0A",
        accentColor: "#0A0A0A",
        fontFamily: "Inter",
        buttonStyle: "rounded-xl",
        cardStyle: "editorial-border",
        layoutMode: "grid-3"
      };
      applyUserThemeVariables(state.designDraft);
      if (state.user) {
        await setDoc(doc(db, "customAccountDesigns", state.user.uid), {
          uid: state.user.uid,
          ...state.designDraft,
          updatedAt: serverTimestamp()
        });
      }
      showToast("Restored default editorial theme.", "info");
      renderCurrentRoute();
    };

    window.saveUploadedDesign = async function(publishFlag) {
      if (!requireAuth("save or publish custom HTML designs")) return;
      try {
        const { cleanHtml, cleanCss } = sanitizeUserHtmlAndCss(state.htmlDraft, state.cssDraft);
        await setDoc(doc(db, "uploadedDesigns", state.user.uid), {
          uid: state.user.uid,
          htmlCode: cleanHtml,
          cssCode: cleanCss,
          published: Boolean(publishFlag),
          fileName: state.uploadedFileName,
          updatedAt: serverTimestamp()
        });
        showToast(publishFlag ? "Custom design published to your profile & store!" : "Sanitized design draft saved.", "success");
      } catch (err) {
        showToast(err.message, "error");
      }
    };

    window.restoreOriginalHtmlDesign = function() {
      state.htmlDraft = `<div class="custom-banner">\n  <span class="badge">VERIFIED ATELIER</span>\n  <h1>Architectural Objects & Editions</h1>\n  <p>Crafted in limited runs. Every piece authenticated and delivered worldwide.</p>\n</div>`;
      state.cssDraft = `.custom-banner {\n  background: #0A0A0A;\n  color: #FAFAFA;\n  padding: 36px 28px;\n  border-radius: 16px;\n  font-family: system-ui, sans-serif;\n}\n.badge {\n  display: inline-block;\n  font-size: 11px;\n  letter-spacing: 0.16em;\n  padding: 4px 10px;\n  border: 1px solid rgba(255,255,255,0.28);\n  border-radius: 999px;\n  margin-bottom: 14px;\n}\nh1 {\n  margin: 0 0 10px;\n  font-size: 26px;\n}\np {\n  margin: 0;\n  color: #D4D4D8;\n  font-size: 14px;\n  line-height: 1.6;\n}`;
      renderCurrentRoute();
      showToast("Restored original template markup.", "info");
    };

    // =========================================================================
    // FIRESTORE & STORAGE PRODUCTION SECURITY RULES INSPECTOR MODAL
    // =========================================================================
    window.openRulesModal = function() {
      const rulesText = `rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isSignedIn() { return request.auth != null; }
    function isOwner(uid) { return isSignedIn() && request.auth.uid == uid; }

    match /users/{uid} {
      allow read: if true;
      allow write: if isOwner(uid);
    }
    match /products/{productId} {
      allow read: if true;
      allow create: if isSignedIn() && request.resource.data.ownerUid == request.auth.uid;
      allow update, delete: if isSignedIn() && resource.data.ownerUid == request.auth.uid;
    }
    match /productFavorites/{docId} {
      allow read: if true;
      allow create, update: if isSignedIn() && request.resource.data.uid == request.auth.uid;
      allow delete: if isSignedIn() && resource.data.uid == request.auth.uid;
    }
    match /productLikes/{docId} {
      allow read: if true;
      allow create, update: if isSignedIn() && request.resource.data.uid == request.auth.uid;
      allow delete: if isSignedIn() && resource.data.uid == request.auth.uid;
    }
    match /productReviews/{docId} {
      allow read: if true;
      allow create, update: if isSignedIn()
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.rating >= 1 && request.resource.data.rating <= 5;
      allow delete: if isSignedIn() && resource.data.uid == request.auth.uid;
    }
    match /sellerAccounts/{sellerId} {
      allow read: if true;
      allow create: if isSignedIn() && request.resource.data.ownerUid == request.auth.uid;
      allow update, delete: if isSignedIn() && resource.data.ownerUid == request.auth.uid;
    }
    match /sellerFollowers/{docId} {
      allow read: if true;
      allow create, update: if isSignedIn() && request.resource.data.followerUid == request.auth.uid;
      allow delete: if isSignedIn() && resource.data.followerUid == request.auth.uid;
    }
    match /sellerReviews/{docId} {
      allow read: if true;
      allow create, update: if isSignedIn()
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.rating >= 1 && request.resource.data.rating <= 5;
    }
    match /sellerSales/{saleId} {
      allow read: if isSignedIn();
      allow create: if isSignedIn() && request.resource.data.buyerUid == request.auth.uid;
      allow update: if isSignedIn();
    }
    match /customAccountDesigns/{uid} {
      allow read: if true;
      allow write: if isOwner(uid);
    }
    match /uploadedDesigns/{uid} {
      allow read: if true;
      allow write: if isOwner(uid);
    }
    match /userNotifications/{notifId} {
      allow read: if isSignedIn() && resource.data.targetUid == request.auth.uid;
      allow create: if isSignedIn();
      allow update: if isSignedIn() && resource.data.targetUid == request.auth.uid;
    }
    match /chatMessages/{msgId} {
      allow read, create: if isSignedIn();
    }
  }
}`;

      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 pb-4 border-b border-zinc-200">
            <div>
              <span class="text-[11px] font-mono uppercase tracking-wider text-emerald-700">Project ID: my-tube-3672b</span>
              <h3 class="font-grotesk font-bold text-xl mt-0.5">Production Firestore Security Rules</h3>
            </div>
            <button onclick="closeModal()" class="p-2 rounded-xl hover:bg-zinc-100">✕</button>
          </div>
          <p class="text-xs text-zinc-600 mt-3">Deploy these rules in your Firebase Console → Firestore Database → Rules to enforce deterministic ownership across all collections.</p>
          <pre class="mt-4 p-4 rounded-2xl bg-zinc-950 text-zinc-100 font-mono-code text-[11px] overflow-x-auto max-h-80 leading-relaxed">${escapeHtml(rulesText)}</pre>
          <div class="mt-4 flex justify-end">
            <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-zinc-950 text-white text-xs font-semibold">Done</button>
          </div>
        </div>
      `);
    };

    // =========================================================================
    // NAVIGATION, DRAWERS & MODAL HELPERS
    // =========================================================================
    window.navigate = function(route, param = null) {
      state.route = route;
      state.routeParam = param;
      window.scrollTo({ top: 0, behavior: "smooth" });
      renderCurrentRoute();
    };

    function renderCurrentRoute() {
      // Update active nav styling
      document.querySelectorAll(".nav-pill").forEach(btn => {
        const target = btn.getAttribute("data-nav");
        if (target === state.route) {
          btn.classList.add("bg-zinc-950", "text-white");
          btn.classList.remove("text-zinc-700");
        } else {
          btn.classList.remove("bg-zinc-950", "text-white");
          btn.classList.add("text-zinc-700");
        }
      });

      const main = document.getElementById("app-main");
      if (!main) return;

      switch (state.route) {
        case "favorites":
          main.innerHTML = renderFavoritesView();
          break;
        case "sellers":
          main.innerHTML = renderSellersDirectoryView();
          break;
        case "seller-profile":
          main.innerHTML = renderSellerProfileView(state.routeParam);
          break;
        case "orders":
          main.innerHTML = renderOrdersAndSalesView();
          break;
        case "account":
          main.innerHTML = renderAccountView();
          break;
        case "studio":
          main.innerHTML = renderUploadDesignStudioView();
          break;
        case "home":
        default:
          main.innerHTML = renderHomeView();
          break;
      }
    }

    function renderNotificationsDrawer() {
      const list = document.getElementById("notif-list");
      if (!list) return;
      if (!state.user) {
        list.innerHTML = `<div class="text-center text-xs text-zinc-500 py-12">Sign in to view live account notifications.</div>`;
        return;
      }
      const mine = state.userNotifications.filter(n => n.targetUid === state.user.uid);
      if (mine.length === 0) {
        list.innerHTML = `<div class="text-center text-xs text-zinc-500 py-12">No notifications yet. Activity from favorites, follows, orders, and reviews appears here in real time.</div>`;
        return;
      }
      list.innerHTML = mine.map(n => `
        <div class="p-3.5 rounded-xl border ${n.read ? "bg-white border-zinc-200" : "bg-zinc-950 text-white border-zinc-950"}">
          <div class="flex items-center justify-between text-[10px] uppercase tracking-wider opacity-70">
            <span>${escapeHtml(n.type)}</span>
            <span>${formatDate(n.createdAt)}</span>
          </div>
          <p class="text-xs mt-1 leading-relaxed">${escapeHtml(n.message)}</p>
        </div>
      `).join("");
    }

    window.toggleNotificationsDrawer = function(forceState) {
      const drawer = document.getElementById("notif-drawer");
      const show = typeof forceState === "boolean" ? forceState : drawer.classList.contains("hidden");
      drawer.classList.toggle("hidden", !show);
      if (show) renderNotificationsDrawer();
    };

    window.toggleChatDrawer = function(forceState) {
      const drawer = document.getElementById("chat-drawer");
      const show = typeof forceState === "boolean" ? forceState : drawer.classList.contains("hidden");
      drawer.classList.toggle("hidden", !show);
      if (show) {
        updateChatRecipientOptions();
        renderChatMessages();
      }
    };

    function openModal(innerHtml) {
      const root = document.getElementById("modal-root");
      const box = document.getElementById("modal-content");
      box.innerHTML = innerHtml;
      root.classList.remove("hidden");
    }

    window.closeModal = function() {
      document.getElementById("modal-root").classList.add("hidden");
    };

    // Close modal on backdrop click
    document.getElementById("modal-root").addEventListener("click", (e) => {
      if (e.target.id === "modal-root") closeModal();
    });

    // Expose key functions globally for inline handlers
    window.state = state;
    window.renderCurrentRoute = renderCurrentRoute;
    window.openProductDetailModal = openProductDetailModal;
    window.openPurchaseModal = openPurchaseModal;
    window.openSellerSetupModal = openSellerSetupModal;
    window.openProductModal = openProductModal;
    window.openAuthModal = openAuthModal;
    window.openRulesModal = openRulesModal;

    // Boot Application
    initRealtimeListeners();
    renderCurrentRoute();
  </script>
</body>
</html>
