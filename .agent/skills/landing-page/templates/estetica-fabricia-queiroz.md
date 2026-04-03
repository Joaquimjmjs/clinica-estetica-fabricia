# Template Landing Page - Clínica de Estética Fabrícia Queiroz

> Baseado no modelo gerado pela skill web-page-creator

## Estrutura do Template

```
clinica-estetica/
├── index.html          (Template principal)
├── css/
│   └── style.css       (Estilos customizados)
├── js/
│   └── main.js         (Funcionalidades)
└── assets/
    └── images/         (Imagens do projeto)
```

## Código Base (index.html)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clínica Fabrícia Queiroz - Estética e Bem-estar</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Lato', 'Segoe UI', sans-serif;
        }

        :root {
            --primary: #D4A574;        /* Rose Gold */
            --primary-dark: #B8956E;
            --secondary: #C9A962;      /* Dourado */
            --accent: #E8B4B8;        /* Pêssego */
            --light: #FAFAFA;
            --dark: #2D2D2D;
            --gray: #6B6B6B;
            --white: #FFFFFF;
            --bg: #F5F5F5;
        }

        body {
            line-height: 1.6;
            color: var(--dark);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-dark);
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: var(--white);
            padding: 8rem 0 6rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.25rem;
            opacity: 0.9;
            max-width: 600px;
            margin: 0 auto 2rem;
        }

        .btn {
            display: inline-block;
            padding: 1rem 2rem;
            background: var(--white);
            color: var(--primary-dark);
            text-decoration: none;
            border-radius: 5px;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        .btn-primary {
            background: var(--primary-dark);
            color: var(--white);
        }

        .btn-primary:hover {
            box-shadow: 0 5px 20px rgba(184, 149, 110, 0.4);
        }

        /* Services Section */
        .services {
            padding: 5rem 0;
            background: var(--bg);
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            color: var(--dark);
            margin-bottom: 1rem;
        }

        .section-title p {
            color: var(--gray);
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s;
            text-align: center;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
        }

        .service-icon svg {
            width: 40px;
            height: 40px;
            fill: var(--white);
        }

        .service-card h3 {
            font-size: 1.5rem;
            color: var(--dark);
            margin-bottom: 1rem;
        }

        .service-card p {
            color: var(--gray);
        }

        /* About Section */
        .about {
            padding: 5rem 0;
            background: var(--white);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h2 {
            font-size: 2.5rem;
            color: var(--dark);
            margin-bottom: 1.5rem;
        }

        .about-text p {
            color: var(--gray);
            margin-bottom: 1.5rem;
        }

        .about-image {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: 10px;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Testimonials */
        .testimonials {
            padding: 5rem 0;
            background: var(--bg);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .testimonial-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }

        .testimonial-stars {
            color: var(--secondary);
            margin-bottom: 1rem;
        }

        .testimonial-text {
            color: var(--gray);
            font-style: italic;
            margin-bottom: 1rem;
        }

        .testimonial-author {
            font-weight: 600;
            color: var(--dark);
        }

        /* Contact Section */
        .contact {
            padding: 5rem 0;
            background: var(--white);
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .contact-form {
            background: var(--white);
            padding: 2.5rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: var(--dark);
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.8rem 1rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--primary);
        }

        .submit-btn {
            width: 100%;
            padding: 1rem;
            background: var(--primary-dark);
            color: var(--white);
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
        }

        .submit-btn:hover {
            background: var(--primary);
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: var(--white);
            padding: 3rem 0 1.5rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h4 {
            font-size: 1.2rem;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .footer-section p,
        .footer-section a {
            color: rgba(255,255,255,0.8);
            text-decoration: none;
            display: block;
            margin-bottom: 0.5rem;
        }

        .footer-section a:hover {
            color: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: rgba(255,255,255,0.6);
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .about-content {
                grid-template-columns: 1fr;
            }
            
            .about-image {
                height: 300px;
            }
            
            .nav-links {
                display: none;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <nav>
                <div class="logo">Fabrícia <span>Queiroz</span></div>
                <ul class="nav-links">
                    <li><a href="#tratamentos">Tratamentos</a></li>
                    <li><a href="#sobre">Sobre</a></li>
                    <li><a href="#depoimentos">Depoimentos</a></li>
                    <li><a href="#contato">Contato</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1>Beleza e Bem-estar em Primeiro Lugar</h1>
            <p>Descubra os melhores tratamentos estéticos para realçar sua beleza natural. Profissionais especializadas e tecnologia de ponta.</p>
            <a href="#contato" class="btn">Agendar Consulta</a>
        </div>
    </section>

    <section class="services" id="tratamentos">
        <div class="container">
            <div class="section-title">
                <h2>Nossos Tratamentos</h2>
                <p>Procedimentos modernos para todos os tipos de pele</p>
            </div>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </div>
                    <h3>Limpeza de Pele</h3>
                    <p>Remove impurezas e dead cells para uma pele mais saudável e radiante.</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </div>
                    <h3>Preenchimento Labial</h>
                    <p>Labios mais volumosos e definidos com resultados naturais.</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </div>
                    <h3>Botox</h3>
                    <p>Reduza rugas e linhas de expressão com segurança e naturalidade.</p>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </div>
                    <h3>Tratamento Facial</h3>
                    <p>Procedimentos personalizados para cada tipo de pele.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="about" id="sobre">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>Sobre a Fabrícia Queiroz</h2>
                    <p>Especialista em estética avançada com anos de experiência no mercado. Nossa missão é proporcionar beleza e bem-estar de forma segura e personalizada.</p>
                    <p>Utilizamos apenas produtos de alta qualidade e tecnologias modernas para garantir os melhores resultados.</p>
                    <a href="#contato" class="btn btn-primary">Agende sua Consulta</a>
                </div>
                <div class="about-image">
                    <!-- Imagem da profissional -->
                </div>
            </div>
        </div>
    </section>

    <section class="testimonials" id="depoimentos">
        <div class="container">
            <div class="section-title">
                <h2>O que dizem nossas clientes</h2>
                <p>Depoimentos de quem já transformou a beleza com a gente</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Adorei o atendimento! Profissionais muito competentes e ambiente aconchegante."</p>
                    <p class="testimonial-author">Maria Silva</p>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Meu preenchimento labial ficou perfeito! Muito natural, exatamente o que eu queria."</p>
                    <p class="testimonial-author">Ana Paula Santos</p>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Limpeza de pele Incredible! Minha pele nunca ficou tão lisinha. Recomendo demais!"</p>
                    <p class="testimonial-author">Juliana Oliveira</p>
                </div>
            </div>
        </div>
    </section>

    <section class="contact" id="contato">
        <div class="container">
            <div class="section-title">
                <h2>Agende sua Consulta</h2>
                <p>Estamos prontas para atender você</p>
            </div>
            <div class="contact-container">
                <form class="contact-form" onsubmit="event.preventDefault(); alert('Obrigado! Em breve entraremos em contato.');">
                    <div class="form-group">
                        <label for="nome">Nome Completo</label>
                        <input type="text" id="nome" name="nome" required placeholder="Seu nome">
                    </div>
                    <div class="form-group">
                        <label for="email">E-mail</label>
                        <input type="email" id="email" name="email" required placeholder="seu@email.com">
                    </div>
                    <div class="form-group">
                        <label for="telefone">WhatsApp</label>
                        <input type="tel" id="telefone" name="telefone" placeholder="(11) 99999-9999">
                    </div>
                    <div class="form-group">
                        <label for="servico">Tratamento de Interesse</label>
                        <select id="servico" name="servico">
                            <option value="">Selecione um tratamento</option>
                            <option value="limpeza">Limpeza de Pele</option>
                            <option value="preenchimento">Preenchimento Labial</option>
                            <option value="botox">Botox</option>
                            <option value="facial">Tratamento Facial</option>
                            <option value="outro">Outro</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="mensagem">Mensagem</label>
                        <textarea id="mensagem" name="mensagem" placeholder="Descreva seu objetivo..."></textarea>
                    </div>
                    <button type="submit" class="submit-btn">Enviar Mensagem</button>
                </form>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>Fabrícia Queiroz</h4>
                    <p>Beleza e bem-estar para você.</p>
                </div>
                <div class="footer-section">
                    <h4>Links Rápidos</h4>
                    <a href="#tratamentos">Tratamentos</a>
                    <a href="#sobre">Sobre</a>
                    <a href="#contato">Contato</a>
                </div>
                <div class="footer-section">
                    <h4>Contato</h4>
                    <p>(11) 99999-9999</p>
                    <p>contato@clinicafabriciaquez.com.br</p>
                    <p>São Paulo, SP</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2026 Clínica Fabrícia Queiroz. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>
</body>
</html>
```

## Como Usar

1. Copie o código acima para um arquivo `index.html`
2. Customize:
   - Altere os textos para corresponder à sua marca
   - Substitua as imagens placeholder
   - Adicione seus contatos reais
   - Configure o formulário para seu backend/email
3. Abra no navegador para testar

## Personalização

| Elemento | Onde Alterar |
|----------|--------------|
| Logo | `.logo` no CSS e no HTML |
| Cores | Variáveis CSS em `:root` |
| Imagens | Substitua os placeholders SVG |
| Formulário | Configure o `onsubmit` no JavaScript |
