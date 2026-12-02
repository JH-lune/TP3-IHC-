# LocH --- Design Final

**TP3 · Design de Interface · Interação Humano-Computador · UFAM/ICET**

## Convenção de leitura

Este documento diferencia: - **Decisão documentada:** registrada no TP2
ou no relatório de design. - **Observado:** aparece nas capturas do
Figma. - **Planejado:** previsto na documentação, mas não confirmado nas
capturas. - **Pendente:** precisa ser validado ou resolvido pelo grupo.

As capturas são evidências visuais; não comprovam, por si só, que as
interações estejam configuradas no protótipo.

## 1. Introdução

O design final do LocH desenvolve a solução definida no TP2 a partir da
pesquisa, dos HTAs, dos diagramas MoLIC e dos sketches. Esta
documentação apresenta a relação entre pesquisa e interface, as
heurísticas de Nielsen, a comunicabilidade, a coerência visual e a
acessibilidade.

## 2. Relação com o TP2

  -----------------------------------------------------------------------
  Decisão de design       Evidência da pesquisa   Reflexo observado
  ----------------------- ----------------------- -----------------------
  Destacar o custo total  9 de 13 comparam pelo   Cards com valor total e
                          total mensal            detalhes de aluguel +
                                                  encargos

  Facilitar a localização 12 de 13 consideram     Alternância Lista/Mapa
                          endereço e mapa         e distância da UFAM
                          importantes             

  Exibir fotos dos        11 de 13 consideram     Galeria de fotos nos
  cômodos                 todas as fotos          detalhes
                          indispensáveis          

  Informar                8 de 13 descobriram a   Fluxo de interesse,
  disponibilidade         indisponibilidade só    chat e solicitações com
                          após contato            status

  Considerar              Entrevista que          Etapa de acessibilidade
  acessibilidade          fundamentou a persona   no cadastro do
                          Thiago                  locatário
  -----------------------------------------------------------------------

**Correspondência com HTAs e MoLIC:**

  -----------------------------------------------------------------------
  Fluxo                   HTA                     Telas presentes nas
                                                  capturas
  ----------------------- ----------------------- -----------------------
  Perfil do locatário     HTA 1                   Conta, código, acesso,
                                                  dados, preferências,
                                                  acessibilidade e perfil
                                                  criado

  Busca                   HTA 4                   Lista/Mapa e detalhes
                                                  do imóvel

  Aluguel                 HTA 5                   Interesse, chat,
                                                  agendamento e
                                                  solicitações

  Cadastro de imóvel      HTA 3                   Apenas o slide de
                                                  onboarding; demais
                                                  telas não aparecem
  -----------------------------------------------------------------------

## 3. Protótipo interativo

**Link do protótipo no Figma:** inserir link.

As capturas disponíveis são estáticas. Portanto, nenhuma transição foi
confirmada nesta revisão. O grupo deve percorrer os fluxos no modo de
apresentação do Figma e atualizar a situação abaixo.

  -----------------------------------------------------------------------
  Fluxo                   Sequência visual        Situação das interações
                          observada               
  ----------------------- ----------------------- -----------------------
  Perfil do locatário     Onboarding → conta →    Pendente de validação
                          código → acesso → dados 
                          → preferências →        
                          acessibilidade → perfil 
                          criado                  

  Busca                   Lista/Mapa → detalhes → Pendente de validação
                          favoritar               

  Aluguel                 Detalhes → chat →       Pendente de validação
                          agendar visita →        
                          solicitações            

  Tema claro/escuro       Botão inicial e seção   Pendente de validação
                          Aparência no perfil     

  Perfil do locador e     Apenas slide "Tem um    Telas não observadas
  cadastro de imóvel      imóvel? Anuncie"        
  -----------------------------------------------------------------------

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

As capturas sugeridas devem representar cada fluxo. O cadastro e o
gerenciamento de imóveis pelo locador ainda não estão demonstrados.



<p align="center">
  <img src="./imagens/onboarding-busca.png" alt="Tela de onboarding que apresenta filtros e cartões de imóveis" width="320">
</p>

<p align="center"><em>Figura 1 — Onboarding: apresentação da busca e das informações principais.</em></p>



<p align="center">
  <img src="./imagens/busca-imoveis.png" alt="Tela de busca com filtros, alternância entre lista e mapa e cartões de imóveis" width="320">
</p>

<p align="center"><em>Figura 2 — Busca de imóveis: filtros, localização, distância da UFAM e valor mensal.</em></p>



<p align="center">
  <img src="./imagens/detalhes-imovel.png" alt="Tela de detalhes com valor mensal, encargos, serviços incluídos e ações" width="320">
</p>

<p align="center"><em>Figura 3 — Detalhes do imóvel: hierarquia das informações e ações disponíveis.</em></p>



<p align="center">
  <img src="./imagens/agendamento-visita.png" alt="Tela de agendamento com modalidade, data, horário e aviso de indisponibilidade" width="320">
</p>

<p align="center"><em>Figura 4 — Agendamento: seleção de modalidade, data e horário.</em></p>



<p align="center">
  <img src="./imagens/solicitacoes.png" alt="Tela de solicitações com filtros e diferentes estados de andamento" width="320">
</p>

<p align="center"><em>Figura 5 — Solicitações: acompanhamento visual dos estados do processo.</em></p>

## 5. Heurísticas de Nielsen

### H1 --- Visibilidade do estado do sistema

**Evidências:** etapa e barra de progresso, tempo para reenviar código,
contagem de fotos e resultados, status das solicitações e validação de
senha/nome de usuário.\
**Contribuição:** informa onde o usuário está e o que está acontecendo.

### H2 --- Correspondência entre o sistema e o mundo real

**Evidências:** "Valor total mensal", "Aluguel + encargos", "Moro aqui",
"Moro em outra cidade", distância da UFAM, visita presencial/por vídeo,
"kitnet" e "locador".\
**Contribuição:** utiliza termos familiares a quem procura moradia em
Itacoatiara.

### H3 --- Controle e liberdade do usuário

**Evidências:** voltar, pular onboarding, cancelar cadastro ou
solicitação, alterar e-mail e entrar em uma conta existente.\
**Contribuição:** oferece saídas e permite rever etapas.\
**Pendente:** a confirmação de cancelamento prevista no MoLIC não
aparece nas capturas.

### H4 --- Consistência e padronização

**Evidências:** botões verdes em formato de pílula, cabeçalhos
padronizados, navegação inferior, chips, ícones contornados/preenchidos
e tipografia Poppins/Nunito.\
**Contribuição:** permite aprender um padrão e reutilizá-lo nas telas.

### H5 --- Prevenção de erros

**Evidências:** requisitos de senha, disponibilidade do nome de usuário,
exemplos de formato para CPF/data, aviso sobre envio do código, e-mail
mascarado, horários indisponíveis desabilitados e confirmação após
escolher modalidade, data e horário.\
**Contribuição:** ajuda a evitar erros antes do envio.

### H6 --- Reconhecimento em vez de memorização

**Evidências:** filtros visíveis, resumo do imóvel no chat e no
agendamento, chips de serviços inclusos, rótulos na navegação e seleção
anterior visível.\
**Contribuição:** reduz a necessidade de guardar informações de memória.

### H7 --- Flexibilidade e eficiência de uso

**Evidências:** acesso por Google, e-mail ou celular; alternância
Lista/Mapa; atalhos no chat; opção de pular; botão de demonstrar
interesse; tema Sistema e ajustes de acessibilidade.\
**Contribuição:** oferece caminhos diferentes para realizar tarefas.

### H8 --- Design estético e minimalista

**Evidências:** uma decisão por tela nas etapas do perfil, espaços em
branco, ausência de ilustrações decorativas e seções expansíveis.\
**Contribuição:** mantém o foco em valor, localização e fotos.

### H9 --- Reconhecimento, diagnóstico e recuperação de erros

**Evidências parciais:** feedback dos requisitos de senha, opção de
alterar e-mail e reenvio de código.\
**Limitação:** não há telas de erro para CPF inválido, código incorreto
ou senhas diferentes. A heurística está parcialmente atendida.\
**Sugestão:** criar mensagens simples, com indicação do problema e ação
para corrigi-lo.

### H10 --- Ajuda e documentação

**Evidências:** onboarding e textos de apoio sobre contato de
emergência, horários indisponíveis e aparência; prévia de texto nas
configurações de acessibilidade.\
**Contribuição:** oferece orientação no contexto da tarefa.\
**Limitação:** não há central de ajuda dedicada nas capturas.

## 6. Comunicabilidade e signos metalinguísticos

Signos metalinguísticos são elementos que explicam o funcionamento do
sistema e orientam o usuário.

  -----------------------------------------------------------------------
  Signo                   Exemplo                 O que comunica
  ----------------------- ----------------------- -----------------------
  Cor                     Verde, âmbar e vermelho Ativo/sucesso,
                                                  pendência e
                                                  erro/cancelamento

  Ícone + texto           Relógio + "Em análise"; Estado da solicitação
                          check + "Proposta       
                          aprovada"               

  Progresso               "Etapa 3 de 4" e barras Posição e andamento
                          de status               

  Orientação              "Enviaremos um código   Próxima ação do sistema
                          de verificação"         

  Justificativa           Explicação sobre        Motivo da solicitação
                          contato de emergência   do dado

  Serviços                Água, internet e        Itens incluídos no
                          energia                 valor

  Próxima ação            "Prosseguir para        Etapa seguinte do
                          assinatura"             aluguel
  -----------------------------------------------------------------------

A mensagem que o design busca transmitir é que o LocH permite encontrar
ou anunciar moradia com clareza de custos, segurança e acompanhamento do
processo.

## 7. Acessibilidade

**Decisões registradas no relatório:** - Alvos de toque de 48 px ou
mais. - Ajuste de tamanho da fonte com prévia. - Opção de alto contraste
e compatibilidade com leitor de tela. - Rótulos visíveis nos campos e
ícones acompanhados de texto. - Estados que não dependem apenas da
cor. - Textos alternativos previstos para fotos e ícones sem rótulo;
configuração ainda não confirmada. - Temas claro e escuro.



<p align="center">
  <img src="./imagens/acessibilidade.png" alt="Tela de acessibilidade com controles de tamanho da fonte, contraste e leitor de tela" width="320">
</p>

<p align="center"><em>Figura 6 — Configurações de acessibilidade disponíveis no fluxo de cadastro.</em></p>

O relatório informa que os textos analisados atendem ao WCAG AA.
Entretanto, a borda `#D6D6D6` apresenta contraste aproximado de 1,5:1
sobre branco e 1,6:1 no contexto escuro, abaixo dos cerca de 3:1
recomendados para componentes. `#8A9892` é uma referência de cor mais
escura, mas a correção não foi aplicada nem aprovada.

**Pontos para revisão nas capturas:** - Datas e horários indisponíveis
aparecem em cinza e riscados; pode-se reforçar o estado com ícone ou
rótulo. - Textos secundários pequenos e cinza precisam de verificação de
contraste. - O botão de tema usa apenas um ícone de lua e precisa de
descrição alternativa.

**Diferença entre perfis:** a etapa de acessibilidade está prevista no
cadastro do locatário (HTA 1), mas não no cadastro do locador (HTA 2).
Isso consta da definição do TP2; o grupo deve confirmar se a seção de
acessibilidade no perfil atende também a esse segundo fluxo.

## 8. Coerência visual

As telas compartilham a paleta verde (`#00C68E` e `#06281D`), cinzas e
branco; as fontes Poppins para títulos e Nunito para o corpo; o painel
em formato de folha; cantos arredondados; e a regra de ícones
contornados/preenchidos. Esses elementos mantêm a identidade visual ao
longo do aplicativo.

## 9. Divergências e pendências para o grupo

  -----------------------------------------------------------------------
  \#                      Questão identificada    O que precisa ser
                                                  decidido
  ----------------------- ----------------------- -----------------------
  1                       A versão A de           Incluir a opção ou
                          acessibilidade do TP2   registrar a decisão de
                          previa prévia e botões  não utilizá-la.
                          maiores; a captura não  
                          mostra a opção de áreas 
                          de toque maiores.       

  2                       O TP2 cogitou acesso à  Confirmar qual
                          acessibilidade em       definição prevalece.
                          qualquer etapa; a       
                          captura a apresenta na  
                          etapa 4.                

  3                       A etapa aparece no      Confirmar se é
                          cadastro do locatário,  obrigatória ou opcional
                          mas não no do locador;  e como atende ao
                          o HTA 1 a trata como    locador.
                          condicional.            

  4                       O cadastro de imóvel    Alinhar a apresentação
                          foi definido em etapas  à decisão final.
                          no TP2, mas o           
                          onboarding mostra       
                          seções em acordeão.     

  5                       O campo de senha mostra Corrigir o estado
                          seis caracteres, embora exibido.
                          o requisito de oito     
                          apareça como atendido.  

  6                       Temas claro/escuro e    Registrar como evolução
                          seção Aparência         do projeto.
                          aparecem nas capturas,  
                          mas não no TP2.         

  7                       Há duas capturas de     Escolher a versão mais
                          Solicitações em         recente.
                          tamanhos diferentes.    

  8                       As imagens dos imóveis  Substituir ou
                          são placeholders.       identificar como
                                                  provisórias.

  9                       As telas de cadastro e  Incluir as telas ou
                          gerenciamento do        justificar o recorte.
                          locador não aparecem.   

  10                      Não há telas de erro    Criar os estados de
                          para CPF, código e      erro necessários.
                          senha.                  
  -----------------------------------------------------------------------

## 10. Conferência dos requisitos da entrega

  -----------------------------------------------------------------------
  Requisito                           Situação
  ----------------------------------- -----------------------------------
  Usabilidade, comunicabilidade e     Documentadas
  coerência visual                    

  Heurísticas de Nielsen              Documentadas; H9 parcial

  Acessibilidade                      Documentada; contraste e textos
                                      alternativos pendentes

  Signos metalinguísticos             Documentados

  Protótipo interativo no Figma       Link e transições pendentes de
                                      validação

  Coerência com HTAs, MoLIC e         Correspondência descrita;
  sketches                            divergências na seção 9

  Microinterações (pasta 5 do         Não cobertas neste documento;
  repositório)                        exigem vídeos ou GIFs

  Exportação das telas para o design  A ser realizada pelo grupo
  final                               
  -----------------------------------------------------------------------

As evidências de pesquisa (9, 11 e 12 de 13 participantes) vêm do TP2;
os textos de interface, das capturas; e os valores de contraste, do
relatório de design. Os números não foram recalculados.

**Não apresentar como concluídos:** transições do protótipo,
configuração de textos alternativos/leitor de tela, correção do
contraste das bordas, telas de erro e fluxo completo do locador.

## 11. Conclusão

O design do LocH traduz as decisões do TP2 ao destacar custo total,
localização, distância da UFAM e acompanhamento do aluguel. Há
evidências para as heurísticas H1 a H8 e H10; H9 permanece parcial.
Antes da entrega, o grupo deve validar o protótipo, resolver as
divergências, revisar contrastes e completar ou justificar os fluxos
ainda não demonstrados.

------------------------------------------------------------------------

**Referências:** Nielsen, J. *10 Usability Heuristics for User Interface
Design*; WCAG 2.x (W3C); Material Design 3 (m3.material.io); De Souza,
C. S. *The Semiotic Engineering of Human-Computer Interaction*.
