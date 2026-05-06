import { useState, useEffect, useRef } from "react";

const COLORS = {
  sand: "#F2E8D5",
  terracotta: "#C4622D",
  clay: "#A0522D",
  ocean: "#1A6B8A",
  sky: "#87CEEB",
  sunburn: "#E8834A",
  cream: "#FBF5E6",
  dusk: "#2C1810",
  gold: "#D4A843",
  bleach: "#FEFAF0",
  coral: "#FF6B47",
  sage: "#7A9E7E",
};

const products = [
  { id: 1, name: "WASHED LINEN SET", price: 145, category: "Sets", emoji: "🧵", color: "Sun-Bleached Ecru", tag: "DROP 01", desc: "Raw edges. Oversized silhouette. Made to be lived in under the sun." },
  { id: 2, name: "TERRA CARGO", price: 118, category: "Bottoms", emoji: "🪨", color: "Rust Clay", tag: "SOLD OUT", desc: "Heavy-duty canvas with sun-faded finish. Multiple utility pockets." },
  { id: 3, name: "IBIZZA MESH TOP", price: 68, category: "Tops", emoji: "🌊", color: "Ocean Drift", tag: "DROP 01", desc: "Crochet-knit mesh. Wear over bikini or alone at golden hour." },
  { id: 4, name: "VINTAGE DENIM VEST", price: 155, category: "Outerwear", emoji: "☀️", color: "Acid Wash Indigo", tag: "NEW", desc: "Hand-distressed. Custom embroidery. One-of-a-kind energy." },
  { id: 5, name: "BEACH CLUB SHORT", price: 85, category: "Bottoms", emoji: "🌴", color: "Palm Shadow", tag: "DROP 01", desc: "Relaxed fit. Side-split hem. Terracotta-dyed cotton twill." },
  { id: 6, name: "SUNSET HALTER", price: 75, category: "Tops", emoji: "🔥", color: "Burnt Coral", tag: "NEW", desc: "Tie-front. Adjustable neck. Built for sunsets on the rocks." },
  { id: 7, name: "IBIZZA CLUB TEE", price: 55, category: "Tops", emoji: "🏖️", color: "Washed Black", tag: "ALWAYS", desc: "The OG. Garment-dyed heavyweight cotton. Slightly cropped." },
  { id: 8, name: "RATTAN BUCKET BAG", price: 95, category: "Accessories", emoji: "🪴", color: "Natural Straw", tag: "NEW", desc: "Hand-woven rattan. Leather strap. Your beach day companion." },
];

const categories = ["ALL", "Tops", "Bottoms", "Sets", "Outerwear", "Accessories"];
const navLinks = ["SHOP", "LOOKBOOK", "ABOUT", "STOCKISTS"];

function GlobalStyles() {
  return (
    <style>{`
      @keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }
      @keyframes float { 0%,100% { transform: translateY(-50%) translateX(0); } 50% { transform: translateY(-55%) translateX(-10px); } }
      @keyframes heroFloat { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
      @keyframes fadeUp { from { opacity:0; transform: translateY(20px); } to { opacity:1; transform: translateY(0); } }
      @keyframes slideIn { from { transform: translateX(100%); } to { transform: translateX(0); } }
      @keyframes sunPulse { 0%,100% { transform: translate(-50%,-50%) scale(1); opacity:0.55; } 50% { transform: translate(-50%,-50%) scale(1.08); opacity:0.75; } }
      @keyframes shimmer { 0% { background-position: -200% center; } 100% { background-position: 200% center; } }
      @keyframes drift { 0% { transform: translateX(-30px); } 100% { transform: translateX(30px); } }
      @keyframes wave { 0%,100% { transform: translateY(0) rotate(-1deg); } 50% { transform: translateY(-6px) rotate(1deg); } }
      @keyframes sunRise { 0% { transform: translateX(-50%) translateY(4px); opacity:0.9; } 100% { transform: translateX(-50%) translateY(-10px); opacity:1; } }
      @keyframes reflectionShimmer { 0% { opacity:0.5; transform: scaleX(0.95); } 100% { opacity:1; transform: scaleX(1.05); } }
      @keyframes yachtBob { 0%,100% { transform: translateY(0) rotate(-0.5deg); } 50% { transform: translateY(-4px) rotate(0.5deg); } }
      @keyframes gullFloat { 0% { transform: translate(0,0); } 33% { transform: translate(20px,-8px); } 66% { transform: translate(-10px,-4px); } 100% { transform: translate(0,0); } }
      @keyframes starTwinkle { 0% { opacity:0.7; } 100% { opacity:1; } }
      @keyframes horizonGlow { 0% { opacity:0.5; filter: blur(0.5px); } 100% { opacity:1; filter: blur(1px); } }
      [data-reveal] { opacity: 0; transform: translateY(40px); transition: opacity 1s ease, transform 1s cubic-bezier(0.22,1,0.36,1); }
      [data-reveal].in-view { opacity: 1; transform: translateY(0); }
      [data-reveal-delay="1"] { transition-delay: 0.1s; }
      [data-reveal-delay="2"] { transition-delay: 0.25s; }
      [data-reveal-delay="3"] { transition-delay: 0.4s; }
      * { box-sizing: border-box; }
      html, body { margin: 0; overflow-x: hidden; max-width: 100vw; }
      ::-webkit-scrollbar { display: none; }
    `}</style>
  );
}

function Nav({ cartCount, setView, setCartOpen, scrolled, dark }) {
  const fg = dark ? COLORS.dusk : COLORS.sand;
  const bg = dark ? (scrolled ? `${COLORS.bleach}EE` : "transparent") : scrolled ? `${COLORS.dusk}EE` : "transparent";
  return (
    <nav style={{ position: "fixed", top: 0, left: 0, right: 0, zIndex: 100, padding: "16px 12px", display: "flex", alignItems: "center", gap: 12, background: bg, backdropFilter: scrolled ? "blur(12px)" : "none", transition: "all 0.3s" }}>
      <div onClick={() => setView("home")} style={{ fontFamily: "'Georgia', serif", fontSize: 16, color: fg, letterSpacing: 3, cursor: "pointer", textTransform: "uppercase", flexShrink: 0, lineHeight: 1.1 }}>
        IBIZZA<br />CLUB
      </div>
      <div style={{ display: "flex", gap: 28, overflowX: "auto", flex: 1, scrollbarWidth: "none", msOverflowStyle: "none", WebkitOverflowScrolling: "touch", alignItems: "center" }}>
        {navLinks.map((l) => (
          <span
            key={l}
            onClick={() => l === "SHOP" && setView("shop")}
            style={{ color: `${fg}CC`, fontSize: 10, letterSpacing: 3, cursor: "pointer", textTransform: "uppercase", transition: "color 0.15s", whiteSpace: "nowrap" }}
            onMouseEnter={(e) => (e.currentTarget.style.color = COLORS.terracotta)}
            onMouseLeave={(e) => (e.currentTarget.style.color = `${fg}CC`)}
          >
            {l}
          </span>
        ))}
        <button
          onClick={() => setCartOpen((prev) => !prev)}
          style={{ background: "none", border: "none", color: fg, cursor: "pointer", fontFamily: "inherit", fontSize: 10, letterSpacing: 3, display: "inline-flex", alignItems: "center", gap: 8, whiteSpace: "nowrap", padding: 0 }}
        >
          BAG {cartCount > 0 && (
            <span style={{ background: COLORS.terracotta, color: COLORS.bleach, borderRadius: "50%", width: 20, height: 20, display: "inline-flex", alignItems: "center", justifyContent: "center", fontSize: 10, lineHeight: 1, fontWeight: 600, fontFamily: "inherit", textAlign: "center" }}>{cartCount}</span>
          )}
        </button>
      </div>
    </nav>
  );
}

function CartDrawer({ cart, cartTotal, removeFromCart, setCartOpen }) {
  return (
    <>
      <div onClick={() => setCartOpen(false)} style={{ position: "fixed", inset: 0, background: "#00000066", zIndex: 300 }} />
      <div style={{ position: "fixed", top: 0, right: 0, bottom: 0, width: "min(440px, 100vw)", background: COLORS.bleach, zIndex: 301, display: "flex", flexDirection: "column", animation: "slideIn 0.3s ease-out" }}>
        <div style={{ padding: 32, borderBottom: `1px solid ${COLORS.clay}22`, display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <h3 style={{ fontFamily: "'Georgia', serif", fontSize: 20, color: COLORS.dusk, letterSpacing: 2 }}>YOUR BAG</h3>
          <button onClick={() => setCartOpen(false)} style={{ background: "none", border: "none", cursor: "pointer", color: COLORS.clay, fontSize: 20 }}>✕</button>
        </div>
        <div style={{ flex: 1, overflowY: "auto", padding: 32 }}>
          {cart.length === 0 ? (
            <div style={{ textAlign: "center", paddingTop: 80 }}>
              <div style={{ fontSize: 60, marginBottom: 16 }}>🌴</div>
              <p style={{ fontSize: 11, letterSpacing: 3, color: COLORS.clay }}>YOUR BAG IS EMPTY</p>
            </div>
          ) : (
            cart.map((item) => (
              <div key={item.id} style={{ display: "flex", gap: 16, marginBottom: 24, paddingBottom: 24, borderBottom: `1px solid ${COLORS.clay}22` }}>
                <div style={{ width: 80, height: 100, background: `linear-gradient(160deg, ${COLORS.terracotta}22, ${COLORS.gold}22)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 32 }}>
                  {item.emoji}
                </div>
                <div style={{ flex: 1 }}>
                  <p style={{ fontSize: 12, letterSpacing: 2, color: COLORS.dusk, marginBottom: 4 }}>{item.name}</p>
                  <p style={{ fontSize: 10, color: COLORS.clay, letterSpacing: 1, marginBottom: 8 }}>{item.color} · QTY {item.qty}</p>
                  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
                    <span style={{ fontSize: 13, color: COLORS.terracotta, fontFamily: "'Georgia', serif" }}>€{item.price * item.qty}</span>
                    <button onClick={() => removeFromCart(item.id)} style={{ background: "none", border: "none", cursor: "pointer", color: COLORS.clay, fontSize: 10, letterSpacing: 1, fontFamily: "inherit" }}>REMOVE</button>
                  </div>
                </div>
              </div>
            ))
          )}
        </div>
        {cart.length > 0 && (
          <div style={{ padding: 32, borderTop: `1px solid ${COLORS.clay}22` }}>
            <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 24 }}>
              <span style={{ fontSize: 11, letterSpacing: 3, color: COLORS.clay }}>TOTAL</span>
              <span style={{ fontSize: 18, color: COLORS.dusk, fontFamily: "'Georgia', serif" }}>€{cartTotal}</span>
            </div>
            <button style={{ width: "100%", background: COLORS.dusk, color: COLORS.sand, border: "none", padding: "18px", fontSize: 12, letterSpacing: 3, cursor: "pointer", fontFamily: "inherit" }}>
              CHECKOUT
            </button>
          </div>
        )}
      </div>
    </>
  );
}

function Toast({ msg }) {
  return (
    <div style={{ position: "fixed", bottom: 32, left: "50%", transform: "translateX(-50%)", background: COLORS.dusk, color: COLORS.sand, padding: "16px 32px", fontSize: 12, letterSpacing: 2, zIndex: 400, animation: "fadeUp 0.3s", fontFamily: "'Helvetica Neue', Arial, sans-serif" }}>
      ✦ {msg}
    </div>
  );
}

export default function App() {
  const [cart, setCart] = useState([]);
  const [activeCategory, setActiveCategory] = useState("ALL");
  const [view, setView] = useState("home");
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [cartOpen, setCartOpen] = useState(false);
  const [toast, setToast] = useState(null);
  const [scrollY, setScrollY] = useState(0);
  const [hoveredProduct, setHoveredProduct] = useState(null);
  const containerRef = useRef(null);

  useEffect(() => {
    const el = containerRef.current;
    if (!el) return;
    const onScroll = () => setScrollY(el.scrollTop);
    el.addEventListener("scroll", onScroll);
    return () => el.removeEventListener("scroll", onScroll);
  }, []);

  useEffect(() => {
    const el = containerRef.current;
    if (!el) return;
    const io = new IntersectionObserver((entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add("in-view");
          io.unobserve(e.target);
        }
      });
    }, { threshold: 0.12, root: el });
    const els = el.querySelectorAll("[data-reveal]");
    els.forEach((el) => io.observe(el));
    return () => io.disconnect();
  }, [view]);

  const cartCount = cart.reduce((s, i) => s + i.qty, 0);
  const cartTotal = cart.reduce((s, i) => s + i.price * i.qty, 0);

  const showToast = (msg) => {
    setToast(msg);
    setTimeout(() => setToast(null), 2500);
  };

  const addToCart = (product) => {
    setCart((prev) => {
      const ex = prev.find((i) => i.id === product.id);
      if (ex) return prev.map((i) => (i.id === product.id ? { ...i, qty: i.qty + 1 } : i));
      return [...prev, { ...product, qty: 1 }];
    });
    showToast(`${product.name} dropped into your bag`);
  };

  const removeFromCart = (id) => setCart((prev) => prev.filter((i) => i.id !== id));
  const filtered = activeCategory === "ALL" ? products : products.filter((p) => p.category === activeCategory);
  const baseFont = { fontFamily: "'Helvetica Neue', Arial, sans-serif" };

  // PRODUCT DETAIL
  if (view === "product" && selectedProduct) {
    return (
      <div ref={containerRef} style={{ background: COLORS.bleach, minHeight: "100vh", ...baseFont, overflowY: "auto" }}>
        <Nav cartCount={cartCount} setView={setView} setCartOpen={setCartOpen} scrolled dark />
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "120px 40px 80px" }}>
          <button onClick={() => setView("shop")} style={{ background: "none", border: "none", cursor: "pointer", fontFamily: "inherit", color: COLORS.clay, fontSize: 13, letterSpacing: 2, textTransform: "uppercase", marginBottom: 40, display: "flex", alignItems: "center", gap: 8 }}>
            ← BACK TO SHOP
          </button>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 80 }}>
            <div style={{ aspectRatio: "3/4", background: `linear-gradient(160deg, ${COLORS.terracotta}22, ${COLORS.gold}22, ${COLORS.sky}22)`, display: "flex", alignItems: "center", justifyContent: "center", position: "relative", overflow: "hidden" }}>
              <div style={{ fontSize: 200 }}>{selectedProduct.emoji}</div>
              <div style={{ position: "absolute", top: 24, left: 24, background: COLORS.dusk, color: COLORS.sand, padding: "6px 14px", fontSize: 10, letterSpacing: 3 }}>
                {selectedProduct.tag}
              </div>
            </div>
            <div>
              <p style={{ fontSize: 11, letterSpacing: 4, color: COLORS.clay, marginBottom: 16, textTransform: "uppercase" }}>
                {selectedProduct.category} · IBIZZA CLUB
              </p>
              <h1 style={{ fontFamily: "'Georgia', serif", fontSize: 56, color: COLORS.dusk, lineHeight: 1, marginBottom: 16, fontWeight: 400 }}>
                {selectedProduct.name}
              </h1>
              <p style={{ color: COLORS.clay, fontSize: 13, letterSpacing: 2, marginBottom: 24, textTransform: "uppercase" }}>{selectedProduct.color}</p>
              <p style={{ fontSize: 32, color: COLORS.terracotta, marginBottom: 32, fontFamily: "'Georgia', serif" }}>€{selectedProduct.price}</p>
              <p style={{ fontSize: 15, lineHeight: 1.7, color: COLORS.dusk, marginBottom: 40, maxWidth: 440 }}>{selectedProduct.desc}</p>
              <div style={{ display: "flex", gap: 12, marginBottom: 40 }}>
                {selectedProduct.tag !== "SOLD OUT" ? (
                  <button
                    onClick={() => { addToCart(selectedProduct); setView("shop"); }}
                    style={{ background: COLORS.dusk, color: COLORS.sand, border: "none", padding: "18px 32px", fontSize: 13, letterSpacing: 3, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit", transition: "all 0.2s" }}
                    onMouseEnter={(e) => (e.currentTarget.style.background = COLORS.terracotta)}
                    onMouseLeave={(e) => (e.currentTarget.style.background = COLORS.dusk)}
                  >
                    ADD TO BAG
                  </button>
                ) : (
                  <button disabled style={{ background: COLORS.clay, color: COLORS.sand, border: "none", padding: "18px 32px", fontSize: 13, letterSpacing: 3, textTransform: "uppercase", fontFamily: "inherit", opacity: 0.6 }}>
                    SOLD OUT
                  </button>
                )}
                <button style={{ background: "transparent", color: COLORS.dusk, border: `1px solid ${COLORS.dusk}`, padding: "18px 32px", fontSize: 13, letterSpacing: 3, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit" }}>
                  NOTIFY ME
                </button>
              </div>
              <div style={{ borderTop: `1px solid ${COLORS.clay}33`, paddingTop: 24 }}>
                {["100% Natural Fibres", "Ethically Sourced", "Limited Run — Drop Model", "Ships from Ibiza, Spain"].map((f) => (
                  <p key={f} style={{ fontSize: 12, letterSpacing: 2, color: COLORS.clay, padding: "8px 0", textTransform: "uppercase" }}>✦ {f}</p>
                ))}
              </div>
            </div>
          </div>
        </div>
        {cartOpen && <CartDrawer cart={cart} cartTotal={cartTotal} removeFromCart={removeFromCart} setCartOpen={setCartOpen} />}
        {toast && <Toast msg={toast} />}
        <GlobalStyles />
      </div>
    );
  }

  // SHOP VIEW
  if (view === "shop") {
    return (
      <div ref={containerRef} style={{ background: COLORS.bleach, minHeight: "100vh", ...baseFont, overflowY: "auto" }}>
        <Nav cartCount={cartCount} setView={setView} setCartOpen={setCartOpen} scrolled dark />
        <div style={{ padding: "140px 40px 40px", textAlign: "center", borderBottom: `1px solid ${COLORS.clay}22` }}>
          <p style={{ fontSize: 11, letterSpacing: 4, color: COLORS.terracotta, marginBottom: 16, textTransform: "uppercase" }}>IBIZZA CLUB · SS26</p>
          <h1 style={{ fontFamily: "'Georgia', serif", fontSize: 80, color: COLORS.dusk, fontWeight: 400, lineHeight: 1 }}>THE COLLECTION</h1>
        </div>
        <div style={{ display: "flex", justifyContent: "center", borderBottom: `1px solid ${COLORS.clay}22`, overflowX: "auto" }}>
          {categories.map((cat) => (
            <button key={cat} onClick={() => setActiveCategory(cat)} style={{ background: "none", border: "none", borderBottom: activeCategory === cat ? `2px solid ${COLORS.terracotta}` : "2px solid transparent", color: activeCategory === cat ? COLORS.terracotta : COLORS.clay, fontFamily: "inherit", fontSize: 11, letterSpacing: 3, padding: "16px 24px", cursor: "pointer", textTransform: "uppercase", whiteSpace: "nowrap", transition: "all 0.15s" }}>
              {cat}
            </button>
          ))}
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(280px, 1fr))", gap: 2, padding: 2 }}>
          {filtered.map((product) => (
            <div key={product.id} onMouseEnter={() => setHoveredProduct(product.id)} onMouseLeave={() => setHoveredProduct(null)} style={{ position: "relative", cursor: "pointer", background: hoveredProduct === product.id ? COLORS.sand : COLORS.bleach, transition: "background 0.2s" }}>
              <div onClick={() => { setSelectedProduct(product); setView("product"); }} style={{ aspectRatio: "3/4", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 100, background: `linear-gradient(160deg, ${COLORS.terracotta}18, ${COLORS.gold}18, ${COLORS.sky}18)`, position: "relative", overflow: "hidden" }}>
                <div>{product.emoji}</div>
                <div style={{ position: "absolute", top: 16, left: 16, background: COLORS.dusk, color: COLORS.sand, padding: "4px 10px", fontSize: 9, letterSpacing: 2 }}>{product.tag}</div>
                {hoveredProduct === product.id && (
                  <div style={{ position: "absolute", inset: 0, background: `${COLORS.dusk}99`, display: "flex", alignItems: "center", justifyContent: "center", gap: 12, animation: "fadeUp 0.2s" }}>
                    <button onClick={(e) => { e.stopPropagation(); setSelectedProduct(product); setView("product"); }} style={{ background: "transparent", border: `1px solid ${COLORS.sand}`, color: COLORS.sand, padding: "12px 28px", fontFamily: "inherit", fontSize: 10, letterSpacing: 3, cursor: "pointer", textTransform: "uppercase" }}>VIEW</button>
                    {product.tag !== "SOLD OUT" && (
                      <button onClick={(e) => { e.stopPropagation(); addToCart(product); }} style={{ background: COLORS.terracotta, border: "none", color: COLORS.bleach, padding: "12px 28px", fontFamily: "inherit", fontSize: 10, letterSpacing: 3, cursor: "pointer", textTransform: "uppercase" }}>QUICK ADD</button>
                    )}
                  </div>
                )}
              </div>
              <div style={{ padding: "20px 24px" }}>
                <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", gap: 12 }}>
                  <div>
                    <p style={{ fontSize: 13, letterSpacing: 2, color: COLORS.dusk, marginBottom: 4 }}>{product.name}</p>
                    <p style={{ fontSize: 11, color: COLORS.clay, letterSpacing: 1 }}>{product.color}</p>
                  </div>
                  <p style={{ fontSize: 14, color: COLORS.terracotta, fontFamily: "'Georgia', serif" }}>€{product.price}</p>
                </div>
              </div>
            </div>
          ))}
        </div>
        {cartOpen && <CartDrawer cart={cart} cartTotal={cartTotal} removeFromCart={removeFromCart} setCartOpen={setCartOpen} />}
        {toast && <Toast msg={toast} />}
        <GlobalStyles />
      </div>
    );
  }

  // HOME
  return (
    <div ref={containerRef} style={{ background: COLORS.dusk, ...baseFont, color: COLORS.sand, overflowY: "auto", height: "100vh" }}>
      <Nav cartCount={cartCount} setView={setView} setCartOpen={setCartOpen} scrolled={scrollY > 60} />

      {/* HERO */}
      <section style={{ position: "relative", minHeight: "100vh", overflow: "hidden", display: "flex", alignItems: "center", justifyContent: "center" }}>
        <div style={{ position: "absolute", inset: 0, background: `radial-gradient(ellipse at 30% 20%, ${COLORS.sunburn}, transparent 60%), radial-gradient(ellipse at 70% 80%, ${COLORS.ocean}, transparent 60%), linear-gradient(180deg, ${COLORS.terracotta}, ${COLORS.dusk})` }} />
        <div style={{ position: "absolute", inset: 0, backgroundImage: "radial-gradient(circle, rgba(255,255,255,0.04) 1px, transparent 1px)", backgroundSize: "3px 3px", mixBlendMode: "overlay" }} />
        <div style={{ position: "absolute", top: 0, right: "20%", width: 1, height: "100%", background: `${COLORS.sand}22`, transform: "rotate(8deg)" }} />
        <div style={{ position: "relative", textAlign: "center", padding: "0 40px", zIndex: 2 }}>
          <p style={{ fontSize: 11, letterSpacing: 6, color: COLORS.gold, marginBottom: 32, textTransform: "uppercase" }}>IBIZA · SUMMER 2026 · LIMITED DROP</p>
          <h1 style={{ fontFamily: "'Georgia', serif", fontSize: "clamp(80px, 18vw, 240px)", lineHeight: 0.9, color: COLORS.sand, fontWeight: 400, marginBottom: 40, letterSpacing: -4 }}>
            {"IBIZZA".split("").map((c, i) => (
              <span key={`a${i}`} style={{ display: "inline-block", animation: `heroFloat 3.5s ease-in-out ${i * 0.12}s infinite`, willChange: "transform" }}>{c}</span>
            ))}
            <br />
            {"CLUB".split("").map((c, i) => (
              <span key={`b${i}`} style={{ display: "inline-block", color: COLORS.gold, fontStyle: "italic", animation: `heroFloat 3.5s ease-in-out ${(i + 6) * 0.12}s infinite`, willChange: "transform" }}>{c}</span>
            ))}
          </h1>
          <div style={{ display: "flex", gap: 16, justifyContent: "center", flexWrap: "wrap" }}>
            <button
              onClick={() => setView("shop")}
              style={{ background: COLORS.bleach, color: COLORS.dusk, border: "none", padding: "18px 40px", fontSize: 11, letterSpacing: 4, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit", fontWeight: 700, transition: "all 0.2s" }}
              onMouseEnter={(e) => { e.currentTarget.style.background = COLORS.terracotta; e.currentTarget.style.color = COLORS.bleach; }}
              onMouseLeave={(e) => { e.currentTarget.style.background = COLORS.bleach; e.currentTarget.style.color = COLORS.dusk; }}
            >
              ENTER THE CLUB
            </button>
            <button style={{ background: "transparent", color: COLORS.sand, border: `1px solid ${COLORS.sand}66`, padding: "18px 40px", fontSize: 11, letterSpacing: 4, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit" }}>
              SS26 LOOKBOOK
            </button>
          </div>
          <div style={{ position: "absolute", top: "50%", right: "-5%", fontSize: 80, opacity: 0.6, animation: "float 6s ease-in-out infinite" }}>🌴</div>
        </div>
        <div style={{ position: "absolute", bottom: 32, left: "50%", transform: "translateX(-50%)", display: "flex", flexDirection: "column", alignItems: "center", gap: 8, color: `${COLORS.sand}99` }}>
          <span style={{ fontSize: 10, letterSpacing: 3 }}>SCROLL</span>
          <div style={{ width: 1, height: 32, background: `${COLORS.sand}55` }} />
        </div>
      </section>

      {/* MARQUEE */}
      <div style={{ background: COLORS.terracotta, color: COLORS.sand, padding: "20px 0", overflow: "hidden", borderTop: `1px solid ${COLORS.gold}55`, borderBottom: `1px solid ${COLORS.gold}55` }}>
        <div style={{ display: "flex", whiteSpace: "nowrap", animation: "marquee 30s linear infinite" }}>
          {Array(6).fill("✦ IBIZZA CLUB · SS26 · LIMITED DROP · BORN IN THE SUN · MADE FOR THE NIGHT ").map((t, i) => (
            <span key={i} style={{ fontSize: 13, letterSpacing: 4, paddingRight: 24, fontFamily: "'Georgia', serif" }}>{t}</span>
          ))}
        </div>
      </div>

      {/* PHILOSOPHY */}
      <section style={{ background: COLORS.cream, color: COLORS.dusk, padding: "120px 40px" }}>
        <div style={{ maxWidth: 1280, margin: "0 auto", display: "grid", gridTemplateColumns: "1fr 1fr", gap: 80, alignItems: "center" }}>
          <div>
            <p style={{ fontSize: 11, letterSpacing: 4, color: COLORS.terracotta, marginBottom: 24, textTransform: "uppercase" }}>THE PHILOSOPHY</p>
            <h2 style={{ fontFamily: "'Georgia', serif", fontSize: 72, lineHeight: 1, marginBottom: 32, fontWeight: 400 }}>
              Dressed for<br /><em>the island.</em>
            </h2>
            <p style={{ fontSize: 16, lineHeight: 1.7, color: COLORS.clay, marginBottom: 40, maxWidth: 480 }}>
              Born from long summers on the white rocks of Ibiza. IBIZZA CLUB is for the ones who stay until the sun comes back up — effortlessly unfinished, beautifully worn.
            </p>
            <button onClick={() => setView("shop")} style={{ background: "none", border: "none", color: COLORS.terracotta, fontSize: 11, letterSpacing: 4, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit", textDecoration: "underline", padding: 0 }}>
              SHOP THE DROP
            </button>
          </div>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
            {["🌅", "🌊", "🔥", "🌴"].map((em, i) => (
              <div key={i} style={{ aspectRatio: "1/1", background: `linear-gradient(${i * 90}deg, ${COLORS.terracotta}33, ${COLORS.gold}33)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 60 }}>{em}</div>
            ))}
          </div>
        </div>
      </section>

      {/* ═══════════════════════════════════
          PREVIEW — SUMMER EDITION
      ═══════════════════════════════════ */}
      <section style={{ position: "relative", color: COLORS.sand, padding: "100px 0", overflow: "hidden" }}>

        {/* Sky gradient: Mediterranean dusk → golden horizon */}
        <div style={{ position: "absolute", inset: 0, background: `linear-gradient(180deg, #0a1628 0%, #0d2244 18%, #1a3a6e 32%, #2e5fa3 44%, #c0622a 58%, #e8834a 68%, #f4b96b 76%, #fcd98a 82%, #fef0c0 88%, #fff8e7 100%)` }} />

        {/* Stars */}
        <div style={{ position: "absolute", inset: 0, backgroundImage: `radial-gradient(circle, rgba(255,255,255,0.9) 1px, transparent 1px), radial-gradient(circle, rgba(255,255,255,0.6) 1px, transparent 1px), radial-gradient(circle, rgba(255,255,255,0.4) 1px, transparent 1px)`, backgroundSize: "120px 120px, 80px 80px, 160px 160px", backgroundPosition: "10px 10px, 60px 40px, 20px 80px", maskImage: "linear-gradient(180deg, rgba(0,0,0,0.7) 0%, rgba(0,0,0,0.2) 35%, transparent 55%)", WebkitMaskImage: "linear-gradient(180deg, rgba(0,0,0,0.7) 0%, rgba(0,0,0,0.2) 35%, transparent 55%)", animation: "starTwinkle 4s ease-in-out infinite alternate", pointerEvents: "none" }} />

        {/* Sun disc */}
        <div style={{ position: "absolute", bottom: "30%", left: "50%", transform: "translateX(-50%)", width: 180, height: 180, borderRadius: "50%", background: `radial-gradient(circle at 40% 40%, #fff9e0 0%, #fde87a 25%, #f9c840 50%, #f0952a 75%, transparent 100%)`, boxShadow: `0 0 80px 40px rgba(253,210,80,0.45), 0 0 200px 100px rgba(240,120,40,0.25), 0 0 400px 200px rgba(200,80,20,0.12)`, animation: "sunRise 8s ease-in-out infinite alternate", pointerEvents: "none", zIndex: 2 }} />

        {/* Horizon ray */}
        <div style={{ position: "absolute", bottom: "calc(30% + 90px)", left: "50%", transform: "translateX(-50%)", width: "100%", height: 2, background: `linear-gradient(90deg, transparent 0%, rgba(253,220,100,0.0) 20%, rgba(253,220,100,0.25) 40%, rgba(255,255,200,0.7) 50%, rgba(253,220,100,0.25) 60%, rgba(253,220,100,0.0) 80%, transparent 100%)`, filter: "blur(2px)", pointerEvents: "none", zIndex: 2 }} />

        {/* Deep sea */}
        <div style={{ position: "absolute", bottom: 0, left: 0, right: 0, height: "35%", background: `linear-gradient(180deg, #0d4f7c 0%, #083d6a 30%, #052a50 60%, #031a38 100%)`, zIndex: 1 }} />

        {/* Sun reflection on water */}
        <div style={{ position: "absolute", bottom: "30%", left: 0, right: 0, height: "14%", background: `linear-gradient(180deg, transparent 0%, rgba(253,210,80,0.06) 20%, rgba(253,210,80,0.18) 50%, rgba(253,210,80,0.06) 80%, transparent 100%)`, animation: "reflectionShimmer 5s ease-in-out infinite alternate", zIndex: 3, pointerEvents: "none", filter: "blur(1px)" }} />

        {/* Wave SVG */}
        <svg style={{ position: "absolute", bottom: "34%", left: 0, right: 0, width: "100%", zIndex: 4, pointerEvents: "none" }} height="48" viewBox="0 0 1440 48" preserveAspectRatio="none">
          <path d="M0,24 C120,0 240,48 360,24 C480,0 600,48 720,24 C840,0 960,48 1080,24 C1200,0 1320,48 1440,24 L1440,48 L0,48 Z" fill="rgba(13,79,124,0.6)" />
          <path d="M0,32 C180,8 360,48 540,28 C720,8 900,48 1080,28 C1260,8 1380,40 1440,28 L1440,48 L0,48 Z" fill="rgba(8,61,106,0.7)" />
        </svg>

        {/* Yacht */}
        <svg style={{ position: "absolute", bottom: "33%", right: "12%", zIndex: 5, opacity: 0.85, animation: "yachtBob 7s ease-in-out infinite", pointerEvents: "none" }} width="120" height="70" viewBox="0 0 120 70">
          <path d="M10,50 Q60,58 110,50 L100,60 Q60,65 20,60 Z" fill="#1a1008" />
          <line x1="60" y1="50" x2="60" y2="8" stroke="#2C1810" strokeWidth="1.5" />
          <path d="M60,10 L60,48 L20,45 Z" fill="rgba(254,250,240,0.9)" />
          <path d="M60,15 L60,46 L90,44 Z" fill="rgba(254,250,240,0.75)" />
          <path d="M60,8 L72,12 L60,16 Z" fill="#C4622D" />
        </svg>

        {/* Small boat */}
        <svg style={{ position: "absolute", bottom: "33.5%", left: "8%", zIndex: 5, opacity: 0.45, animation: "yachtBob 9s ease-in-out infinite reverse", pointerEvents: "none" }} width="60" height="36" viewBox="0 0 60 36">
          <path d="M5,26 Q30,30 55,26 L50,32 Q30,35 10,32 Z" fill="#0d2244" />
          <line x1="30" y1="26" x2="30" y2="6" stroke="#0d2244" strokeWidth="1" />
          <path d="M30,8 L30,24 L10,22 Z" fill="rgba(254,250,240,0.6)" />
        </svg>

        {/* Left cliff */}
        <svg style={{ position: "absolute", bottom: "32%", left: 0, zIndex: 4, pointerEvents: "none" }} width="260" height="140" viewBox="0 0 260 140">
          <path d="M0,140 L0,90 Q20,70 40,80 Q60,50 80,40 Q100,20 110,35 Q130,10 150,30 Q165,15 180,28 L200,60 Q220,50 240,70 L260,80 L260,140 Z" fill="#0a1a0a" opacity="0.85" />
          <rect x="110" y="26" width="14" height="10" fill="#1a0d05" opacity="0.9" />
          <polygon points="110,26 124,26 117,18" fill="#2C1810" opacity="0.9" />
          <rect x="112" y="28" width="4" height="4" fill="rgba(253,200,80,0.7)" />
          <rect x="118" y="28" width="4" height="4" fill="rgba(253,200,80,0.5)" />
          <polygon points="75,40 80,55 70,55" fill="#0a2010" opacity="0.8" />
          <polygon points="88,35 93,52 83,52" fill="#0a2010" opacity="0.7" />
          <polygon points="160,28 165,43 155,43" fill="#0a2010" opacity="0.75" />
        </svg>

        {/* Right cliff */}
        <svg style={{ position: "absolute", bottom: "32%", right: 0, zIndex: 4, pointerEvents: "none" }} width="220" height="120" viewBox="0 0 220 120">
          <path d="M220,120 L220,70 Q200,55 185,65 Q170,40 150,50 Q135,25 120,38 Q100,15 85,35 L60,60 Q40,50 20,68 L0,80 L0,120 Z" fill="#0a1a0a" opacity="0.8" />
          <rect x="118" y="30" width="12" height="9" fill="#1a0d05" opacity="0.9" />
          <polygon points="118,30 130,30 124,22" fill="#2C1810" opacity="0.9" />
          <rect x="120" y="32" width="3" height="3" fill="rgba(253,200,80,0.8)" />
          <polygon points="148,50 153,64 143,64" fill="#0a2010" opacity="0.8" />
        </svg>

        {/* Seagulls */}
        <div style={{ position: "absolute", top: "22%", left: "25%", zIndex: 3, animation: "gullFloat 10s ease-in-out infinite", pointerEvents: "none", opacity: 0.6, fontSize: 18 }}>〜</div>
        <div style={{ position: "absolute", top: "18%", left: "30%", zIndex: 3, animation: "gullFloat 12s ease-in-out infinite reverse", pointerEvents: "none", opacity: 0.4, fontSize: 13 }}>〜</div>
        <div style={{ position: "absolute", top: "25%", right: "28%", zIndex: 3, animation: "gullFloat 9s ease-in-out infinite", pointerEvents: "none", opacity: 0.5, fontSize: 15 }}>〜</div>

        {/* Horizon gold line */}
        <div style={{ position: "absolute", bottom: "33.5%", left: "10%", right: "10%", height: 1, background: `linear-gradient(90deg, transparent, rgba(253,220,80,0.6) 30%, rgba(255,240,160,0.95) 50%, rgba(253,220,80,0.6) 70%, transparent)`, filter: "blur(0.5px)", zIndex: 5, pointerEvents: "none", animation: "horizonGlow 6s ease-in-out infinite alternate" }} />

        {/* Palms */}
        <div style={{ position: "absolute", top: 24, right: 20, fontSize: 40, opacity: 0.4, animation: "wave 5s ease-in-out infinite", pointerEvents: "none", zIndex: 6 }}>🌴</div>
        <div style={{ position: "absolute", top: 60, left: 24, fontSize: 28, opacity: 0.35, animation: "wave 6s ease-in-out infinite reverse", pointerEvents: "none", zIndex: 6 }}>🌺</div>

        {/* Film grain */}
        <div style={{ position: "absolute", inset: 0, backgroundImage: `url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E")`, opacity: 0.35, mixBlendMode: "overlay", pointerEvents: "none", zIndex: 7 }} />

        {/* Content */}
        <div data-reveal style={{ textAlign: "center", marginBottom: 60, padding: "0 40px", position: "relative", zIndex: 10 }}>
          <p style={{ fontSize: 11, letterSpacing: 4, color: "rgba(253,220,120,0.9)", marginBottom: 20, textTransform: "uppercase", textShadow: "0 0 20px rgba(253,200,80,0.6)" }}>✦ Drop 01 ✦</p>
          <h2 style={{ fontFamily: "'Georgia', serif", fontSize: 64, fontWeight: 400, margin: 0, background: `linear-gradient(90deg, ${COLORS.terracotta}, ${COLORS.gold}, ${COLORS.sunburn}, ${COLORS.coral}, ${COLORS.gold}, ${COLORS.terracotta})`, backgroundSize: "200% auto", WebkitBackgroundClip: "text", backgroundClip: "text", WebkitTextFillColor: "transparent", color: "transparent", animation: "shimmer 6s linear infinite, heroFloat 5s ease-in-out infinite", fontStyle: "italic", letterSpacing: 2, filter: "drop-shadow(0 2px 24px rgba(253,200,80,0.4))" }}>
            Summer Edition
          </h2>
          <div style={{ display: "flex", justifyContent: "center", gap: 12, marginTop: 16, fontSize: 16, opacity: 0.7 }}>
            <span style={{ animation: "wave 4s ease-in-out infinite" }}>☀️</span>
            <span style={{ animation: "wave 4s ease-in-out 0.5s infinite" }}>🌊</span>
            <span style={{ animation: "wave 4s ease-in-out 1s infinite" }}>🐚</span>
          </div>
          <p style={{ fontSize: 10, letterSpacing: 6, color: "rgba(255,240,180,0.55)", marginTop: 20, textTransform: "uppercase" }}>37°N · MEDITERRÁNEO · 2026</p>
        </div>

        <div data-reveal data-reveal-delay="1" style={{ display: "flex", gap: 24, overflowX: "auto", padding: "0 40px 20px", scrollbarWidth: "none", position: "relative", zIndex: 10 }}>
          {products.slice(0, 5).map((p) => (
            <div key={p.id} onClick={() => { setSelectedProduct(p); setView("product"); }} style={{ flex: "0 0 260px", cursor: "pointer" }}>
              <div style={{ aspectRatio: "3/4", background: `linear-gradient(160deg, rgba(255,255,255,0.08), rgba(253,200,80,0.06), rgba(13,79,124,0.12))`, backdropFilter: "blur(8px)", WebkitBackdropFilter: "blur(8px)", border: "1px solid rgba(255,240,160,0.18)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 80, position: "relative", marginBottom: 16, boxShadow: "0 8px 32px rgba(0,0,0,0.25), inset 0 1px 0 rgba(255,255,200,0.15)", transition: "transform 0.3s, box-shadow 0.3s" }}
                onMouseEnter={(e) => { e.currentTarget.style.transform = "translateY(-6px)"; e.currentTarget.style.boxShadow = "0 16px 48px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,200,0.2)"; }}
                onMouseLeave={(e) => { e.currentTarget.style.transform = "translateY(0)"; e.currentTarget.style.boxShadow = "0 8px 32px rgba(0,0,0,0.25), inset 0 1px 0 rgba(255,255,200,0.15)"; }}>
                {p.emoji}
                <div style={{ position: "absolute", top: 12, left: 12, background: "rgba(44,24,16,0.85)", color: COLORS.sand, padding: "4px 10px", fontSize: 9, letterSpacing: 2, backdropFilter: "blur(4px)" }}>{p.tag}</div>
              </div>
              <div style={{ display: "flex", justifyContent: "space-between" }}>
                <p style={{ fontSize: 12, letterSpacing: 2, color: "rgba(242,232,213,0.9)" }}>{p.name}</p>
                <p style={{ fontSize: 13, color: "#fcd98a", fontFamily: "'Georgia', serif" }}>€{p.price}</p>
              </div>
            </div>
          ))}
        </div>

        <div data-reveal data-reveal-delay="2" style={{ textAlign: "center", marginTop: 40, position: "relative", zIndex: 10 }}>
          <button onClick={() => setView("shop")}
            style={{ background: "rgba(253,200,80,0.1)", border: `1px solid rgba(253,200,80,0.5)`, color: "#fcd98a", padding: "14px 40px", fontSize: 11, letterSpacing: 4, textTransform: "uppercase", cursor: "pointer", fontFamily: "inherit", backdropFilter: "blur(8px)", transition: "all 0.25s" }}
            onMouseEnter={(e) => { e.currentTarget.style.background = "rgba(253,200,80,0.22)"; e.currentTarget.style.boxShadow = "0 0 30px rgba(253,200,80,0.2)"; }}
            onMouseLeave={(e) => { e.currentTarget.style.background = "rgba(253,200,80,0.1)"; e.currentTarget.style.boxShadow = "none"; }}>
            VIEW ALL PIECES
          </button>
        </div>
      </section>

      {/* ETHOS */}
      <section style={{ background: COLORS.sand, color: COLORS.dusk, padding: "100px 40px", display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(260px, 1fr))", gap: 60, maxWidth: 1280, margin: "0 auto" }}>
        {[
          { icon: "🌿", title: "NATURAL ONLY", desc: "Every fabric sourced from the earth. Linen, cotton, rattan — nothing synthetic." },
          { icon: "🔢", title: "LIMITED RUNS", desc: "Each drop is numbered. When it's gone, it's gone. Forever." },
          { icon: "☀️", title: "MADE SLOW", desc: "Small-batch production. No shortcuts. Built to last more than one summer." },
        ].map((e, i) => (
          <div key={e.title} data-reveal data-reveal-delay={String(i)} style={{ textAlign: "center" }}>
            <div style={{ fontSize: 48, marginBottom: 16 }}>{e.icon}</div>
            <h3 style={{ fontSize: 13, letterSpacing: 4, marginBottom: 12 }}>{e.title}</h3>
            <p style={{ fontSize: 14, color: COLORS.clay, lineHeight: 1.6 }}>{e.desc}</p>
          </div>
        ))}
      </section>

      {/* FOUNDER'S MESSAGE */}
      <section style={{ background: COLORS.cream, color: COLORS.dusk, padding: "120px 24px", textAlign: "center", borderTop: `1px solid ${COLORS.clay}22` }}>
        <p data-reveal style={{ fontSize: 11, letterSpacing: 5, color: COLORS.terracotta, marginBottom: 24, textTransform: "uppercase" }}>✦ Founder's Message ✦</p>
        <h2 data-reveal data-reveal-delay="1" style={{ fontFamily: "'Georgia', serif", fontStyle: "italic", fontSize: 42, fontWeight: 400, marginBottom: 48, lineHeight: 1.2 }}>From Founder<br />to <em>YOU</em></h2>
        <div data-reveal data-reveal-delay="2" style={{ maxWidth: 620, margin: "0 auto", fontFamily: "'Georgia', serif", fontSize: 17, lineHeight: 1.9, color: COLORS.dusk, textAlign: "center" }}>
          <p style={{ marginBottom: 24 }}>I never wanted to create something loud.</p>
          <p style={{ marginBottom: 24, fontStyle: "italic", color: COLORS.clay }}>Just something that feels right —<br />like late afternoons by the sea, warm air, no plans, nowhere to rush.</p>
          <p style={{ marginBottom: 24 }}>This brand is about that feeling.</p>
          <p style={{ marginBottom: 24, fontStyle: "italic", color: COLORS.clay }}>Effortless. Quiet. Certain.</p>
          <p style={{ marginBottom: 24 }}>You don't wear it to stand out.<br />You wear it because it's already part of you.</p>
          <p style={{ marginBottom: 40, fontStyle: "italic", color: COLORS.clay }}>No noise. No pressure. Just time, place, and presence.</p>
          <div style={{ width: 60, height: 1, background: COLORS.terracotta, margin: "0 auto 24px" }} />
          <p style={{ fontSize: 12, letterSpacing: 4, color: COLORS.terracotta, fontFamily: "inherit", textTransform: "uppercase" }}>— IBIZZA CLUB</p>
        </div>
      </section>

      {/* NEWSLETTER */}
      <section style={{ background: COLORS.dusk, color: COLORS.sand, padding: "100px 40px", textAlign: "center" }}>
        <p data-reveal style={{ fontSize: 11, letterSpacing: 4, color: COLORS.gold, marginBottom: 16, textTransform: "uppercase" }}>JOIN THE CLUB</p>
        <h2 data-reveal data-reveal-delay="1" style={{ fontFamily: "'Georgia', serif", fontSize: 56, fontWeight: 400, marginBottom: 16 }}>First to know.<br /><em>First to drop.</em></h2>
        <p data-reveal data-reveal-delay="2" style={{ color: `${COLORS.sand}AA`, marginBottom: 40, fontSize: 14 }}>Exclusive drops, early access, and stories from the island.</p>
        <div data-reveal data-reveal-delay="3" style={{ display: "flex", maxWidth: 480, margin: "0 auto", gap: 8 }}>
          <input placeholder="@email.com" style={{ flex: 1, padding: "16px 20px", background: `${COLORS.dusk}33`, border: `1px solid ${COLORS.bleach}44`, color: COLORS.bleach, fontFamily: "inherit", fontSize: 13, outline: "none" }} />
          <button style={{ background: COLORS.terracotta, color: COLORS.bleach, border: "none", padding: "16px 32px", fontSize: 11, letterSpacing: 3, cursor: "pointer", fontFamily: "inherit" }}>JOIN</button>
        </div>
      </section>

      {/* FOOTER */}
      <footer style={{ background: "#0F0805", color: COLORS.sand, padding: "60px 40px", textAlign: "center" }}>
        <h3 style={{ fontFamily: "'Georgia', serif", fontSize: 32, letterSpacing: 6, marginBottom: 24 }}>IBIZZA CLUB</h3>
        <div style={{ display: "flex", justifyContent: "center", gap: 32, marginBottom: 32 }}>
          {["Instagram", "TikTok", "Pinterest"].map((s) => (
            <span key={s} style={{ fontSize: 11, letterSpacing: 3, color: `${COLORS.sand}AA`, textTransform: "uppercase", cursor: "pointer" }}>{s}</span>
          ))}
        </div>
        <p style={{ fontSize: 10, letterSpacing: 3, color: `${COLORS.sand}66` }}>© IBIZZA CLUB 2026 · IBIZA, ES</p>
      </footer>

      {cartOpen && <CartDrawer cart={cart} cartTotal={cartTotal} removeFromCart={removeFromCart} setCartOpen={setCartOpen} />}
      {toast && <Toast msg={toast} />}
      <GlobalStyles />
    </div>
  );
}
