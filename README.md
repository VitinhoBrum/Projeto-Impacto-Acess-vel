# 🚀 Projeto Impacto Acessível

![Badge de Versão](https://img.shields.io/github/v/release/[SEU-USUARIO-GITHUB]/[SEU-REPOSITORIO])
![Badge de Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)
![Badge de Acessibilidade](https://img.shields.io/badge/WCAG%202.1-N%C3%ADvel%20AA-brightgreen)

> Breve descrição do projeto em uma ou duas linhas. O que ele faz e qual problema ele resolve.

Este repositório contém o código-fonte e a documentação da entrega final do projeto, consolidando práticas profissionais de versionamento, acessibilidade e otimização para produção.

**[Acesse o projeto em produção aqui]** ([COLE O LINK DO SEU DEPLOY AQUI])

---

## 📖 Sobre o Projeto

[Aqui você deve escrever uma descrição mais detalhada do projeto. Fale sobre o objetivo principal, a motivação por trás dele e o que ele entrega ao usuário. Mencione que ele foi desenvolvido como avaliação final da disciplina X.]

### ✨ Funcionalidades Principais

* **Funcionalidade 1:** [Descrição da funcionalidade. Ex: Sistema de login e registo.]
* **Funcionalidade 2:** [Descrição da funcionalidade. Ex: Dashboard de utilizador.]
* **Funcionalidade 3:** [Descrição da funcionalidade. Ex: Página de produtos interativa.]
* **Temas Acessíveis:** Implementação de modo claro, modo escuro e alto contraste.

### 🛠️ Tecnologias Utilizadas

* **Front-end:** [Ex: HTML5, CSS3, JavaScript ES6+, React, Vue...]
* **Otimização:** [Ex: Vite, Webpack, Minificação de CSS/JS, Compressão de Imagens (WebP)]
* **Versionamento:** Git, GitHub
* **Deploy:** [Ex: Vercel, Netlify, GitHub Pages]

---

## 🚀 Como Executar o Projeto Localmente

Siga estas instruções para obter uma cópia local do projeto em funcionamento para desenvolvimento e testes.

### Pré-requisitos

* [Ex: Node.js v18 ou superior]
* [Ex: npm ou yarn]
* Navegador Web Moderno

### Instalação e Execução

1.  Clone o repositório:
    ```sh
    git clone [https://github.com/](https://github.com/)[SEU-USUARIO-GITHUB]/[SEU-REPOSITORIO].git
    ```
2.  Navegue até o diretório do projeto:
    ```sh
    cd [SEU-REPOSITORIO]
    ```
3.  [Se aplicável] Instale as dependências:
    ```sh
    npm install
    ```
4.  [Se aplicável] Inicie o servidor de desenvolvimento:
    ```sh
    npm run dev
    ```
5.  Abra `http://localhost:[SUA-PORTA]` no seu navegador.

---

## ♿ Acessibilidade (WCAG 2.1 Nível AA)

Este projeto foi desenvolvido com um forte compromisso com a acessibilidade digital, garantindo conformidade com o Nível AA das diretrizes WCAG 2.1.

* **Estrutura Semântica:** O HTML foi estruturado semanticamente para otimizar a navegação por leitores de tela.
* **Navegação por Teclado:** Todos os elementos interativos são totalmente acessíveis e focáveis usando a tecla `Tab`, seguindo uma ordem lógica de navegação.
* **Contraste de Cores:** A paleta de cores foi rigorosamente verificada para garantir um contraste mínimo de `4.5:1` para texto normal.
* **Suporte a Leitores de Tela:** Atributos ARIA (Accessible Rich Internet Applications) foram utilizados para fornecer contexto adicional a componentes dinâmicos e garantir uma experiência de uso completa.
* **Temas Acessíveis:** O projeto inclui um **Modo Escuro** e um modo de **Alto Contraste** para atender a diferentes necessidades visuais, ambos testados para acessibilidade.

---

## 📈 Controle de Versão e Estratégia de Branching

Este projeto utiliza um fluxo de trabalho profissional para o controle de versão.

### Commits Semânticos

O histórico de commits segue o padrão **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)**. Isso garante um histórico limpo e legível, facilitando a automação de *releases*.

*Exemplos:*
* `feat: implementa modo escuro`
* `fix(nav): corrige ordem de tabulação no menu`
* `docs: atualiza README com instruções de deploy`
* `refactor: otimiza função de cálculo`

### Estratégia de Branching (GitFlow)

Utilizamos uma estratégia de branching baseada no GitFlow para organizar o desenvolvimento:

* `main`: Contém o código de produção estável (releases). Ninguém envia código diretamente para esta branch.
* `develop`: Branch principal de desenvolvimento. Integra todas as *features* concluídas.
* `feature/...`: Branches criadas a partir da `develop` para desenvolver novas funcionalidades (Ex: `feature/login-form`).
* `release/...`: Branches temporárias para preparar um novo lançamento de produção.
* `hotfix/...`: Branches criadas a partir da `main` para corrigir bugs críticos em produção.

---

## 📄 Licença

Distribuído sob a Licença MIT. Veja `LICENSE.md` (se você tiver um) para mais informações.

## 🧑‍💻 Autor

**Vitor Brum Ramos**

* GitHub: @VitinhoBrum
* LinkedIn: https://www.linkedin.com/in/vitor-brum-ramos-661586373
