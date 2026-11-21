<div align="center">

# 🚀 Camila Coelho — Portfólio Profissional

**Portfólio moderno de Desenvolvedora Full Stack Júnior, focado em performance, animações fluidas e experiência interativa.**

[![Vercel Status](https://img.shields.io/badge/Status-Online-22c55e?style=for-the-badge&logo=vercel&logoColor=white)](https://camilafbc.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

[🌐 Acessar Portfólio Online](https://camilafbc.vercel.app/)

<br/>

<img width="100%" alt="Preview do Portfólio" src="https://raw.githubusercontent.com/camilafbc/portfolio/refs/heads/main/to_readme.png"/>

</div>

---

## 📌 Sobre o Projeto

Este repositório contém o código-fonte do meu portfólio pessoal. Desenvolvido do zero com as tecnologias mais recentes do ecossistema React/Next.js, ele reúne minha trajetória profissional, histórico de aprendizado contínuo, projetos full stack em destaque e canais diretos de contato.

O design foi concebido com uma estética _dark neon_, combinando microinterações refinadas, componentes visuais imersivos e acessibilidade em diferentes tamanhos de tela.

---

## 🛠️ Tecnologias & Ferramentas

### **Core & Framework**

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

### **Interface & Estilização**

![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Motion](https://img.shields.io/badge/Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Aceternity UI](https://img.shields.io/badge/Aceternity_UI-000000?style=for-the-badge&logo=react&logoColor=cyan)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=for-the-badge&logo=radix-ui&logoColor=white)
![Lucide Icons](https://img.shields.io/badge/Lucide_Icons-F56565?style=for-the-badge&logo=lucide&logoColor=white)

### **Infraestrutura & Qualidade**

![Vercel](https://img.shields.io/badge/Vercel_Hosting-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Vercel Analytics](https://img.shields.io/badge/Vercel_Analytics-000000?style=for-the-badge&logo=vercel&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## ✨ Funcionalidades & Destaques

- **🎨 Interface Moderna & Imersiva:** Efeitos visuais luminosos (_glows_), animações de entrada e transições suaves alimentadas por Motion e Aceternity UI.
- **🧭 Navegação Dinâmica:**
  - _Desktop:_ Navbar flutuante (_floating navbar_) com detecção de scroll.
  - _Mobile:_ Barra de navegação inferior com ícones intuitivos e scroll suave (_smooth scroll_).
- **📄 Download Inteligente de Currículo:** Download via `fetch` assíncrono com animação e feedback visual de progresso/carregamento ao usuário.
- **📱 Responsividade Precisa:** Ajustes utilizando unidades dinâmicas de viewport (`dvh`) e grid adaptável para smartphones, tablets e desktops.
- **📈 Linha do Tempo de Aprendizado:** Seção dedicada documentando marcos de evolução técnica (Docker, CI/CD, LLMs, WebSockets, testes, etc.).
- **📊 Analytics em Tempo Real:** Acompanhamento de tráfego, performance e visitantes integrado com Vercel Analytics.

---

## 🗂️ Estrutura de Pastas

```text
portfolio/
├── public/              # Ícones, imagens de projetos e assets estáticos
│   ├── icons/           # Ícones das stacks e redes sociais
│   └── projects/        # Imagens de preview dos projetos
├── src/
│   ├── app/             # Rotas e páginas (Next.js App Router)
│   │   ├── globals.css  # Estilos globais e tokens de tema
│   │   ├── layout.tsx   # Layout base com Analytics e fontes
│   │   └── page.tsx     # Página inicial consolidada
│   ├── components/      # Componentes modulares da aplicação
│   │   ├── hero/        # Seção de apresentação principal
│   │   ├── sobre/       # Trajetória, formação e experiência
│   │   ├── learning/    # Timeline de estudos e aprendizados
│   │   ├── projects/    # Vitrine de projetos e ProjectCard
│   │   ├── contact/     # Links de contato e redes sociais
│   │   ├── footer/      # Rodapé
│   │   └── ui/          # Componentes reutilizáveis (Aceternity / Shadcn)
│   ├── data/            # Dados desacoplados (projetos, timeline, links)
│   ├── lib/             # Variantes de animação e utilitários de classe
│   └── utils/           # Funções auxiliares (smooth scroll, etc.)
└── package.json         # Dependências e scripts do projeto
```

---

## 💻 Como Rodar o Projeto Localmente

### Pré-requisitos

Certifique-se de ter instalado em sua máquina:

- [Node.js](https://nodejs.org/) (versão 18 ou superior, recomendado 20+)
- Gerenciador de pacotes `npm`, `yarn` ou `pnpm`

### Passo a passo

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/camilafbc/portfolio.git
   cd portfolio
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Inicie o servidor de desenvolvimento:**

   ```bash
   npm run dev
   ```

4. **Acesse no navegador:**
   Abra [http://localhost:3000](http://localhost:3000) para visualizar o projeto.

---

## 🚀 Projetos Apresentados no Portfólio

| Projeto                                                                      | Descrição                                                                                        | Principais Stacks                                           |
| :--------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- | :---------------------------------------------------------- |
| **[Líber](https://github.com/camilafbc/full-liber-gerenciador-de-leituras)** | Gerenciador full stack de leituras com estantes, integração Google Books, JWT, Docker e CI/CD.   | Next.js, Node.js, Express, PostgreSQL, Prisma, Docker, Jest |
| **[PlanejAI](https://github.com/camilafbc/react-planejai)**                  | Planejador de metas financeiras com diagnóstico e recomendações geradas por IA (Google Gemini).  | React, TypeScript, Vite, Tailwind CSS, Gemini API           |
| **[Controle de Estoque](https://github.com/camilafbc/controle-estoque)**     | Sistema em uso real no SENAC para controle de estoque, relatórios analíticos e perfis de acesso. | Next.js, React, Prisma, PostgreSQL, Tailwind CSS            |

---

## 🎯 Perfil Profissional

Sou Desenvolvedora Full Stack Júnior na **Criare Tecnologia**, onde atuei inicialmente como estagiária e fui efetivada. Também sou estudante de Análise e Desenvolvimento de Sistemas pelo Unilavras e formada como Técnica em Desenvolvimento de Sistemas pelo SENAC.

Meu foco é atuar na criação de aplicações escaláveis e completas, combinando front-ends modernos com back-ends robustos e boas práticas de arquitetura.

---
