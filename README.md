# Alto-antojo-
Venta de budines caseros
// AltoAntojo.jsx // Sitio de una sola página para "Alto Antojo" — ventas de budines caseros. // Requiere: Tailwind CSS (o equivalente). Guardá este archivo como un componente React y renderizalo en tu app.

import React from "react";

const productos = [ { id: 1, nombre: "Budín clásico de vainilla", descripcion: "Suave, húmedo y aromático. Perfecto con un café por la tarde.", precio: "$600", img: "https://images.unsplash.com/photo-1542273917363-3b1817f69a2d?auto=format&fit=crop&w=800&q=60", }, { id: 2, nombre: "Budín de limón y semillas de amapola", descripcion: "Acidito y fresco, con glaseado casero.", precio: "$650", img: "https://images.unsplash.com/photo-1506368249639-73a05d6f6488?auto=format&fit=crop&w=800&q=60", }, { id: 3, nombre: "Budín de chocolate y nuez", descripcion: "Intenso, con trozos de nuez y una miga perfecta.", precio: "$700", img: "https://images.unsplash.com/photo-1541447271760-6c0b6a5f7f64?auto=format&fit=crop&w=800&q=60", }, ];

export default function AltoAntojo() { return ( <div className="min-h-screen bg-cream-50 text-gray-800 antialiased"> {/* Header */} <header className="bg-gradient-to-r from-amber-200 via-amber-100 to-rose-50 shadow-sm"> <div className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between"> <div className="flex items-center gap-4"> <div className="w-12 h-12 rounded-full bg-amber-300 flex items-center justify-center text-2xl font-bold">AA</div> <div> <h1 className="text-2xl font-extrabold tracking-tight">Alto Antojo</h1> <p className="text-xs opacity-80">Budines caseros — hechos con amor</p> </div> </div>

<nav className="hidden md:flex gap-6 items-center">
        <a href="#productos" className="hover:underline">Productos</a>
        <a href="#sobre-nosotros" className="hover:underline">Sobre nosotros</a>
        <a href="#galeria" className="hover:underline">Galería</a>
        <a href="#contacto" className="bg-amber-400 px-4 py-2 rounded-md shadow-sm hover:brightness-95">Encargar</a>
      </nav>

      <button className="md:hidden p-2 rounded-md">☰</button>
    </div>
  </header>

  {/* Hero */}
  <section className="bg-[url('https://images.unsplash.com/photo-1511689983-2b1a0f5f5c07?auto=format&fit=crop&w=1600&q=60')] bg-cover bg-center py-20">
    <div className="max-w-4xl mx-auto px-6 bg-white/60 backdrop-blur-sm rounded-2xl shadow-lg">
      <div className="p-8 text-center">
        <h2 className="text-4xl md:text-5xl font-extrabold">Alto Antojo</h2>
        <p className="mt-4 text-lg md:text-xl">Budines caseros, naturales y listos para conquistar tu paladar.
        Hechos cada día con ingrediente locales y cariño.</p>
        <div className="mt-6 flex justify-center gap-4">
          <a href="#productos" className="px-6 py-3 rounded-full bg-amber-400 font-semibold shadow">Ver productos</a>
          <a href="#contacto" className="px-6 py-3 rounded-full border border-amber-300 font-semibold">Hacer un pedido</a>
        </div>
      </div>
    </div>
  </section>

  {/* Productos */}
  <section id="productos" className="max-w-6xl mx-auto px-6 py-16">
    <div className="text-center mb-10">
      <h3 className="text-3xl font-bold">Nuestros budines</h3>
      <p className="mt-2 text-gray-600">Variedades diarias, siempre recién horneadas. Pedidos por encargo y por porciones.</p>
    </div>

    <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
      {productos.map(p => (
        <article key={p.id} className="rounded-xl overflow-hidden shadow-md bg-white">
          <img src={p.img} alt={p.nombre} className="w-full h-48 object-cover" />
          <div className="p-4">
            <h4 className="font-semibold text-lg">{p.nombre}</h4>
            <p className="mt-2 text-sm text-gray-600">{p.descripcion}</p>
            <div className="mt-4 flex items-center justify-between">
              <span className="font-bold">{p.precio}</span>
              <a href={`mailto:altoantojo@example.com?subject=Pedido%20-%20${encodeURIComponent(p.nombre)}`} className="px-3 py-2 rounded-md border border-amber-300 text-sm">Encargar</a>
            </div>
          </div>
        </article>
      ))}
    </div>

    <p className="mt-8 text-sm text-gray-500">¿Querés un sabor que no está en la lista? ¡Escribinos y lo hacemos a medida!</p>
  </section>

  {/* Sobre nosotros */}
  <section id="sobre-nosotros" className="bg-amber-50 py-12">
    <div className="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-8 items-center">
      <div>
        <h3 className="text-2xl font-bold">Nuestra historia</h3>
        <p className="mt-4 text-gray-700">Alto Antojo nació en la cocina de casa: recetas heredadas y experimentos hasta encontrar la miga perfecta.
        Priorizamos ingredientes locales, pocas unidades por tanda y atención personalizada.</p>

        <ul className="mt-4 space-y-2 text-gray-700">
          <li>✔ Horneado artesanal, sin preservantes.</li>
          <li>✔ Opciones para celíacos y variantes sin azúcar bajo pedido.</li>
          <li>✔ Entregas locales y retiro en el barrio.</li>
        </ul>
      </div>

      <div className="rounded-xl overflow-hidden shadow-md">
        <img src="https://images.unsplash.com/photo-1505751172876-fa1923c5c528?auto=format&fit=crop&w=900&q=60" alt="Cocina casera" className="w-full h-72 object-cover" />
      </div>
    </div>
  </section>

  {/* Galería */}
  <section id="galeria" className="max-w-6xl mx-auto px-6 py-12">
    <h3 className="text-2xl font-bold text-center">Galería</h3>
    <p className="text-center mt-2 text-gray-600">Un vistazo a algunas de nuestras tandas recientes.</p>

    <div className="mt-6 grid grid-cols-2 md:grid-cols-4 gap-4">
      <img src="https://images.unsplash.com/photo-1523987355523-c7b5b3f6a2f1?auto=format&fit=crop&w=800&q=60" alt="budin 1" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=800&q=60" alt="budin 2" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1512058564366-c9e3f3b1b0b9?auto=format&fit=crop&w=800&q=60" alt="budin 3" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1505250469679-203ad9ced0cb?auto=format&fit=crop&w=800&q=60" alt="budin 4" className="rounded-lg w-full h-40 object-cover" />
    </div>
  </section>

  {/* Contacto / Pedido */}
  <section id="contacto" className="bg-rose-50 py-12">
    <div className="max-w-4xl mx-auto px-6">
      <h3 className="text-2xl font-bold text-center">Hacé tu pedido</h3>
      <p className="text-center mt-2 text-gray-600">Completá el formulario o escribinos por WhatsApp / mail y te confirmamos disponibilidad.</p>

      <div className="mt-8 grid md:grid-cols-2 gap-6">
        <form className="bg-white p-6 rounded-lg shadow-md">
          <label className="block">
            <span className="text-sm font-medium">Nombre</span>
            <input className="mt-1 block w-full rounded-md border px-3 py-2" placeholder="Tu nombre" />
          </label>

          <label className="block mt-4">
            <span className="text-sm font-medium">Teléfono / WhatsApp</span>
            <input className="mt-1 block w-full rounded-md border px-3 py-2" placeholder="Ej: +54 9 11 1234 5678" />
          </label>

          <label className="block mt-4">
            <span className="text-sm font-medium">Mensaje / Pedido</span>
            <textarea className="mt-1 block w-full rounded-md border px-3 py-2" rows={4} placeholder="Ej: 1 budín de limón, fecha de entrega..." />
          </label>

          <div className="mt-4 flex gap-3">
            <button type="button" className="px-4 py-2 rounded-md bg-amber-400 font-semibold">Enviar</button>
            <a href="mailto:altoantojo@example.com" className="px-4 py-2 rounded-md border">Enviar por mail</a>
          </div>
        </form>

        <div className="p-6">
          <h4 className="font-semibold">Contacto directo</h4>
          <p className="mt-2 text-gray-700">WhatsApp: <a href="https://wa.me/5491112345678" className="text-amber-700">+54 9 11 1234 5678</a></p>
          <p className="mt-2 text-gray-700">Email: <a href="mailto:altoantojo@example.com" className="text-amber-700">altoantojo@example.com</a></p>

          <div className="mt-6">
            <h5 className="font-medium">Horarios</h5>
            <p className="text-sm text-gray-600 mt-2">Pedidos: Lunes a Sábado — confirmar 24h antes. Retiro en el barrio o entrega a convenir.</p>

            <h5 className="font-medium mt-4">Formas de pago</h5>
            <p className="text-sm text-gray-600 mt-2">Efectivo, transferencia bancaria o mercado pago (consultar link al confirmar).</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-gray-900 text-white py-8">
    <div className="max-w-6xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-4">
      <div>
        <strong>Alto Antojo</strong>
        <p className="text-sm text-gray-400">Budines caseros • Hecho con ingredientes locales</p>
      </div>

      <div className="text-sm text-gray-400">© {new Date().getFullYear()} Alto Antojo — Hecho con cariño</div>
    </div>
  </footer>
</div>

); }

// AltoAntojo.jsx // Sitio de una sola página para "Alto Antojo" — ventas de budines caseros. // Requiere: Tailwind CSS (o equivalente). Guardá este archivo como un componente React y renderizalo en tu app.

import React from "react";

const productos = [ { id: 1, nombre: "Budín clásico de vainilla", descripcion: "Suave, húmedo y aromático. Perfecto con un café por la tarde.", precio: "$600", img: "https://images.unsplash.com/photo-1542273917363-3b1817f69a2d?auto=format&fit=crop&w=800&q=60", }, { id: 2, nombre: "Budín de limón y semillas de amapola", descripcion: "Acidito y fresco, con glaseado casero.", precio: "$650", img: "https://images.unsplash.com/photo-1506368249639-73a05d6f6488?auto=format&fit=crop&w=800&q=60", }, { id: 3, nombre: "Budín de chocolate y nuez", descripcion: "Intenso, con trozos de nuez y una miga perfecta.", precio: "$700", img: "https://images.unsplash.com/photo-1541447271760-6c0b6a5f7f64?auto=format&fit=crop&w=800&q=60", }, ];

export default function AltoAntojo() { return ( <div className="min-h-screen bg-cream-50 text-gray-800 antialiased"> {/* Header */} <header className="bg-gradient-to-r from-amber-200 via-amber-100 to-rose-50 shadow-sm"> <div className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between"> <div className="flex items-center gap-4"> <div className="w-12 h-12 rounded-full bg-amber-300 flex items-center justify-center text-2xl font-bold">AA</div> <div> <h1 className="text-2xl font-extrabold tracking-tight">Alto Antojo</h1> <p className="text-xs opacity-80">Budines caseros — hechos con amor</p> </div> </div>

<nav className="hidden md:flex gap-6 items-center">
        <a href="#productos" className="hover:underline">Productos</a>
        <a href="#sobre-nosotros" className="hover:underline">Sobre nosotros</a>
        <a href="#galeria" className="hover:underline">Galería</a>
        <a href="#contacto" className="bg-amber-400 px-4 py-2 rounded-md shadow-sm hover:brightness-95">Encargar</a>
      </nav>

      <button className="md:hidden p-2 rounded-md">☰</button>
    </div>
  </header>

  {/* Hero */}
  <section className="bg-[url('https://images.unsplash.com/photo-1511689983-2b1a0f5f5c07?auto=format&fit=crop&w=1600&q=60')] bg-cover bg-center py-20">
    <div className="max-w-4xl mx-auto px-6 bg-white/60 backdrop-blur-sm rounded-2xl shadow-lg">
      <div className="p-8 text-center">
        <h2 className="text-4xl md:text-5xl font-extrabold">Alto Antojo</h2>
        <p className="mt-4 text-lg md:text-xl">Budines caseros, naturales y listos para conquistar tu paladar.
        Hechos cada día con ingrediente locales y cariño.</p>
        <div className="mt-6 flex justify-center gap-4">
          <a href="#productos" className="px-6 py-3 rounded-full bg-amber-400 font-semibold shadow">Ver productos</a>
          <a href="#contacto" className="px-6 py-3 rounded-full border border-amber-300 font-semibold">Hacer un pedido</a>
        </div>
      </div>
    </div>
  </section>

  {/* Productos */}
  <section id="productos" className="max-w-6xl mx-auto px-6 py-16">
    <div className="text-center mb-10">
      <h3 className="text-3xl font-bold">Nuestros budines</h3>
      <p className="mt-2 text-gray-600">Variedades diarias, siempre recién horneadas. Pedidos por encargo y por porciones.</p>
    </div>

    <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
      {productos.map(p => (
        <article key={p.id} className="rounded-xl overflow-hidden shadow-md bg-white">
          <img src={p.img} alt={p.nombre} className="w-full h-48 object-cover" />
          <div className="p-4">
            <h4 className="font-semibold text-lg">{p.nombre}</h4>
            <p className="mt-2 text-sm text-gray-600">{p.descripcion}</p>
            <div className="mt-4 flex items-center justify-between">
              <span className="font-bold">{p.precio}</span>
              <a href={`mailto:altoantojo@example.com?subject=Pedido%20-%20${encodeURIComponent(p.nombre)}`} className="px-3 py-2 rounded-md border border-amber-300 text-sm">Encargar</a>
            </div>
          </div>
        </article>
      ))}
    </div>

    <p className="mt-8 text-sm text-gray-500">¿Querés un sabor que no está en la lista? ¡Escribinos y lo hacemos a medida!</p>
  </section>

  {/* Sobre nosotros */}
  <section id="sobre-nosotros" className="bg-amber-50 py-12">
    <div className="max-w-5xl mx-auto px-6 grid md:grid-cols-2 gap-8 items-center">
      <div>
        <h3 className="text-2xl font-bold">Nuestra historia</h3>
        <p className="mt-4 text-gray-700">Alto Antojo nació en la cocina de casa: recetas heredadas y experimentos hasta encontrar la miga perfecta.
        Priorizamos ingredientes locales, pocas unidades por tanda y atención personalizada.</p>

        <ul className="mt-4 space-y-2 text-gray-700">
          <li>✔ Horneado artesanal, sin preservantes.</li>
          <li>✔ Opciones para celíacos y variantes sin azúcar bajo pedido.</li>
          <li>✔ Entregas locales y retiro en el barrio.</li>
        </ul>
      </div>

      <div className="rounded-xl overflow-hidden shadow-md">
        <img src="https://images.unsplash.com/photo-1505751172876-fa1923c5c528?auto=format&fit=crop&w=900&q=60" alt="Cocina casera" className="w-full h-72 object-cover" />
      </div>
    </div>
  </section>

  {/* Galería */}
  <section id="galeria" className="max-w-6xl mx-auto px-6 py-12">
    <h3 className="text-2xl font-bold text-center">Galería</h3>
    <p className="text-center mt-2 text-gray-600">Un vistazo a algunas de nuestras tandas recientes.</p>

    <div className="mt-6 grid grid-cols-2 md:grid-cols-4 gap-4">
      <img src="https://images.unsplash.com/photo-1523987355523-c7b5b3f6a2f1?auto=format&fit=crop&w=800&q=60" alt="budin 1" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?auto=format&fit=crop&w=800&q=60" alt="budin 2" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1512058564366-c9e3f3b1b0b9?auto=format&fit=crop&w=800&q=60" alt="budin 3" className="rounded-lg w-full h-40 object-cover" />
      <img src="https://images.unsplash.com/photo-1505250469679-203ad9ced0cb?auto=format&fit=crop&w=800&q=60" alt="budin 4" className="rounded-lg w-full h-40 object-cover" />
    </div>
  </section>

  {/* Contacto / Pedido */}
  <section id="contacto" className="bg-rose-50 py-12">
    <div className="max-w-4xl mx-auto px-6">
      <h3 className="text-2xl font-bold text-center">Hacé tu pedido</h3>
      <p className="text-center mt-2 text-gray-600">Completá el formulario o escribinos por WhatsApp / mail y te confirmamos disponibilidad.</p>

      <div className="mt-8 grid md:grid-cols-2 gap-6">
        <form className="bg-white p-6 rounded-lg shadow-md">
          <label className="block">
            <span className="text-sm font-medium">Nombre</span>
            <input className="mt-1 block w-full rounded-md border px-3 py-2" placeholder="Tu nombre" />
          </label>

          <label className="block mt-4">
            <span className="text-sm font-medium">Teléfono / WhatsApp</span>
            <input className="mt-1 block w-full rounded-md border px-3 py-2" placeholder="Ej: +54 9 11 1234 5678" />
          </label>

          <label className="block mt-4">
            <span className="text-sm font-medium">Mensaje / Pedido</span>
            <textarea className="mt-1 block w-full rounded-md border px-3 py-2" rows={4} placeholder="Ej: 1 budín de limón, fecha de entrega..." />
          </label>

          <div className="mt-4 flex gap-3">
            <button type="button" className="px-4 py-2 rounded-md bg-amber-400 font-semibold">Enviar</button>
            <a href="mailto:altoantojo@example.com" className="px-4 py-2 rounded-md border">Enviar por mail</a>
          </div>
        </form>

        <div className="p-6">
          <h4 className="font-semibold">Contacto directo</h4>
          <p className="mt-2 text-gray-700">WhatsApp: <a href="https://wa.me/5491112345678" className="text-amber-700">+54 9 11 1234 5678</a></p>
          <p className="mt-2 text-gray-700">Email: <a href="mailto:altoantojo@example.com" className="text-amber-700">altoantojo@example.com</a></p>

          <div className="mt-6">
            <h5 className="font-medium">Horarios</h5>
            <p className="text-sm text-gray-600 mt-2">Pedidos: Lunes a Sábado — confirmar 24h antes. Retiro en el barrio o entrega a convenir.</p>

            <h5 className="font-medium mt-4">Formas de pago</h5>
            <p className="text-sm text-gray-600 mt-2">Efectivo, transferencia bancaria o mercado pago (consultar link al confirmar).</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-gray-900 text-white py-8">
    <div className="max-w-6xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-4">
      <div>
        <strong>Alto Antojo</strong>
        <p className="text-sm text-gray-400">Budines caseros • Hecho con ingredientes locales</p>
      </div>

      <div className="text-sm text-gray-400">© {new Date().getFullYear()} Alto Antojo — Hecho con cariño</div>
    </div>
  </footer>
</div>

); }

