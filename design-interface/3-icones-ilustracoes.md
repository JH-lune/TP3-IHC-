# LocH --- Ícones e Ilustrações

**TP3 · Design de Interface · Interação Humano-Computador · UFAM/ICET**

## 1. Introdução

O LocH ajuda pessoas a encontrar e anunciar imóveis para aluguel mensal
em Itacoatiara (AM). A pesquisa do TP2 identificou problemas com
informações dispersas, anúncios incompletos e dúvidas sobre os custos.
Por isso, os ícones devem reforçar ações, orientar a navegação e
comunicar estados de forma rápida e consistente.

## 2. Estilo visual

-   **Outlined** como padrão; ícones preenchidos indicam estados ativos
    ou confirmados.
-   Verde comunica atividade/sucesso; âmbar, pendência; vermelho,
    erro/cancelamento; cinza, neutralidade.
-   O grupo optou por não usar ilustrações decorativas. A identidade
    visual é formada pelo símbolo de casa com marcador de localização e
    pelo painel em formato de folha, associado ao contexto amazônico.

## 3. Biblioteca

O grupo adotou **Material Symbols Outlined**, com peso 400.

A biblioteca única mantém unidade de traço e proporção, evita a mistura
de estilos e permite que o usuário reconheça os mesmos símbolos ao longo
do aplicativo. Também é uma das fontes sugeridas no enunciado.

## 4. Mapeamento dos ícones

### 4.1. Mapeamento definido pelo grupo

  ------------------------------------------------------------------------
  Função                  Ícone                    Aplicação observada
  ----------------------- ------------------------ -----------------------
  Busca e localização     `search`, `location_on`  Aba Buscar e campo
                                                   Região

  Referência à UFAM       `school`                 Selo de distância e
                                                   marcador no mapa

  Favoritos               `favorite`               Cards, detalhes e aba
                                                   Favoritos

  Lista e mapa            `view_agenda`, `map`     Alternância Lista/Mapa

  Navegação               `arrow_back`, `close`    Voltar e remover chips

  Galeria                 `chevron_left`,          Fotos anterior/próxima
                          `chevron_right`          

  Expandir/recolher       `keyboard_arrow_down`,   Seções expansíveis
                          `keyboard_arrow_up`      

  Mais opções             `more_vert`              Cabeçalho do chat

  Editar/excluir          `edit`, `delete`         Gerenciamento de
                                                   anúncios

  Conversa                `chat`, `forum`          Chat e onboarding

  Agendamento             `calendar_month`,        Agendar visita e
                          `event`                  confirmação

  Solicitações            `event_note`             Aba Solicitações

  Em espera               `schedule`,              Estado Em análise
                          `pending_actions`        

  Sucesso                 `check`, `check_circle`, Validações e
                          `task_alt`               confirmações

  Serviços inclusos       `water_drop`, `wifi`,    Água, internet e
                          `bolt`                   energia

  Tipo de visita          `apartment`, `videocam`  Presencial ou por vídeo

  Local de moradia        `home`, `luggage`        Moro aqui / em outra
                                                   cidade

  Contato e privacidade   `contact_emergency`,     Contato de emergência e
                          `lock`                   privacidade (a
                                                   confirmar)

  Informação              `info`                   Textos de apoio

  Perfil e acessibilidade `person`,                Perfil e acessibilidade
                          `accessibility_new`      

  Aparência               `contrast`, `dark_mode`, Aparência e tema
                          `light_mode`             
  ------------------------------------------------------------------------

### 4.2. Ícones observados que precisam de confirmação

As capturas também mostram elementos que ainda não constam do mapeamento
oficial do grupo:

  --------------------------------------------------------------------------
  Elemento                Tela                    Ícone provável ou situação
  ----------------------- ----------------------- --------------------------
  Seta para a direita     Onboarding              `arrow_forward`

  Mostrar/ocultar senha   Criar acesso            `visibility_off`

  Requisitos de senha     Criar acesso            `radio_button_unchecked`

  Enviar mensagem         Chat                    `send`

  Marcador de imagem      Cards/detalhes          `image`

  Seções de dados         Seus dados              A definir
  pessoais, contato,                              
  ocupação e foto                                 

  Características e       Detalhes do imóvel      A definir
  segurança                                       

  Preferências, sair da   Diversas                A definir
  conta, tipo de imóvel,                          
  agendamento e filtros                           
  --------------------------------------------------------------------------

**Pendência:** confirmar esses elementos com o grupo antes de
incorporá-los ao mapeamento oficial.

## 5. Consistência semântica e feedbacks

A regra visual é: ícone contornado representa o estado padrão; ícone
preenchido representa o estado ativo ou confirmado.

  -----------------------------------------------------------------------
  Elemento                Padrão                  Ativo/confirmado
  ----------------------- ----------------------- -----------------------
  Favorito                Coração contornado      Coração preenchido

  Navegação               Ícone contornado        Ícone preenchido sobre
                                                  fundo verde-claro

  Validação               Círculo vazio           Círculo com check
  -----------------------------------------------------------------------

Manter o mesmo símbolo para a mesma ação reduz ambiguidades e evita que
o usuário precise reaprender seu significado em cada tela.

  -----------------------------------------------------------------------
  Cor                     Significado             Reforço visual
  ----------------------- ----------------------- -----------------------
  Verde                   Ativo ou sucesso        Ícone e texto, como
                                                  "Visita agendada"

  Âmbar                   Pendência ou análise    Relógio e "Aguardando
                                                  resposta do locador"

  Vermelho                Erro ou cancelamento    Texto explícito da ação
                                                  ou do estado
  -----------------------------------------------------------------------

Os estados são comunicados por cor, ícone e texto, não apenas pela cor.
Outros exemplos de comunicação são os ícones de água, internet e
energia, que identificam o que está incluso no valor (aspecto usado por
9 de 13 participantes na comparação de imóveis), o selo da UFAM e o
ícone de informação antes dos textos de apoio.



<p align="center">
  <img src="./imagens/detalhes-imovel.png" alt="Tela de detalhes do imóvel com ícones de serviços, favorito e chat" width="330">
</p>

<p align="center"><em>Figura 2 — Aplicação dos ícones na tela de detalhes do imóvel.</em></p>



<p align="center">
  <img src="./imagens/solicitacoes.png" alt="Tela de solicitações com estados de visita agendada, em análise e proposta aprovada" width="330">
</p>

<p align="center"><em>Figura 3 — Uso de ícones, cores e textos para comunicar estados das solicitações.</em></p>



<p align="center">
  <img src="./imagens/perfil.png" alt="Tela de perfil com ícones de aparência, acessibilidade e preferências" width="330">
</p>

<p align="center"><em>Figura 4 — Ícones aplicados às opções de perfil e configurações.</em></p>

## 6. Decisão sobre ilustrações

O grupo optou por não utilizar ilustrações decorativas para manter a
interface leve e dar prioridade às informações relevantes. A pesquisa
indicou que fotos de todos os cômodos são indispensáveis para 11 de 13
participantes. A identidade visual fica a cargo do logo e do painel em
formato de folha.

**Observação:** nas capturas atuais, as imagens dos imóveis são
*placeholders* (marcadores de posição), não fotografias finais.

## 7. Comunicabilidade e acessibilidade

Os signos ajudam a comunicar que o LocH permite encontrar moradia
considerando custo, localização e disponibilidade. A repetição dos
mesmos símbolos torna as ações previsíveis; ícones acompanhados de
rótulos reduzem a necessidade de interpretação visual.

As diretrizes registradas incluem: - Rótulos junto aos ícones
importantes. - Estados identificados por ícone e texto, além da cor. -
Alvos de toque de 48 px ou mais. - Textos alternativos previstos para
fotos e ícones sem rótulo; configuração no protótipo ainda precisa ser
confirmada.

**Contraste pendente:** o relatório aponta que a borda `#D6D6D6` tem
contraste aproximado de 1,5:1 sobre branco e 1,6:1 no contexto escuro,
abaixo dos cerca de 3:1 recomendados para componentes. `#8A9892` é
citada como referência de borda mais escura, mas a alteração não foi
aplicada nem aprovada. Ícones neutros também precisam ser verificados.

## 8. Conclusão

A biblioteca única, a regra entre ícones contornados e preenchidos e o
uso combinado de cor, símbolo e texto formam um sistema visual
consistente. A ausência de ilustrações decorativas prioriza as
fotografias e as informações importantes para a escolha do imóvel. Antes
da entrega, o grupo deve confirmar o mapeamento da seção 4.2, verificar
contrastes e validar os textos alternativos no protótipo.

------------------------------------------------------------------------

**Referências:** Material Symbols (fonts.google.com/icons); Material
Design 3 (m3.material.io); Nielsen, J. *10 Usability Heuristics for User
Interface Design*; WCAG 2.x (W3C).
