# Joe-muke
Business 
import React from "react";

export default function LandingPage() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      {/* Hero Section */}
      <section className="px-8 py-20 text-center bg-white shadow-sm">
        <h1 className="text-4xl font-bold mb-4">Maîtrise Canva et deviens Graphiste Pro</h1>
        <p className="text-lg max-w-2xl mx-auto mb-6">
          Une formation complète pour apprendre à créer des designs professionnels, même si tu pars de zéro.
        </p>
        <button className="px-6 py-3 bg-purple-600 text-white rounded-2xl text-lg shadow hover:bg-purple-700 transition">
          Rejoindre la formation
        </button>
      </section>

      {/* What You Will Learn */}
      <section className="px-8 py-16 max-w-5xl mx-auto">
        <h2 className="text-3xl font-bold mb-10 text-center">Ce que tu vas apprendre</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div className="p-6 bg-white rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">Canva de A à Z</h3>
            <p>Découvre tous les outils, effets, astuces et secrets d'un vrai graphiste.</p>
          </div>
          <div className="p-6 bg-white rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">Design Pro</h3>
            <p>Crée logos, flyers, posts Instagram, miniatures YouTube, et bien plus.</p>
          </div>
          <div className="p-6 bg-white rounded-2xl shadow">
            <h3 className="text-xl font-semibold mb-3">Vendre tes créations</h3>
            <p>Apprends à vendre tes templates sur Etsy, Gumroad et Canva Marketplace.</p>
          </div>
        </div>
      </section>

      {/* Bonuses */}
      <section className="px-8 py-16 bg-purple-50">
        <h2 className="text-3xl font-bold mb-6 text-center">Bonus Exclusifs</h2>
        <ul className="max-w-3xl mx-auto text-lg space-y-3">
          <li>✔ 50 palettes professionnelles</li>
          <li>✔ 120 combinaisons de polices</li>
          <li>✔ 30 templates prêts à l'emploi</li>
          <li>✔ Modèle de portfolio Canva inclus</li>
        </ul>
      </section>

      {/* Call to Action */}
      <section className="px-8 py-20 text-center">
        <h2 className="text-3xl font-bold mb-4">Prêt à devenir Graphiste Pro ?</h2>
        <p className="text-lg mb-6">Rejoins la formation aujourd'hui et transforme ton talent en compétences professionnelles.</p>
        <button className="px-8 py-4 bg-purple-600 text-white rounded-2xl text-xl shadow hover:bg-purple-700 transition">
          Accéder à la formation
        </button>
      </section>
    </div>
  );
}
