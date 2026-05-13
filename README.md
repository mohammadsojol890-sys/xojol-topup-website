# xojol-topup-website
Free Fire Diamond Top Up Website by XOJOL TOP UP
export default function XojolTopUp() {
  const products = [
    {
      title: "Free Fire Diamonds",
      image: "https://images.unsplash.com/photo-1542751110-97427bbecf20?q=80&w=1200&auto=format&fit=crop",
      price: "৳85"
    },
    {
      title: "EVO Access",
      image: "https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=1200&auto=format&fit=crop",
      price: "৳120"
    },
    {
      title: "Weekly Membership",
      image: "https://images.unsplash.com/photo-1547394765-185e1e68f34e?q=80&w=1200&auto=format&fit=crop",
      price: "৳160"
    },
    {
      title: "Level Up Pass",
      image: "https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?q=80&w=1200&auto=format&fit=crop",
      price: "৳250"
    }
  ];

  return (
    <div className="min-h-screen bg-black text-white">
      {/* Navbar */}
      <header className="flex items-center justify-between px-8 py-5 border-b border-zinc-800 bg-zinc-950 sticky top-0 z-50">
        <div className="flex items-center gap-3">
          <div className="w-10 h-10 rounded-2xl bg-orange-500 flex items-center justify-center font-bold text-lg shadow-lg">
            X
          </div>
          <div>
            <h1 className="text-2xl font-bold tracking-wide">XOJOL TOP UP</h1>
            <p className="text-xs text-zinc-400">Gaming Diamond Store</p>
          </div>
        </div>

        <nav className="hidden md:flex gap-8 text-sm font-medium">
          <a href="#home" className="hover:text-orange-400 transition">Home</a>
          <a href="#games" className="hover:text-orange-400 transition">Games</a>
          <a href="#offers" className="hover:text-orange-400 transition">Offers</a>
          <a href="#contact" className="hover:text-orange-400 transition">Contact</a>
        </nav>

        <button className="bg-orange-500 hover:bg-orange-600 transition px-5 py-2 rounded-xl font-semibold shadow-lg">
          Login
        </button>
      </header>

      {/* Hero */}
      <section
        id="home"
        className="relative overflow-hidden"
      >
        <div
          className="absolute inset-0 bg-cover bg-center opacity-30"
          style={{
            backgroundImage:
              "url('https://images.unsplash.com/photo-1511882150382-421056c89033?q=80&w=1600&auto=format&fit=crop')"
          }}
        />

        <div className="relative px-8 py-24 md:py-36 max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <span className="bg-orange-500/20 text-orange-400 px-4 py-2 rounded-full text-sm border border-orange-500/40">
              Instant Gaming Top Up
            </span>

            <h2 className="text-5xl md:text-7xl font-black mt-6 leading-tight">
              BUY FREE FIRE <span className="text-orange-500">DIAMONDS</span>
            </h2>

            <p className="text-zinc-300 mt-6 text-lg leading-8 max-w-xl">
              Fast, secure and trusted gaming top up platform for Free Fire players. Recharge diamonds instantly with bKash, Nagad and Rocket.
            </p>

            <div className="flex gap-4 mt-8 flex-wrap">
              <button className="bg-orange-500 hover:bg-orange-600 transition px-7 py-4 rounded-2xl font-bold text-lg shadow-xl">
                Top Up Now
              </button>

              <button className="border border-zinc-700 hover:border-orange-500 hover:text-orange-400 transition px-7 py-4 rounded-2xl font-semibold">
                View Offers
              </button>
            </div>
          </div>

          <div className="relative flex justify-center">
            <img
              src="https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=1200&auto=format&fit=crop"
              alt="Gaming"
              className="rounded-3xl shadow-2xl border border-zinc-800 w-full max-w-xl object-cover h-[500px]"
            />

            <div className="absolute -bottom-6 bg-zinc-900 border border-zinc-700 rounded-2xl p-5 shadow-2xl backdrop-blur-md">
              <p className="text-zinc-400 text-sm">Trusted by</p>
              <h3 className="text-3xl font-black text-orange-400">50K+ Gamers</h3>
            </div>
          </div>
        </div>
      </section>

      {/* Products */}
      <section id="games" className="px-8 py-20 max-w-7xl mx-auto">
        <div className="flex items-center justify-between mb-10 flex-wrap gap-4">
          <div>
            <h2 className="text-4xl font-black">Popular Top Ups</h2>
            <p className="text-zinc-400 mt-2">Best selling Free Fire products</p>
          </div>

          <button className="border border-zinc-700 hover:border-orange-500 px-5 py-3 rounded-xl transition">
            View All
          </button>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          {products.map((item, index) => (
            <div
              key={index}
              className="bg-zinc-900 border border-zinc-800 rounded-3xl overflow-hidden hover:-translate-y-2 transition duration-300 shadow-xl"
            >
              <img
                src={item.image}
                alt={item.title}
                className="h-52 w-full object-cover"
              />

              <div className="p-6">
                <h3 className="text-2xl font-bold">{item.title}</h3>
                <div className="flex items-center justify-between mt-6">
                  <span className="text-orange-400 text-2xl font-black">
                    {item.price}
                  </span>

                  <button className="bg-orange-500 hover:bg-orange-600 transition px-5 py-2 rounded-xl font-semibold">
                    Buy
                  </button>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* Payment */}
      <section id="offers" className="bg-zinc-950 border-y border-zinc-800 py-20 px-8">
        <div className="max-w-7xl mx-auto grid md:grid-cols-3 gap-8">
          <div className="bg-zinc-900 rounded-3xl p-8 border border-zinc-800">
            <h3 className="text-3xl font-black mb-4">bKash</h3>
            <p className="text-zinc-400 leading-7">
              Fast and secure payment system with instant confirmation.
            </p>
          </div>

          <div className="bg-zinc-900 rounded-3xl p-8 border border-zinc-800">
            <h3 className="text-3xl font-black mb-4">Nagad</h3>
            <p className="text-zinc-400 leading-7">
              Easy mobile banking payment support for all users.
            </p>
          </div>

          <div className="bg-zinc-900 rounded-3xl p-8 border border-zinc-800">
            <h3 className="text-3xl font-black mb-4">Rocket</h3>
            <p className="text-zinc-400 leading-7">
              Quick recharge system with 24/7 transaction support.
            </p>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer
        id="contact"
        className="px-8 py-12 border-t border-zinc-800 text-center"
      >
        <h2 className="text-3xl font-black text-orange-500">XOJOL TOP UP</h2>
        <p className="text-zinc-500 mt-3">
          Trusted Free Fire Diamond Recharge Platform
        </p>

        <div className="flex justify-center gap-6 mt-8 text-zinc-400 flex-wrap">
          <a href="#">Facebook</a>
          <a href="#">Discord</a>
          <a href="#">Telegram</a>
          <a href="#">YouTube</a>
        </div>

        <p className="text-zinc-600 mt-10 text-sm">
          © 2026 XOJOL TOP UP. All Rights Reserved.
        </p>
      </footer>
    </div>
  );
}
