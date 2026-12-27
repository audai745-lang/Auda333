<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>عطارتي · كتالوج بهارات وأعشاب وزيوت</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #f7f4ee;
      --surface: #ffffff;
      --ink: #1e241f;
      --muted: #5c665d;
      --brand: #1f5c3e;
      --brand-dark: #15422c;
      --accent: #b87a2a;
      --border: #e3ddd2;
      --whatsapp: #189d58;
      --shadow: 0 10px 28px rgba(30, 36, 31, 0.06);
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: "Cairo", system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.6;
      padding-bottom: 92px;
    }

    .container {
      max-width: 1080px;
      margin: 0 auto;
      padding: 0 16px;
    }

    header {
      background: linear-gradient(135deg, var(--brand-dark), var(--brand));
      color: #fff;
      padding: 28px 0 34px;
      box-shadow: var(--shadow);
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 48px;
      height: 48px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
      display: grid;
      place-items: center;
      font-size: 24px;
    }

    .brand h1 {
      margin: 0;
      font-size: 1.65rem;
      font-weight: 800;
    }

    .brand p {
      margin: 2px 0 0;
      font-size: 0.92rem;
      color: rgba(255, 255, 255, 0.88);
    }

    .phone-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: #fff;
      text-decoration: none;
      padding: 8px 14px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.95rem;
    }

    .steps {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-top: 20px;
    }

    .step {
      background: rgba(255, 255, 255, 0.11);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 0.88rem;
    }

    .step strong {
      display: block;
      font-size: 0.95rem;
      color: #f4d19b;
    }

    .controls {
      margin-top: -18px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      box-shadow: var(--shadow);
      display: grid;
      gap: 12px;
    }

    .search-input {
      width: 100%;
      padding: 12px 14px;
      border: 1px solid var(--border);
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.98rem;
      background: #fcfbf8;
      outline: none;
    }

    .search-input:focus {
      border-color: var(--brand);
    }

    .categories {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .cat-btn {
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--ink);
      padding: 7px 14px;
      border-radius: 999px;
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    .cat-btn.active {
      background: var(--brand);
      color: #fff;
      border-color: var(--brand);
    }

    .wholesale-box {
      margin-top: 18px;
      background: #fff9ef;
      border: 1px solid #ebd3a8;
      border-radius: var(--radius);
      padding: 14px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .wholesale-box strong {
      color: #7c4d12;
      font-size: 1rem;
    }

    .wholesale-box p {
      margin: 2px 0 0;
      font-size: 0.88rem;
      color: var(--muted);
    }

    .btn-wa-outline {
      background: #fff;
      color: var(--whatsapp);
      border: 1.5px solid var(--whatsapp);
      text-decoration: none;
      padding: 9px 14px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 0.9rem;
    }

    .grid {
      margin-top: 18px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 14px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .card-top {
      display: flex;
      gap: 12px;
      align-items: center;
    }

    .thumb {
      width: 64px;
      height: 64px;
      border-radius: 14px;
      background: #f2ede3;
      display: grid;
      place-items: center;
      font-size: 30px;
      flex-shrink: 0;
    }

    .cat-tag {
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--accent);
    }

    .card h3 {
      margin: 2px 0;
      font-size: 1.02rem;
      font-weight: 800;
    }

    .card-desc {
      margin: 0;
      font-size: 0.82rem;
      color: var(--muted);
    }

    .packs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .pack-btn {
      flex: 1 1 auto;
      border: 1px solid var(--border);
      background: #faf8f4;
      color: var(--ink);
      border-radius: 10px;
      padding: 6px 8px;
      font-family: inherit;
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
    }

    .pack-btn.active {
      background: #eaf4ee;
      border-color: var(--brand);
      color: var(--brand-dark);
    }

    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      border-top: 1px dashed var(--border);
      padding-top: 10px;
    }

    .price {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--brand-dark);
    }

    .add-btn {
      background: var(--brand);
      color: #fff;
      border: none;
      border-radius: 11px;
      padding: 8px 14px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .add-btn:hover {
      background: var(--brand-dark);
    }

    .note {
      margin-top: 22px;
      text-align: center;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .cart-bar {
      position: fixed;
      bottom: 0;
      inset-inline: 0;
      background: #17211b;
      color: #fff;
      padding: 12px 16px;
      box-shadow: 0 -8px 24px rgba(0, 0, 0, 0.16);
      z-index: 40;
    }

    .cart-bar-inner {
      max-width: 1080px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .cart-summary strong {
      display: block;
      font-size: 0.98rem;
    }

    .cart-summary span {
      font-size: 0.82rem;
      color: #cfe0d6;
    }

    .open-cart-btn {
      background: var(--whatsapp);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 10px 18px;
      font-family: inherit;
      font-weight: 800;
      font-size: 0.94rem;
      cursor: pointer;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 20, 17, 0.62);
      display: none;
      align-items: flex-end;
      justify-content: center;
      z-index: 60;
      padding: 12px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 560px;
      background: var(--surface);
      border-radius: 20px;
      padding: 18px;
      max-height: 86vh;
      overflow-y: auto;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
      margin-bottom: 12px;
    }

    .modal-head h2 {
      margin: 0;
      font-size: 1.15rem;
    }

    .close-btn {
      border: none;
      background: var(--bg);
      width: 34px;
      height: 34px;
      border-radius: 50%;
      font-size: 1.1rem;
      cursor: pointer;
    }

    .cart-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .qty-btn {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      font-weight: 800;
      cursor: pointer;
    }

    .field {
      margin-top: 12px;
    }

    .field label {
      display: block;
      font-size: 0.86rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .field input {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-family: inherit;
    }

    .send-wa-btn {
      width: 100%;
      margin-top: 14px;
      background: var(--whatsapp);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 12px;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
    }

    @media (max-width: 680px) {
      .steps {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="header-top">
        <div class="brand">
          <div class="brand-badge">🌿</div>
          <div>
            <h1>عطارتي</h1>
            <p>بهارات طازجة · أعشاب طبيعية · زيوت معصورة · أسعار بالدينار الأردني</p>
          </div>
        </div>
        <a class="phone-pill" href="https://wa.me/962786645862" target="_blank" rel="noopener">
          واتساب: 0786645862
        </a>
      </div>

      <div class="steps">
        <div class="step"><strong>١. ابحث واختر</strong>حدد الصنف والعبوة المناسبة</div>
        <div class="step"><strong>٢. أضف لطلبي</strong>راجع الكميات والمجموع التقريبي</div>
        <div class="step"><strong>٣. أرسل الطلب</strong>تأكيد مباشر عبر واتساب</div>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="controls">
      <input id="searchInput" class="search-input" type="search" placeholder="ابحث عن صنف (مثال: كمون، زعتر، زيت زيتون، يانسون)..." />
      <div id="categories" class="categories"></div>
    </section>

    <section class="wholesale-box">
      <div>
        <strong>🏪 أنا تاجر وبدي أسعار الجملة</strong>
        <p>لأصحاب المحلات والسوبرماركت والمطاعم: تواصل مباشرة مع عطارتي على واتساب.</p>
      </div>
      <a class="btn-wa-outline" href="https://wa.me/962786645862?text=%D9%85%D8%B1%D8%AD%D8%A8%D8%A7%D9%8B%20%D8%B9%D8%B7%D8%A7%D8%B1%D8%AA%D9%8A%D8%8C%20%D8%A3%D8%B1%D8%BA%D8%A8%20%D8%A8%D8%A7%D9%84%D8%A7%D8%B7%D9%84%D8%A7%D8%B9%20%D8%B9%D9%84%D9%89%20%D8%A3%D8%B3%D8%B9%D8%A7%D8%B1%20%D8%A7%D9%84%D8%AC%D9%85%D9%84%D8%A9." target="_blank" rel="noopener">
        طلب أسعار الجملة
      </a>
    </section>

    <section id="catalogGrid" class="grid"></section>

    <p class="note">
      الأسعار إرشادية بالدينار الأردني (د.أ)، ويتم تأكيد التوفر والتوصيل النهائي عبر واتساب على الرقم 0786645862.
    </p>
  </main>

  <div class="cart-bar">
    <div class="cart-bar-inner">
      <div class="cart-summary">
        <strong id="barTotal">طلبي: 0 أصناف · 0.00 د.أ</strong>
        <span>اضغط لعرض الطلب وإرساله على واتساب</span>
      </div>
      <button id="openCartBtn" class="open-cart-btn" type="button">عرض طلبي</button>
    </div>
  </div>

  <div id="cartModal" class="modal-backdrop" aria-hidden="true">
    <div class="modal">
      <div class="modal-head">
        <h2>طلبي — عطارتي</h2>
        <button id="closeCartBtn" class="close-btn" type="button" aria-label="إغلاق">✕</button>
      </div>
      <div id="cartItems"></div>
      <div class="field">
        <label for="customerName">الاسم / المنطقة للتوصيل (اختياري)</label>
        <input id="customerName" type="text" placeholder="مثال: أحمد — السلط، وسط المدينة" />
      </div>
      <button id="sendWaBtn" class="send-wa-btn" type="button">إرسال الطلب عبر واتساب</button>
    </div>
  </div>

  <script>
    const WHATSAPP_NUMBER = "962786645862";

    const CATALOG = [
      {
        id: "cumin",
        name: "كمون حب / مطحون",
        category: "بهارات",
        icon: "🫙",
        desc: "نكهة عطرية قوية ومناسب للطبخ والخلطات.",
        packs: [
          { label: "100 غ", price: 0.85 },
          { label: "250 غ", price: 1.95 },
          { label: "500 غ", price: 3.60 }
        ]
      },
      {
        id: "zaatar",
        name: "زعتر بلدي بالسمسم",
        category: "خلطات وأعشاب",
        icon: "🌿",
        desc: "خلطة يومية للفطور مع زيت الزيتون.",
        packs: [
          { label: "250 غ", price: 1.50 },
          { label: "500 غ", price: 2.85 },
          { label: "1 كغ", price: 5.40 }
        ]
      },
      {
        id: "turmeric",
        name: "كركم أصلي مطحون",
        category: "بهارات",
        icon: "✨",
        desc: "لون طبيعي وجودة عالية للأرز والمرق.",
        packs: [
          { label: "100 غ", price: 0.75 },
          { label: "250 غ", price: 1.70 },
          { label: "500 غ", price: 3.20 }
        ]
      },
      {
        id: "anise",
        name: "يانسون حب نقي",
        category: "خلطات وأعشاب",
        icon: "🍵",
        desc: "مناسب للمشروبات الساخنة والراحة اليومية.",
        packs: [
          { label: "100 غ", price: 0.90 },
          { label: "250 غ", price: 2.10 }
        ]
      },
      {
        id: "olive-oil",
        name: "زيت زيتون بكر",
        category: "زيوت طبيعية",
        icon: "🫒",
        desc: "عصرة أولى مناسبة للمائدة والزعتر.",
        packs: [
          { label: "500 مل", price: 4.50 },
          { label: "1 لتر", price: 8.50 },
          { label: "2 لتر", price: 16.00 }
        ]
      },
      {
        id: "castor-oil",
        name: "زيت خروع نقي",
        category: "زيوت طبيعية",
        icon: "💧",
        desc: "عبوة محكمة للعناية الخارجية.",
        packs: [
          { label: "100 مل", price: 1.80 },
          { label: "250 مل", price: 3.90 }
        ]
      },
      {
        id: "lentils",
        name: "عدس أحمر مجروش",
        category: "بقوليات وحبوب",
        icon: "🥣",
        desc: "سريع الطهي ومناسب للشوربات.",
        packs: [
          { label: "500 غ", price: 0.95 },
          { label: "1 كغ", price: 1.80 }
        ]
      },
      {
        id: "chickpeas",
        name: "حمص حب بلدي",
        category: "بقوليات وحبوب",
        icon: "🫘",
        desc: "مناسب للحمص والفتة والطبخ.",
        packs: [
          { label: "500 غ", price: 1.15 },
          { label: "1 كغ", price: 2.20 }
        ]
      }
    ];

    const state = {
      category: "الكل",
      search: "",
      selectedPack: {},
      cart: []
    };

    CATALOG.forEach((item) => {
      state.selectedPack[item.id] = 0;
    });

    const categoriesEl = document.getElementById("categories");
    const gridEl = document.getElementById("catalogGrid");
    const searchInput = document.getElementById("searchInput");
    const barTotalEl = document.getElementById("barTotal");
    const cartModal = document.getElementById("cartModal");
    const cartItemsEl = document.getElementById("cartItems");

    function getCategories() {
      return ["الكل", ...new Set(CATALOG.map((i) => i.category))];
    }

    function renderCategories() {
      categoriesEl.innerHTML = "";
      getCategories().forEach((cat) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `cat-btn ${state.category === cat ? "active" : ""}`;
        btn.textContent = cat;
        btn.addEventListener("click", () => {
          state.category = cat;
          renderCategories();
          renderCatalog();
        });
        categoriesEl.appendChild(btn);
      });
    }

    function renderCatalog() {
      const q = state.search.trim().toLowerCase();
      const filtered = CATALOG.filter((item) => {
        const matchCat = state.category === "الكل" || item.category === state.category;
        const matchSearch =
          !q ||
          item.name.toLowerCase().includes(q) ||
          item.desc.toLowerCase().includes(q) ||
          item.category.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      gridEl.innerHTML = "";
      if (!filtered.length) {
        gridEl.innerHTML = '<p style="grid-column:1/-1;text-align:center;color:#5c665d;">لا توجد أصناف مطابقة للبحث.</p>';
        return;
      }

      filtered.forEach((item) => {
        const packIdx = state.selectedPack[item.id] || 0;
        const pack = item.packs[packIdx];

        const card = document.createElement("article");
        card.className = "card";
        card.innerHTML = `
          <div>
            <div class="card-top">
              <div class="thumb">${item.icon}</div>
              <div>
                <div class="cat-tag">${item.category}</div>
                <h3>${item.name}</h3>
                <p class="card-desc">${item.desc}</p>
              </div>
            </div>
            <div class="packs" style="margin-top:10px;">
              ${item.packs
                .map(
                  (p, idx) =>
                    `<button type="button" class="pack-btn ${idx === packIdx ? "active" : ""}" data-id="${item.id}" data-idx="${idx}">${p.label}</button>`
                )
                .join("")}
            </div>
          </div>
          <div class="card-footer">
            <div class="price">${pack.price.toFixed(2)} د.أ</div>
            <button type="button" class="add-btn" data-add="${item.id}">+ أضف</button>
          </div>
        `;
        gridEl.appendChild(card);
      });

      gridEl.querySelectorAll(".pack-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.selectedPack[btn.dataset.id] = Number(btn.dataset.idx);
          renderCatalog();
        });
      });

      gridEl.querySelectorAll(".add-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const item = CATALOG.find((i) => i.id === btn.dataset.add);
          const pack = item.packs[state.selectedPack[item.id] || 0];
          addToCart(item.id, item.name, pack.label, pack.price);
        });
      });
    }

    function addToCart(id, name, packLabel, price) {
      const key = `${id}__${packLabel}`;
      const existing = state.cart.find((c) => c.key === key);
      if (existing) {
        existing.qty += 1;
      } else {
        state.cart.push({ key, name, packLabel, price, qty: 1 });
      }
      renderCartBar();
    }

    function updateQty(key, delta) {
      const idx = state.cart.findIndex((c) => c.key === key);
      if (idx === -1) return;
      state.cart[idx].qty += delta;
      if (state.cart[idx].qty <= 0) {
        state.cart.splice(idx, 1);
      }
      renderCartBar();
      renderCartModal();
    }

    function getTotals() {
      const count = state.cart.reduce((sum, c) => sum + c.qty, 0);
      const total = state.cart.reduce((sum, c) => sum + c.price * c.qty, 0);
      return { count, total };
    }

    function renderCartBar() {
      const { count, total } = getTotals();
      barTotalEl.textContent = `طلبي: ${count} أصناف · ${total.toFixed(2)} د.أ`;
    }

    function renderCartModal() {
      if (!state.cart.length) {
        cartItemsEl.innerHTML = '<p style="color:#5c665d;text-align:center;">السلة فارغة حالياً. أضف أصنافاً من الكتالوج.</p>';
        return;
      }

      const { total } = getTotals();
      cartItemsEl.innerHTML =
        state.cart
          .map(
            (c) => `
          <div class="cart-item">
            <div>
              <strong>${c.name}</strong>
              <div style="font-size:0.84rem;color:#5c665d;">${c.packLabel} · ${(c.price * c.qty).toFixed(2)} د.أ</div>
            </div>
            <div class="qty-controls">
              <button type="button" class="qty-btn" data-key="${c.key}" data-d="-1">-</button>
              <span>${c.qty}</span>
              <button type="button" class="qty-btn" data-key="${c.key}" data-d="1">+</button>
            </div>
          </div>
        `
          )
          .join("") +
        `<div style="margin-top:12px;font-weight:800;display:flex;justify-content:space-between;">
          <span>المجموع التقريبي</span>
          <span>${total.toFixed(2)} د.أ</span>
        </div>`;

      cartItemsEl.querySelectorAll(".qty-btn").forEach((btn) => {
        btn.addEventListener("click", () => updateQty(btn.dataset.key, Number(btn.dataset.d)));
      });
    }

    searchInput.addEventListener("input", (e) => {
      state.search = e.target.value;
      renderCatalog();
    });

    document.getElementById("openCartBtn").addEventListener("click", () => {
      renderCartModal();
      cartModal.classList.add("open");
    });

    document.getElementById("closeCartBtn").addEventListener("click", () => {
      cartModal.classList.remove("open");
    });

    cartModal.addEventListener("click", (e) => {
      if (e.target === cartModal) cartModal.classList.remove("open");
    });

    document.getElementById("sendWaBtn").addEventListener("click", () => {
      if (!state.cart.length) {
        alert("أضف صنفاً واحداً على الأقل قبل الإرسال.");
        return;
      }
      const customer = document.getElementById("customerName").value.trim();
      const { total } = getTotals();
      const lines = [
        "مرحباً عطارتي، هذا طلبي:",
        ...state.cart.map((c) => `• ${c.name} (${c.packLabel}) × ${c.qty} = ${(c.price * c.qty).toFixed(2)} د.أ`),
        `المجموع التقريبي: ${total.toFixed(2)} د.أ`
      ];
      if (customer) lines.push(`العميل/الموقع: ${customer}`);

      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(lines.join("\n"))}`;
      window.open(url, "_blank", "noopener");
    });

    renderCategories();
    renderCatalog();
    renderCartBar();
  </script>
</body>
</html>
