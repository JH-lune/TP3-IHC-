# LocH Design Final

**TP3 · Design de Interface · Interação Humano-Computador (IHC)**

## 1. Introdução

O design final do LocH desenvolve a solução definida no TP2 a partir da
pesquisa, dos HTAs, dos diagramas MoLIC e dos sketches. Esta
documentação apresenta a relação entre pesquisa e interface, as
heurísticas de Nielsen, a comunicabilidade, a coerência visual e a
acessibilidade.

## 2. Relação com o TP2

| Decisão de design | Evidência da pesquisa | Reflexo observado |
|---|---|---|
| Destacar o custo total | 9 de 13 comparam pelo total mensal | Cards com valor total e detalhes de aluguel + encargos |
| Facilitar a localização | 12 de 13 consideram endereço e mapa importantes | Alternância Lista/Mapa e distância da UFAM |
| Exibir fotos dos cômodos | 11 de 13 consideram todas as fotos indispensáveis | Galeria de fotos nos detalhes |
| Informar disponibilidade | 8 de 13 descobriram a indisponibilidade só após contato | Fluxo de interesse, chat e solicitações com status |
| Considerar acessibilidade | Entrevista que fundamentou a persona Thiago | Etapa de acessibilidade no cadastro do locatário |

**Correspondência com HTAs e MoLIC:**

| Fluxo | HTA | Telas presentes nas capturas |
|---|---|---|
| Perfil do locatário | HTA 1 | Conta, código, acesso, dados, preferências, acessibilidade e perfil criado |
| Busca | HTA 4 | Lista/Mapa e detalhes do imóvel |
| Aluguel | HTA 5 | Interesse, chat, agendamento e solicitações |

*Nota: os fluxos do locador (HTA 2 e cadastro de imóvel) também estão contemplados no protótipo interativo no Figma; as capturas selecionadas neste documento priorizam a jornada principal do locatário.*

## 3. Protótipo interativo

**Link do projeto do LocH** [Acessar o projeto no Figma](https://www.figma.com/design/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=0-1&p=f&t=IOCfwOJ5obiybzxv-0)

**Link do protótipo do onboarding:** [Acessar protótipo de onboarding](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=6-4493&p=f&t=9IuetM505qzERbq0-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=6%3A4493&show-proto-sidebar=1)

**Link do protótipo (claro):** [Acessar protótipo no tema claro](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=11-14377&t=XMg6TUHCGgVUctP1-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=11%3A14377&show-proto-sidebar=1)

**Link do protótipo (escuro):** [Acessar protótipo no tema escuro](https://www.figma.com/proto/A2EmRwMBofyqvxjWCSVBf2/LocH---Prot%C3%B3tipo-Interativo?node-id=11-14440&t=IIlZmOpFDnWyk03v-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=11%3A14440&show-proto-sidebar=1)

O protótipo do LocH foi desenvolvido no Figma com os fluxos de navegação e as interações previstos para a solução, incluindo o fluxo de tutorial (*onboarding*) organizado separadamente para permitir a visualização completa de sua sequência de telas e interações. Embora as imagens apresentadas neste documento sejam capturas estáticas utilizadas para ilustrar as telas, o protótipo possui as transições e alterações correspondentes, permitindo visualizar a navegação entre as etapas e o comportamento dos elementos da interface.

| Fluxo | Sequência de navegação |
|---|---|
| Onboarding (fluxo separado) | Boas-vindas → busca → mapa/favoritos → visita → anúncio |
| Perfil do locatário | Conta → código → acesso → dados → preferências → acessibilidade → perfil criado |
| Busca | Lista/Mapa → detalhes → favoritar |
| Aluguel | Detalhes → chat → agendar visita → solicitações |
| Tema claro/escuro | Botão inicial e seção Aparência no perfil |
| Perfil do locador e cadastro de imóvel | Fluxo de apresentação do anúncio e cadastro de imóvel |

As capturas deste documento servem como registro visual das telas, enquanto o protótipo interativo no Figma permite explorar os fluxos e as interações desenvolvidas.

-----------------------------------------------------------------------------

## 4. Telas do design final

-   **Onboarding:** boas-vindas e quatro telas sobre busca,
    mapa/favoritos, visita e anúncio.
-   **Perfil do locatário:** acesso por e-mail, celular ou Google;
    verificação por código; criação de usuário e senha; dados,
    preferências e acessibilidade.
-   **Busca e detalhes:** filtros por bairro, preço e tipo; visualização
    em lista ou mapa; valor total e itens inclusos.
-   **Aluguel:** chat com o locador, agendamento presencial ou por vídeo
    e solicitações com diferentes estados.
-   **Perfil:** aparência, acessibilidade, dados pessoais, preferências
    de busca e opção de sair da conta.

As capturas a seguir representam cada fluxo.


<p align="center">
  <img src="./img/onboarding-busca.png" alt="Tela de onboarding que apresenta filtros e cartões de imóveis" width="320">
</p>

<p align="center"><em>Figura 1 — Onboarding: apresentação da busca e das informações principais.</em></p>



<p align="center">
  <img src="./img/busca-imoveis.png" alt="Tela de busca com filtros, alternância entre lista e mapa e cartões de imóveis" width="320">
</p>

<p align="center"><em>Figura 2 — Busca de imóveis: filtros, localização, distância da UFAM e valor mensal.</em></p>



<p align="center">
  <img src="./img/detalhes-imovel.png" alt="Tela de detalhes com valor mensal, encargos, serviços incluídos e ações" width="320">
</p>

<p align="center"><em>Figura 3 — Detalhes do imóvel: hierarquia das informações e ações disponíveis.</em></p>



<p align="center">
  <img src="./img/agendamento-visita.png" alt="Tela de agendamento com modalidade, data, horário e aviso de indisponibilidade" width="320">
</p>

<p align="center"><em>Figura 4 — Agendamento: seleção de modalidade, data e horário.</em></p>



<p align="center">
  <img src="./img/solicitacoes.png" alt="Tela de solicitações com filtros e diferentes estados de andamento" width="320">
</p>

<p align="center"><em>Figura 5 — Solicitações: acompanhamento visual dos estados do processo.</em></p>

## 5. Heurísticas de Nielsen

### H1 - Visibilidade do estado do sistema

**Evidências:** etapa e barra de progresso, tempo para reenviar código,
contagem de fotos e resultados, status das solicitações e validação de
senha/nome de usuário.\
**Contribuição:** informa onde o usuário está e o que está acontecendo.

### H2 - Correspondência entre o sistema e o mundo real

**Evidências:** "Valor total mensal", "Aluguel + encargos", "Moro aqui",
"Moro em outra cidade", distância da UFAM, visita presencial/por vídeo,
"kitnet" e "locador".\
**Contribuição:** utiliza termos familiares a quem procura moradia em
Itacoatiara.

### H3 - Controle e liberdade do usuário

**Evidências:** voltar, pular onboarding, cancelar cadastro ou
solicitação, alterar e-mail e entrar em uma conta existente.\
**Contribuição:** oferece saídas e permite rever etapas.

### H4 - Consistência e padronização

**Evidências:** botões verdes em formato de pílula, cabeçalhos
padronizados, navegação inferior, chips, ícones contornados/preenchidos
e tipografia Poppins/Nunito.\
**Contribuição:** permite aprender um padrão e reutilizá-lo nas telas.

### H5 - Prevenção de erros

**Evidências:** requisitos de senha, disponibilidade do nome de usuário,
exemplos de formato para CPF/data, aviso sobre envio do código, e-mail
mascarado, horários indisponíveis desabilitados e confirmação após
escolher modalidade, data e horário.\
**Contribuição:** ajuda a evitar erros antes do envio.

### H6 - Reconhecimento em vez de memorização

**Evidências:** filtros visíveis, resumo do imóvel no chat e no
agendamento, chips de serviços inclusos, rótulos na navegação e seleção
anterior visível.\
**Contribuição:** reduz a necessidade de guardar informações de memória.

### H7 - Flexibilidade e eficiência de uso

**Evidências:** acesso por Google, e-mail ou celular; alternância
Lista/Mapa; atalhos no chat; opção de pular; botão de demonstrar
interesse; tema Sistema e ajustes de acessibilidade.\
**Contribuição:** oferece caminhos diferentes para realizar tarefas.

### H8 - Design estético e minimalista

**Evidências:** uma decisão por tela nas etapas do perfil, espaços em
branco, ausência de ilustrações decorativas e seções expansíveis.\
**Contribuição:** mantém o foco em valor, localização e fotos.

### H9 - Reconhecimento, diagnóstico e recuperação de erros

**Evidências parciais:** feedback dos requisitos de senha, opção de
alterar e-mail e reenvio de código.\
**Limitação:** não há telas de erro para CPF inválido, código incorreto
ou senhas diferentes. A heurística está parcialmente atendida.

### H10 - Ajuda e documentação

**Evidências:** onboarding e textos de apoio sobre contato de
emergência, horários indisponíveis e aparência; prévia de texto nas
configurações de acessibilidade.\
**Contribuição:** oferece orientação no contexto da tarefa.

## 6. Comunicabilidade e signos metalinguísticos

Signos metalinguísticos são elementos que explicam o funcionamento do
sistema e orientam o usuário.

| Signo | Exemplo | O que comunica |
|---|---|---|
| Cor | Verde, âmbar e vermelho | Ativo/sucesso, pendência e erro/cancelamento |
| Ícone + texto | Relógio + "Em análise"; check + "Proposta aprovada" | Estado da solicitação |
| Progresso | "Etapa 3 de 4" e barras de status | Posição e andamento |
| Orientação | "Enviaremos um código de verificação" | Próxima ação do sistema |
| Justificativa | Explicação sobre contato de emergência | Motivo da solicitação do dado |
| Serviços | Água, internet e energia | Itens incluídos no valor |
| Próxima ação | "Prosseguir para assinatura" | Etapa seguinte do aluguel |

A mensagem que o design busca transmitir é que o LocH permite encontrar
ou anunciar moradia com clareza de custos, segurança e acompanhamento do
processo.

## 7. Acessibilidade

**Decisões de acessibilidade aplicadas:**
- Alvos de toque de 48 px ou mais.
- Ajuste de tamanho da fonte com prévia.
- Opção de alto contraste e compatibilidade com leitor de tela.
- Rótulos visíveis nos campos e ícones acompanhados de texto.
- Estados que não dependem apenas da cor.
- Textos alternativos definidos para fotos e ícones sem rótulo.
- Temas claro e escuro.

<p align="center">
  <img src="./img/acessibilidade.png" alt="Tela de acessibilidade com controles de tamanho da fonte, contraste e leitor de tela" width="320">
</p>

<p align="center"><em>Figura 6 — Configurações de acessibilidade disponíveis no fluxo de cadastro.</em></p>

Os textos analisados atendem ao nível WCAG AA. Entretanto, as bordas
`#D6D6D6` (tema claro) e `#2E3E37` (tema escuro) apresentam contraste
aproximado de 1,5:1 e 1,6:1, respectivamente, abaixo dos 3:1
recomendados para componentes.

**Diferença entre perfis:** a etapa de acessibilidade está prevista no
cadastro do locatário (HTA 1), mas não no cadastro do locador (HTA 2).
Conforme definido no TP2, esse segundo fluxo é atendido pela seção de
acessibilidade disponível nas configurações do perfil.

## 8. Coerência visual

As telas compartilham a paleta verde (`#00C68E` e `#06281D`), cinzas e
branco; as fontes Poppins para títulos e Nunito para o corpo; o painel
em formato de folha; cantos arredondados; e a regra de ícones
contornados/preenchidos. Esses elementos mantêm a identidade visual ao
longo do aplicativo.

**Referências:** Nielsen, J. *10 Usability Heuristics for User Interface
Design*; WCAG 2.x (W3C); Material Design 3 (m3.material.io); De Souza,
C. S. *The Semiotic Engineering of Human-Computer Interaction*.
