# LocH — Design de Interface (TP3 · IHC)

**Disciplina:** Interação Humano-Computador (IHC)  
**Instituição:** Universidade Federal do Amazonas (UFAM) — ICET (Itacoatiara/AM)  
**Professor:** Prof. Dr. Andrey Rodrigues  

---

## Sobre o Projeto

O **LocH** é um aplicativo desenvolvido para ajudar pessoas — especialmente estudantes universitários em Itacoatiara (AM) — a encontrar e anunciar imóveis para aluguel mensal (casas, apartamentos, kitnets e quartos). O design da interface dá continuidade às pesquisas, HTAs, diagramas MoLIC e *sketches* elaborados na etapa anterior (TP2), priorizando a qualidade de uso, a clareza de custos (valor total mensal e itens inclusos), a localização em relação à UFAM e a acessibilidade.

### Principais características da interface
- **Perfis atendidos:** Locatário (busca, favoritos, chat, agendamento de visitas e solicitações) e Locador (cadastro de imóveis em etapas, gerenciamento de anúncios/rascunhos e solicitações recebidas).
- **Identidade visual:** Clima acolhedor e moderno com inspiração amazônica (paleta verde `#00C68E` / `#3DCC8E`, painel em formato de folha e cantos arredondados).
- **Temas e acessibilidade:** Suporte aos temas **claro** e **escuro**, contraste de textos em conformidade com o nível **WCAG AA** (maioria em AAA), alvos de toque de 48 px ou mais, ajuste de fonte com prévia e comunicação redundante de estados (cor, ícone e texto).
- **Tipografia e ícones:** Fontes **Poppins** (títulos, botões e preços) e **Nunito** (corpo de texto e rótulos), combinadas à biblioteca **Material Symbols Outlined** (peso 400).

---

## Protótipo Interativo (Figma)

O protótipo navegável foi desenvolvido no Figma Design com transições, interações e o fluxo de *onboarding* organizado separadamente:

- **Fluxo de Onboarding (tutorial inicial):** [Acessar onboarding no Figma](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=6-4493&p=f&t=9IuetM505qzERbq0-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=6%3A4493&show-proto-sidebar=1)
- **Protótipo Interativo (Tema Claro):** [Acessar protótipo no tema claro](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=11-14377&t=XMg6TUHCGgVUctP1-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=11%3A14377&show-proto-sidebar=1)
- **Protótipo Interativo (Tema Escuro):** [Acessar protótipo no tema escuro](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=11-14440&t=AmQtor6cNzUamwzw-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=11%3A14440&show-proto-sidebar=1)
---

## Organização do Repositório

A estrutura do projeto segue a organização sugerida no enunciado do trabalho:

```text
TP3-IHC/
└── design-interface/
    ├── 1-mural-de-inspiracao/   → Referências visuais, identidade, nome e logotipo
    ├── 2-paleta-tipografia/     → Paleta de cores (claro/escuro), WCAG e tipografia
    ├── 3-icones-ilustracoes/    → Estilo visual, mapeamento de ícones e comunicabilidade
    ├── 4-design-final/          → Telas exportadas, relação com TP2 e links do protótipo
    ├── 5-microinteracoes/       → GIFs e explicações das microanimações da interface
    └── 6-heuristicas-ux/        → Avaliação completa (10 heurísticas, acessibilidade e UX)
```

### Índice da Documentação

| Etapa | Pasta | Conteúdo principal |
|---|---|---|
| **1. Mural de Inspiração** | [`design-interface/1-mural-de-inspiracao/`](./design-interface/1-mural-de-inspiracao/) | Referências (Booking.com, Airbnb, Material Design 3 e natureza amazônica), clima desejado, nome e conceito do logotipo **LocH**. |
| **2. Paleta e Tipografia** | [`design-interface/2-paleta-tipografia/`](./design-interface/2-paleta-tipografia/) | Paleta-base e tokens para temas claro/escuro, psicologia das cores, testes de contraste no WebAIM (WCAG) e escala tipográfica (Poppins e Nunito). |
| **3. Ícones e Ilustrações** | [`design-interface/3-icones-ilustracoes/`](./design-interface/3-icones-ilustracoes/) | Padrão Material Symbols Outlined vs. preenchido, mapeamento de ícones, consistência semântica, justificativa de comunicabilidade e decisão sobre ilustrações. |
| **4. Design Final** | [`design-interface/4-design-final/`](./design-interface/4-design-final/) | Alinhamento com o TP2 (pesquisa, HTAs e MoLIC), links do protótipo no Figma, capturas dos principais fluxos, signos metalinguísticos e coerência visual. |
| **5. Microinterações** | [`design-interface/5-microinteracoes/`](./design-interface/5-microinteracoes/) | Demonstração em GIFs de 5 microinterações: alternância claro/escuro, barra expansível de emergência, botão Continuar, deslizamento lateral e alternância Lista/Mapa. |
| **6. Heurísticas e UX** | [`design-interface/6-heuristicas-ux/`](./design-interface/6-heuristicas-ux/) | Avaliação detalhada das 10 heurísticas de Jakob Nielsen nos fluxos de locatário e locador, tabela consolidada, acessibilidade e comunicabilidade. |

---

## Equipe

- **Matheus Azevedo Dino Sousa**
- **Felipe Gabriel dos Santos Silva**
- **Jorge Victor Lima de Oliveira**
- **Lucia Vitória dos Santos Menezes**
- **João Henrique de Souza Barros**
- **Rhuan Felipe Neves Sena**

---

## Referências

- Material Design 3 — [m3.material.io](https://m3.material.io/)
- Material Symbols — [fonts.google.com/icons](https://fonts.google.com/icons)
- Google Fonts (Poppins e Nunito) — [fonts.google.com](https://fonts.google.com/)
- WebAIM Contrast Checker — [webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/)
- Nielsen, J. *10 Usability Heuristics for User Interface Design*.
- De Souza, C. S. *The Semiotic Engineering of Human-Computer Interaction*.
- W3C. *Web Content Accessibility Guidelines (WCAG) 2.x*.
- Figma para a elaboração das telas e o protótipo — [figma.com](https://figma.com)
- Claude e Gemini — Organização do repositório e revisão textual 

## Declaração de uso de IA

Ferramentas de inteligência artificial foram utilizadas como apoio na revisão textual e organização do repositório. Todas as decisões de design, a prototipação interativa no Figma e a validação final do conteúdo foram decisões da equipe e quaisquer ações feitas ou geradas por IA foram brevemente conferidas pela equipe.
