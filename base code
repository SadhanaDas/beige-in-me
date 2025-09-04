import { useEffect } from "react";
import { motion, useScroll, useTransform } from "framer-motion";

// --- Faux data ---
const projects = [
  { id: 1, tag: "A · Brands", title: "Aloe Skincare", img: "https://picsum.photos/seed/brand1/1200/900" },
  { id: 2, tag: "B · Spaces", title: "Studio Remodel", img: "https://picsum.photos/seed/space1/1200/900" },
  { id: 3, tag: "C · Stories", title: "Issue 03: Play", img: "https://picsum.photos/seed/story1/1200/900" },
  { id: 4, tag: "A · Brands", title: "Kora Drinks", img: "https://picsum.photos/seed/brand2/1200/900" },
  { id: 5, tag: "B · Spaces", title: "Retail Pop‑Up", img: "https://picsum.photos/seed/space2/1200/900" },
  { id: 6, tag: "C · Stories", title: "Notes on Texture", img: "https://picsum.photos/seed/story2/1200/900" },
];

export default function App() {
  const { scrollYProgress } = useScroll();
  const y = useTransform(scrollYProgress, [0, 1], [0, -80]);

  useEffect(() => {
    document.title = "Portfolio of Work | Sadhana Das";
  }, []);

  return (
    <div className="min-h-screen bg-[#0d0d0c] text-[#f2efe7] selection:bg-white/10 selection:text-white">
      {/* Top bar */}
      <header className="sticky top-0 z-50 backdrop-blur supports-[backdrop-filter]:bg-[#0d0d0c]/60 border-b border-white/10">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <nav className="flex items-center justify-between h-14 text-sm">
            <div className="flex items-center gap-6 uppercase tracking-wide">
              <a href="#about" className="hover:opacity-70">About</a>
              <a href="#work" className="hover:opacity-70">Work</a>
              <a href="#play" className="hover:opacity-70">Play</a>
            </div>
            <a href="#contact" className="rounded-full border border-white/20 px-3 py-1 hover:bg-white hover:text-black transition">Work with me</a>
          </nav>
        </div>
      </header>

      {/* Hero */}
      <section className="relative overflow-hidden">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-20 md:py-28">
          <motion.h1 style={{ y }} className="text-[12vw] leading-[0.85] font-semibold tracking-tight">
            <span className="block">Multi</span>
            <span className="block">disciplinary</span>
            <span className="block">designer</span>
          </motion.h1>
          <p className="mt-6 max-w-2xl text-lg text-white/70">
            Designing for the future of tech, lifestyle, and experience — crafting brands, spaces, and stories that move fast, look legit, and drive revenue.
          </p>
        </div>
      </section>

      {/* Pill categories */}
      <section id="work" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-2 md:grid-cols-3 gap-3">
          {["A · Brands", "B · Spaces", "C · Stories"].map((pill) => (
            <motion.div
              key={pill}
              whileHover={{ y: -2 }}
              className="rounded-full border border-white/15 px-5 py-3 text-sm uppercase tracking-wide flex items-center justify-between">
              <span>{pill}</span>
              <span aria-hidden>→</span>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Projects grid */}
      <section className="mx-auto max-w-[94rem] px-4 sm:px-6 lg:px-8 mt-10">
        <div className="columns-1 sm:columns-2 lg:columns-3 gap-4 [column-fill:_balance]">
          {projects.map((p) => (
            <motion.article
              whileHover={{ scale: 0.995 }}
              key={p.id}
              className="mb-4 break-inside-avoid rounded-3xl overflow-hidden bg-white/5 border border-white/10">
              <div className="relative group">
                <img src={p.img} alt={p.title} className="w-full h-auto object-cover aspect-[4/3]" />
                <div className="absolute inset-0 bg-black/0 group-hover:bg-black/30 transition"></div>
                <div className="absolute left-4 bottom-4 right-4 flex items-center justify-between">
                  <span className="text-xs uppercase tracking-wide bg-black/60 rounded-full px-2 py-1">
                    {p.tag}
                  </span>
                  <span className="text-sm">↗</span>
                </div>
              </div>
              <div className="p-4 flex items-center justify-between">
                <h3 className="text-base font-medium">{p.title}</h3>
                <button className="text-xs uppercase tracking-wide rounded-full border border-white/20 px-3 py-1 hover:bg-white hover:text-black">Case</button>
              </div>
            </motion.article>
          ))}
        </div>
      </section>

      {/* Marquee CTA */}
      <section className="mt-16 border-y border-white/10 bg-white/5">
        <div className="py-6 overflow-hidden">
          <div className="animate-[marquee_18s_linear_infinite] whitespace-nowrap text-5xl md:text-7xl font-semibold">
            {Array.from({ length: 8 }).map((_, i) => (
              <span key={i} className="mx-6">build together? build together?</span>
            ))}
          </div>
        </div>
      </section>

      {/* About / Play */}
      <section id="about" className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16 grid md:grid-cols-5 gap-10">
        <div className="md:col-span-3 space-y-4">
          <h2 className="text-3xl font-semibold">Hi, I’m Sadhana Das.</h2>
          <p className="text-white/70 leading-relaxed">
            I partner with ambitious founders to design brands, websites, and product experiences. From early‑stage MVPs to polished launches, I help teams move faster with strategy‑backed design.
          </p>
          <div className="flex gap-3">
            <a href="#contact" className="rounded-full border border-white/20 px-4 py-2 hover:bg-white hover:text-black">Get talking</a>
            <a href="#play" className="rounded-full border border-white/20 px-4 py-2 hover:bg-white hover:text-black">Play</a>
          </div>
        </div>
        <div id="play" className="md:col-span-2">
          <div className="rounded-3xl border border-white/10 bg-white/5 p-5">
            <p className="text-sm uppercase tracking-wide text-white/60">Now Playing</p>
            <ul className="mt-3 space-y-2 text-sm text-white/80">
              <li>• Camera roll essays</li>
              <li>• Materic type studies</li>
              <li>• Prototyping with motion</li>
            </ul>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer id="contact" className="border-t border-white/10">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-10">
          <div className="flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
            <div>
              <p className="text-3xl md:text-4xl font-semibold">Let’s partner up.</p>
              <p className="text-white/70 mt-2">sadhana.das1227@gmail.com</p>
            </div>
            <div className="flex gap-4 text-sm uppercase tracking-wide">
              <a className="hover:opacity-70" href="https://www.linkedin.com/in/sadhana-das-4997851b9/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
              <a className="hover:opacity-70" href="https://in.pinterest.com/kristenstuart00/" target="_blank" rel="noopener noreferrer">Pinterest</a>
              <a className="hover:opacity-70" href="https://www.instagram.com/sadhnaa_das/" target="_blank" rel="noopener noreferrer">Instagram</a>
              <a className="hover:opacity-70" href="mailto:sadhana.das1227@gmail.com">Mail</a>
            </div>
          </div>
          <div className="mt-8 text-xs text-white/50 flex items-center justify-between">
            <p>© {new Date().getFullYear()} Sadhana Das</p>
            <p>Project Inside Out — template</p>
          </div>
        </div>
      </footer>

      <style>{`
        @keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%);} }
      `}</style>
    </div>
  );
}
