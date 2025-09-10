# Portif-lio
Este repositório contém o código-fonte do meu site portfólio, criado para apresentar meus projetos, experiências profissionais e formas de contato. O objetivo é centralizar em um único espaço minha presença digital e facilitar o acesso de recrutadores, clientes e colegas de profissão.
export default function Portfolio() {
  export default function Portfolio() {
  return (
    <div className="min-h-screen bg-gray-100 text-gray-800">
      {/* Portifólio */}
      <nav className="bg-white shadow-md sticky top-0 z-50">
        <div className="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
          <h1 className="text-2xl font-bold">Meu Portfólio</h1>
          <ul className="flex gap-6 font-medium">
            <li><a href="#about" className="hover:text-blue-500">Sobre</a></li>
            <li><a href="#projects" className="hover:text-blue-500">Projetos</a></li>
            <li><a href="#contact" className="hover:text-blue-500">Contato</a></li>
          </ul>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="flex flex-col items-center justify-center text-center py-20 px-6 bg-gradient-to-r from-blue-500 to-indigo-600 text-white">
        <h2 className="text-4xl font-bold mb-4">Olá, eu sou o Hugo 👋</h2>
        <p className="text-lg max-w-2xl mb-6">
          Desenvolvedor focado em criar soluções modernas e intuitivas. 
          Este é meu portfólio, onde compartilho projetos e experiências.
        </p>
        <a
          href="#projects"
          className="bg-white text-blue-600 font-semibold px-6 py-3 rounded-2xl shadow hover:bg-gray-100"
        >
          Ver Projetos
        </a>
      </section>

      {/* About Section */}
      <section id="about" className="max-w-6xl mx-auto py-20 px-6">
        <h3 className="text-3xl font-bold mb-6 text-center">Sobre Mim</h3>
        <p className="text-lg leading-relaxed text-gray-700 text-center max-w-3xl mx-auto">
          Sou um desenvolvedor apaixonado por tecnologia, sempre buscando aprender novas ferramentas e criar soluções práticas. Tenho experiência com React, Node.js e bancos de dados modernos.
        </p>
      </section>

      {/* Projects Section */}
      <section id="projects" className="bg-gray-200 py-20 px-6">
        <div className="max-w-6xl mx-auto">
          <h3 className="text-3xl font-bold mb-10 text-center">Projetos</h3>
          <div className="grid md:grid-cols-3 gap-8">
            <div className="bg-white rounded-2xl shadow p-6 hover:shadow-lg transition">
              <h4 className="text-xl font-semibold mb-2">Movieh</h4>
              <p className="text-gray-600 mb-4">Site de filmes baseado na Netflix/HBOmax.</p>
              <a href="#" className="text-blue-500 font-medium hover:underline">Ver mais</a>
            </div>
            <div className="bg-white rounded-2xl shadow p-6 hover:shadow-lg transition">
              <h4 className="text-xl font-semibold mb-2">Servts</h4>
              <p className="text-gray-600 mb-4">App para prestadores de serviços baseado no Uber.</p>
              <a href="#" className="text-blue-500 font-medium hover:underline">Ver mais</a>
            </div>
            <div className="bg-white rounded-2xl shadow p-6 hover:shadow-lg transition">
              <h4 className="text-xl font-semibold mb-2">DailyHPro</h4>
              <p className="text-gray-600 mb-4">App para ajudar pessoas criar rotinas com apoio de IAs.</p>
              <a href="#" className="text-blue-500 font-medium hover:underline">Ver mais</a>
            </div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="max-w-6xl mx-auto py-20 px-6">
        <h3 className="text-3xl font-bold mb-6 text-center">Contato</h3>
        <p className="text-center mb-6 text-gray-700">
          Se quiser trocar uma ideia ou colaborar em projetos, entre em contato:
        </p>
        <div className="flex justify-center gap-6">
          <a href="mailto:hugrpf@hotmail.com" className="bg-blue-600 text-white px-6 py-3 rounded-2xl shadow hover:bg-blue-700">Email</a>
          <a href="www.linkedin.com/in/hugo-felipe-748b24242" target="_blank" className="bg-gray-800 text-white px-6 py-3 rounded-2xl shadow hover:bg-gray-900">LinkedIn</a>
          <a href="https://github.com/hfellin" target="_blank" className="bg-gray-700 text-white px-6 py-3 rounded-2xl shadow hover:bg-gray-800">GitHub</a>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-gray-400 py-6 text-center">
        <p>© {new Date(01/09).getFullYear(2025)} - Desenvolvido por Hugo</p>
      </footer>
    </div>
  )
}
