# 6. Heurísticas de UX

## 6.1. Critério da avaliação

A avaliação do LocH foi realizada a partir das telas e dos fluxos presentes no protótipo interativo exportado do Figma. Foram considerados os dois perfis previstos no sistema — **locatário e locador** —, além do onboarding, do cadastro, da busca, do aluguel, do gerenciamento de anúncios e das configurações.

As exportações incluem variações de tema claro e escuro e algumas repetições de um mesmo quadro. Para evitar repetir a mesma análise, as telas foram agrupadas por função e etapa do fluxo. As imagens abaixo são evidências do protótipo; a avaliação não pressupõe que funcionalidades não demonstradas nas telas ou nas microinterações estejam implementadas.

A análise utiliza as dez heurísticas de usabilidade de Jakob Nielsen. Uma mesma tela pode atender a mais de uma heurística, pois um mesmo elemento pode, por exemplo, informar o estado do sistema e também ajudar o usuário a reconhecer uma ação.

## 6.2. Avaliação das telas e dos fluxos

### 6.2.1. Onboarding

O onboarding apresenta a identidade do LocH e explica, em sequência, a busca por imóveis, a visualização no mapa e nos favoritos, as possibilidades de visita e a opção de anunciar um imóvel.

**Heurísticas observadas:**

- **H2 — Correspondência entre o sistema e o mundo real:** a linguagem utiliza termos familiares à procura por moradia, como busca, imóvel, visita e anúncio.
- **H3 — Controle e liberdade:** a opção “Pular” permite sair da apresentação sem percorrer todas as telas.
- **H4 — Consistência e padronização:** as telas mantêm a mesma identidade visual, tipografia, cores, botões e indicador de sequência.
- **H7 — Flexibilidade e eficiência:** o usuário pode avançar pela apresentação ou ignorá-la.
- **H8 — Design estético e minimalista:** cada quadro destaca uma ideia principal, evitando concentrar explicações longas em uma única tela.
- **H10 — Ajuda e documentação:** a sequência funciona como orientação inicial sobre as principais áreas do aplicativo.

**Limitação observada:** o onboarding oferece uma introdução às funcionalidades, mas não substitui uma área de ajuda consultável posteriormente.

<p align="center">
  <img src="./img/heuristicas/onboarding-boas-vindas-claro.png" alt="Boas-vindas do LocH" width="220">
  <img src="./img/heuristicas/onboarding-busca-claro.png" alt="Onboarding sobre busca de imóveis" width="220">
  <img src="./img/heuristicas/onboarding-mapa-favoritos-claro.png" alt="Onboarding sobre mapa e favoritos" width="220">
</p>

<p align="center"><em>Figuras 1 a 3 — Boas-vindas, busca e apresentação de mapa e favoritos.</em></p>

<p align="center">
  <img src="./img/heuristicas/onboarding-visita-claro.png" alt="Onboarding sobre visitas" width="220">
  <img src="./img/heuristicas/onboarding-anunciar-claro.png" alt="Onboarding sobre anúncios" width="220">
</p>

<p align="center"><em>Figuras 4 e 5 — Apresentação das possibilidades de visita e anúncio.</em></p>

### 6.2.2. Cadastro e acesso do locatário

O fluxo de cadastro contempla a entrada na conta, criação de conta, verificação de código, criação de usuário e senha, preenchimento de dados pessoais, preferências, configurações de acessibilidade e confirmação de perfil criado.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** a indicação de etapas (“Etapa 1 de 4”, “Etapa 2 de 4” etc.), o tempo para solicitar outro código e a mensagem de perfil criado informam o andamento do cadastro.
- **H2 — Correspondência entre o sistema e o mundo real:** os campos usam rótulos conhecidos, como e-mail, celular, nome completo, CPF e data de nascimento.
- **H3 — Controle e liberdade:** há opção de cancelar o cadastro, voltar às etapas e alterar o e-mail informado na verificação.
- **H4 — Consistência e padronização:** campos, botões, títulos e indicadores de etapa seguem o mesmo padrão visual.
- **H5 — Prevenção de erros:** o código é enviado para um e-mail parcialmente mascarado; a senha apresenta requisitos explícitos; CPF e data possuem indicação de formato.
- **H6 — Reconhecimento em vez de memorização:** os requisitos de senha e os exemplos de preenchimento permanecem visíveis durante a tarefa.
- **H7 — Flexibilidade e eficiência:** a entrada pode ser realizada por e-mail, celular ou Google, e a criação da conta diferencia a intenção de alugar ou anunciar.
- **H8 — Design estético e minimalista:** o cadastro é dividido em etapas, distribuindo os campos em vez de concentrar todas as informações em uma única tela.
- **H9 — Reconhecimento, diagnóstico e recuperação de erros:** os requisitos de senha e a possibilidade de alterar o e-mail ajudam na identificação e correção de alguns problemas.
- **H10 — Ajuda e documentação:** textos como “Enviaremos um código de verificação” e as orientações de senha explicam o que o sistema espera do usuário.

**Limitações observadas:** as telas exportadas não demonstram mensagens completas para todas as falhas possíveis, como código incorreto, CPF inválido ou divergência entre as senhas. Por isso, H9 é atendida parcialmente: há prevenção e algumas possibilidades de correção, mas a recuperação de erros pode ser mais detalhada.

<p align="center">
  <img src="./img/heuristicas/locatario-login-claro.png" alt="Entrada na conta" width="220">
  <img src="./img/heuristicas/locatario-criar-conta-claro.png" alt="Criação de conta" width="220">
  <img src="./img/heuristicas/locatario-verificar-codigo-claro.png" alt="Verificação do código" width="220">
</p>

<p align="center"><em>Figuras 6 a 8 — Entrada, criação de conta e verificação do código.</em></p>

<p align="center">
  <img src="./img/heuristicas/locatario-criar-acesso-claro.png" alt="Criação de usuário e senha" width="220">
  <img src="./img/heuristicas/locatario-dados-claro.png" alt="Preenchimento dos dados pessoais" width="220">
  <img src="./img/heuristicas/locatario-preferencias-claro.png" alt="Preferências de busca" width="220">
</p>

<p align="center"><em>Figuras 9 a 11 — Criação de acesso, dados pessoais e preferências.</em></p>

<p align="center">
  <img src="./img/heuristicas/locatario-acessibilidade-claro.png" alt="Configurações de acessibilidade no cadastro" width="220">
  <img src="./img/heuristicas/locatario-perfil-criado-claro.png" alt="Confirmação de perfil criado" width="220">
</p>

<p align="center"><em>Figuras 12 e 13 — Configurações de acessibilidade e confirmação do cadastro.</em></p>

### 6.2.3. Busca de imóveis: lista e mapa

A busca do locatário oferece filtros por bairro, preço e tipo de imóvel, contador de resultados, cartões com valor total mensal e alternância entre lista e mapa. O mapa apresenta marcadores de preço e a referência da UFAM.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** o contador de imóveis encontrados informa o resultado da busca.
- **H2 — Correspondência entre o sistema e o mundo real:** os anúncios apresentam bairro, cidade, distância da UFAM, tipo de imóvel e valor mensal.
- **H3 — Controle e liberdade:** a alternância entre lista e mapa permite mudar a forma de visualizar os resultados.
- **H4 — Consistência e padronização:** filtros, cartões, ícones e navegação inferior seguem o mesmo padrão.
- **H6 — Reconhecimento em vez de memorização:** filtros, preços, serviços incluídos e localização ficam visíveis nos cartões.
- **H7 — Flexibilidade e eficiência:** o usuário pode comparar imóveis pela lista ou compreender sua distribuição geográfica pelo mapa.
- **H8 — Design estético e minimalista:** os cartões destacam o preço total mensal e as informações relevantes para a comparação.

**Limitação observada:** os quadros exportados mostram a interface de busca e os resultados, mas não comprovam todos os comportamentos possíveis dos filtros. A avaliação se restringe aos controles e estados visíveis.

<p align="center">
  <img src="./img/heuristicas/locatario-busca-lista-claro.png" alt="Busca de imóveis em lista" width="220">
  <img src="./img/heuristicas/locatario-busca-mapa-claro.png" alt="Busca de imóveis em mapa" width="220">
</p>

<p align="center"><em>Figuras 14 e 15 — Busca de imóveis nas visualizações em lista e mapa.</em></p>

### 6.2.4. Detalhes do imóvel e favoritos

A tela de detalhes apresenta galeria de fotos, tipo e localização do imóvel, valor total mensal, divisão entre aluguel e encargos, serviços incluídos, características e ações para demonstrar interesse ou iniciar o contato. A área de favoritos reúne imóveis salvos e permite consultá-los posteriormente.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** a galeria indica a posição da foto apresentada; o valor e os serviços ficam identificados.
- **H2 — Correspondência com o mundo real:** a apresentação utiliza expressões do contexto de locação, como aluguel, encargos, água, internet e energia.
- **H3 — Controle e liberdade:** a ação de favoritar permite guardar ou retirar um imóvel da lista de interesse.
- **H4 — Consistência e padronização:** os cartões e informações seguem o padrão da busca.
- **H5 — Prevenção de erros:** a apresentação do valor total e dos encargos antes do contato ajuda a evitar decisões baseadas apenas no preço do aluguel.
- **H6 — Reconhecimento em vez de memorização:** os serviços incluídos e a composição do preço ficam visíveis no anúncio.
- **H8 — Design estético e minimalista:** as informações são distribuídas em blocos, com destaque para o valor total mensal.

**Limitação observada:** as imagens de imóveis exportadas incluem marcadores de posição (*placeholders*), e não fotografias finais. Assim, a estrutura da galeria pode ser avaliada, mas não a qualidade ou suficiência das fotografias reais.

<p align="center">
  <img src="./img/heuristicas/locatario-detalhes-imovel-claro.png" alt="Detalhes do imóvel" width="220">
  <img src="./img/heuristicas/locatario-favoritos-claro.png" alt="Lista de imóveis favoritos" width="220">
</p>

<p align="center"><em>Figuras 16 e 17 — Detalhes do imóvel e lista de favoritos.</em></p>

### 6.2.5. Chat com o locador

O chat apresenta o imóvel relacionado à conversa, mensagens trocadas entre locatário e locador, campo para escrever uma mensagem e acesso ao anúncio e ao agendamento de visita.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** as mensagens aparecem organizadas na conversa, permitindo acompanhar o conteúdo trocado.
- **H2 — Correspondência com o mundo real:** a comunicação utiliza linguagem natural e simula uma conversa entre as partes.
- **H3 — Controle e liberdade:** o usuário pode consultar o anúncio e iniciar o agendamento a partir da conversa.
- **H4 — Consistência e padronização:** os botões e cartões mantêm a identidade visual do aplicativo.
- **H6 — Reconhecimento em vez de memorização:** o resumo do imóvel permanece associado à conversa, reduzindo a necessidade de voltar à busca para recuperar os dados.

**Limitação observada:** a tela representa a conversa e os controles disponíveis, mas não demonstra estados de falha de envio, ausência de conexão ou confirmação de entrega das mensagens.

<p align="center">
  <img src="./img/heuristicas/locatario-chat-claro.png" alt="Chat entre locatário e locador" width="250">
</p>

<p align="center"><em>Figura 18 — Chat com o locador e resumo do imóvel relacionado à conversa.</em></p>

### 6.2.6. Agendamento de visita e contato de emergência

O fluxo de agendamento permite escolher visita presencial ou por vídeo, selecionar data e horário e informar se o usuário mora em Itacoatiara. Para quem informa morar em outra cidade, é apresentado um formulário de contato de emergência. Após salvar o contato, seus dados são reapresentados de forma parcialmente mascarada na etapa de confirmação.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** as opções selecionadas e os dados do contato salvo ficam visíveis no fluxo.
- **H2 — Correspondência com o mundo real:** as modalidades presencial e por vídeo correspondem a formas reais de visita.
- **H3 — Controle e liberdade:** há opção de cancelar o preenchimento do contato de emergência.
- **H4 — Consistência e padronização:** seleção de data, horário, modalidade e botões seguem os padrões dos demais formulários.
- **H5 — Prevenção de erros:** datas e horários indisponíveis aparecem riscados, e a interface explica o motivo da solicitação de contato de emergência.
- **H6 — Reconhecimento em vez de memorização:** o imóvel, a modalidade, a data e o contato salvo permanecem apresentados durante o fluxo.
- **H8 — Design estético e minimalista:** as decisões são organizadas em grupos, como modalidade, data, horário e contato.

**Limitação observada:** as telas demonstram a seleção e o preenchimento, mas não apresentam todos os possíveis erros de validação do telefone ou do formulário de contato.

<p align="center">
  <img src="./img/heuristicas/locatario-agendamento-claro.png" alt="Seleção da modalidade, data e horário da visita" width="220">
  <img src="./img/heuristicas/locatario-contato-emergencia-claro.png" alt="Formulário de contato de emergência" width="220">
  <img src="./img/heuristicas/locatario-agendamento-contato-salvo-claro.png" alt="Agendamento com contato de emergência salvo" width="220">
</p>

<p align="center"><em>Figuras 19 a 21 — Agendamento, preenchimento do contato de emergência e reapresentação do contato salvo.</em></p>

### 6.2.7. Solicitações do locatário

A tela de solicitações organiza os processos nas categorias “Todas”, “Em análise”, “Visitas” e “Aprovadas”. Os cartões apresentam o imóvel, o estado da solicitação, informações de data e modalidade, além de ações como abrir chat, cancelar e prosseguir para assinatura.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** os estados “Visita agendada”, “Em análise” e “Proposta aprovada” informam o andamento dos processos.
- **H2 — Correspondência com o mundo real:** os textos descrevem situações reconhecíveis de uma locação.
- **H3 — Controle e liberdade:** o usuário pode cancelar uma solicitação ou abrir a conversa relacionada.
- **H4 — Consistência e padronização:** os cartões e identificadores de estado seguem padrões visuais.
- **H6 — Reconhecimento em vez de memorização:** o imóvel e os dados da solicitação aparecem no próprio cartão.
- **H7 — Flexibilidade e eficiência:** as categorias permitem localizar tipos específicos de solicitação sem percorrer todos os cartões.
- **H8 — Design estético e minimalista:** as solicitações são agrupadas em cartões, com ações associadas a cada processo.

**Limitação observada:** as telas mostram os estados e ações principais, mas não demonstram mensagens detalhadas para falhas ao cancelar ou avançar uma solicitação.

<p align="center">
  <img src="./img/heuristicas/locatario-solicitacoes-claro.png" alt="Solicitações do locatário com estados e ações" width="250">
</p>

<p align="center"><em>Figura 22 — Solicitações do locatário e acompanhamento dos processos.</em></p>

### 6.2.8. Perfil do locatário e configurações

O perfil do locatário reúne identificação da conta, aparência, acessibilidade, dados pessoais, preferências de busca e opção de sair da conta. A aparência oferece as opções claro, escuro e sistema.

**Heurísticas observadas:**

- **H3 — Controle e liberdade:** o usuário pode acessar configurações da conta e escolher a aparência.
- **H4 — Consistência e padronização:** a tela mantém a navegação inferior e os componentes do aplicativo.
- **H6 — Reconhecimento em vez de memorização:** as opções são apresentadas por rótulos explícitos.
- **H7 — Flexibilidade e eficiência:** existem opções de aparência e acesso às configurações de acessibilidade.
- **H8 — Design estético e minimalista:** as opções são organizadas em seções.
- **H10 — Ajuda e documentação:** a descrição da escolha de aparência explica o efeito da configuração.

<p align="center">
  <img src="./img/heuristicas/locatario-perfil-claro.png" alt="Perfil do locatário" width="230">
</p>

<p align="center"><em>Figura 23 — Perfil do locatário e acesso às configurações.</em></p>

### 6.2.9. Fluxo do locador: início e cadastro de imóvel

O fluxo do locador apresenta a opção de iniciar o cadastro de um imóvel, informa que o processo é dividido em seis etapas e permite adiar a tarefa. Nas etapas documentadas, o locador informa o valor total mensal e os itens incluídos, revisa os dados do anúncio e pode voltar para editar antes de publicar.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** o cadastro informa a etapa atual e a revisão apresenta quais seções estão completas.
- **H2 — Correspondência com o mundo real:** os campos utilizam termos conhecidos por quem anuncia um imóvel, como valor mensal, condomínio, caução, IPTU e internet.
- **H3 — Controle e liberdade:** há opções para voltar, cancelar o cadastro ou adiar o início.
- **H4 — Consistência e padronização:** os formulários e botões seguem o padrão do cadastro de locatário.
- **H5 — Prevenção de erros:** a revisão permite conferir informações e retornar para edição antes da publicação.
- **H6 — Reconhecimento em vez de memorização:** as seções completas, o valor e os itens inclusos são reapresentados na revisão.
- **H8 — Design estético e minimalista:** o cadastro é dividido em etapas e agrupa informações relacionadas.

**Limitação observada:** a exportação disponibilizada mostra uma etapa específica do cadastro de imóvel (valor total mensal) e a revisão final. As demais etapas são identificadas na tela de introdução e na revisão, mas não devem ser tratadas como se todas tivessem sido avaliadas individualmente por captura.

<p align="center">
  <img src="./img/heuristicas/locador-inicio-cadastro-imovel-claro.png" alt="Início do cadastro de imóvel" width="220">
  <img src="./img/heuristicas/locador-cadastro-valor-claro.png" alt="Etapa de valor total mensal do cadastro" width="220">
  <img src="./img/heuristicas/locador-revisao-publicacao-claro.png" alt="Revisão do anúncio antes da publicação" width="220">
</p>

<p align="center"><em>Figuras 24 a 26 — Início do cadastro, preenchimento do valor e revisão do anúncio.</em></p>

### 6.2.10. Publicação e gerenciamento de anúncios do locador

Após a publicação, o sistema informa que o anúncio já aparece nas buscas e oferece acesso aos anúncios ou a possibilidade de cadastrar outro imóvel. A área “Meus anúncios” apresenta filtros para todos, publicados e rascunhos, além de informações de desempenho e progresso dos cadastros incompletos. Também há um estado vazio para quem ainda não publicou imóveis.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** a confirmação de publicação, os rótulos “Publicado” e “Rascunho” e o progresso das seções informam a situação dos anúncios.
- **H2 — Correspondência com o mundo real:** os estados e valores são apresentados em linguagem familiar ao processo de anúncio de imóveis.
- **H3 — Controle e liberdade:** o locador pode acessar os anúncios, continuar rascunhos ou iniciar outro cadastro.
- **H4 — Consistência e padronização:** cartões, filtros e navegação mantêm o padrão visual.
- **H5 — Prevenção de erros:** o estado de rascunho deixa claro que o anúncio ainda não aparece nas buscas.
- **H6 — Reconhecimento em vez de memorização:** o sistema mostra quantas seções estão completas e o que falta para continuar.
- **H7 — Flexibilidade e eficiência:** os filtros permitem visualizar rapidamente anúncios publicados ou rascunhos.
- **H8 — Design estético e minimalista:** os cartões priorizam título, preço, estado e indicadores relevantes.

<p align="center">
  <img src="./img/heuristicas/locador-anuncios-vazio-claro.png" alt="Estado vazio de meus anúncios" width="220">
  <img src="./img/heuristicas/locador-meus-anuncios-claro.png" alt="Lista de anúncios do locador" width="220">
  <img src="./img/heuristicas/locador-anuncios-publicados-claro.png" alt="Anúncios publicados" width="220">
</p>

<p align="center"><em>Figuras 27 a 29 — Estado vazio, lista geral e anúncios publicados.</em></p>

<p align="center">
  <img src="./img/heuristicas/locador-rascunhos-claro.png" alt="Anúncios em rascunho" width="220">
  <img src="./img/heuristicas/locador-anuncio-publicado-claro.png" alt="Confirmação de anúncio publicado" width="220">
</p>

<p align="center"><em>Figuras 30 e 31 — Rascunhos e confirmação de publicação.</em></p>

### 6.2.11. Solicitações do locador

A área de solicitações do locador apresenta categorias para novas solicitações, visitas e propostas. Os cartões mostram o imóvel, o interessado, o estado do pedido e ações para aprovar visita, recusar, abrir chat ou consultar uma proposta. Também existe uma tela para quando ainda não há solicitações.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** os estados “Aguardando sua resposta”, “Visita agendada” e “Proposta recebida” informam a situação de cada pedido.
- **H2 — Correspondência com o mundo real:** os termos representam etapas reconhecíveis da negociação de aluguel.
- **H3 — Controle e liberdade:** o locador pode aprovar ou recusar uma visita e acessar o chat.
- **H4 — Consistência e padronização:** os cartões e identificadores de estado mantêm a mesma linguagem visual.
- **H5 — Prevenção de erros:** as ações aparecem associadas à solicitação correspondente, reduzindo a possibilidade de agir sobre o pedido errado.
- **H6 — Reconhecimento em vez de memorização:** os dados do interessado, imóvel e horário aparecem no cartão.
- **H7 — Flexibilidade e eficiência:** as categorias “Novas”, “Visitas” e “Propostas” facilitam a localização dos pedidos.
- **H8 — Design estético e minimalista:** as solicitações são separadas em cartões e agrupadas por categoria.

<p align="center">
  <img src="./img/heuristicas/locador-solicitacoes-claro.png" alt="Solicitações recebidas pelo locador" width="220">
  <img src="./img/heuristicas/locador-solicitacoes-vazio-claro.png" alt="Estado vazio das solicitações do locador" width="220">
</p>

<p align="center"><em>Figuras 32 e 33 — Solicitações recebidas e estado sem solicitações.</em></p>

### 6.2.12. Perfil do locador

O perfil do locador apresenta nome, identificação do perfil, quantidade de anúncios publicados, interessados e visitas. Também reúne aparência, acessibilidade, dados pessoais, dados bancários e opção de sair da conta. O protótipo apresenta tanto o estado inicial, sem anúncios e interessados, quanto um estado com indicadores preenchidos.

**Heurísticas observadas:**

- **H1 — Visibilidade do estado do sistema:** os indicadores resumem a situação dos anúncios, interessados e visitas.
- **H3 — Controle e liberdade:** o locador pode acessar as configurações e sair da conta.
- **H4 — Consistência e padronização:** a estrutura segue o padrão visual da área de perfil do locatário.
- **H6 — Reconhecimento em vez de memorização:** os dados e opções são apresentados diretamente na tela.
- **H7 — Flexibilidade e eficiência:** há acesso direto a aparência, acessibilidade e dados da conta.
- **H8 — Design estético e minimalista:** as informações são agrupadas em um resumo e em seções de configuração.

<p align="center">
  <img src="./img/heuristicas/locador-perfil-novo-claro.png" alt="Perfil inicial do locador" width="220">
  <img src="./img/heuristicas/locador-perfil-claro.png" alt="Perfil do locador com indicadores" width="220">
</p>

<p align="center"><em>Figuras 34 e 35 — Perfil inicial e perfil do locador com indicadores.</em></p>

## 6.3. Avaliação consolidada das dez heurísticas

| Heurística | Evidências principais no LocH | Avaliação |
|---|---|---|
| **H1 — Visibilidade do estado do sistema** | Etapas de cadastro, tempo de reenvio de código, contagem de resultados, estados de solicitações, progresso de rascunhos e confirmação de publicação. | Atendida em diversos fluxos. |
| **H2 — Correspondência entre o sistema e o mundo real** | Vocabulário de locação, valor total mensal, localização, visitas presenciais ou por vídeo e dados de anúncio. | Atendida. |
| **H3 — Controle e liberdade do usuário** | Pular onboarding, voltar, cancelar cadastro, alterar e-mail, cancelar solicitação, editar anúncio e escolher aparência. | Atendida nos fluxos demonstrados. |
| **H4 — Consistência e padronização** | Cores, tipografia, botões, cartões, ícones e navegação recorrentes nos dois perfis e nos dois temas. | Atendida. |
| **H5 — Prevenção de erros** | Requisitos de senha, e-mail mascarado, horários indisponíveis, revisão antes de publicar e identificação de rascunhos. | Parcialmente atendida; faltam evidências de validação e prevenção em alguns campos e ações. |
| **H6 — Reconhecimento em vez de memorização** | Filtros visíveis, resumo do imóvel, serviços inclusos, dados do contato salvo e estados apresentados nos cartões. | Atendida. |
| **H7 — Flexibilidade e eficiência de uso** | Acesso por diferentes meios, lista/mapa, categorias de solicitações, filtros de anúncios, tema e atalhos. | Atendida nos fluxos demonstrados. |
| **H8 — Design estético e minimalista** | Etapas divididas, cartões, hierarquia de preço e localização, espaços e agrupamento de informações. | Atendida. |
| **H9 — Reconhecimento, diagnóstico e recuperação de erros** | Requisitos de senha, alteração de e-mail e possibilidade de voltar ou editar. | Parcialmente atendida; faltam estados de erro e mensagens de recuperação para diversas situações. |
| **H10 — Ajuda e documentação** | Onboarding, textos de apoio, explicação do contato de emergência e orientações nos formulários. | Parcialmente atendida; não há uma central de ajuda ou documentação consultável demonstrada. |

A avaliação consolidada indica que o LocH contempla evidências para as dez heurísticas, mas isso não significa que todas estejam integralmente atendidas. As principais oportunidades de melhoria estão na prevenção e recuperação de erros e na disponibilização de ajuda contínua.

## 6.4. Acessibilidade

O protótipo apresenta uma etapa específica de acessibilidade no cadastro do locatário. Nela, o usuário pode ajustar o tamanho da fonte, visualizar um exemplo de texto, selecionar opções de contraste e configurar a compatibilidade com leitor de tela.

Além dessa etapa, o projeto documenta as seguintes decisões:

- **Alvos de toque:** definição de alvos de 48 px ou mais para facilitar a interação.
- **Ajuste de fonte:** controle de tamanho com prévia do texto.
- **Contraste:** opção de alto contraste.
- **Leitor de tela:** indicação de compatibilidade com tecnologia assistiva.
- **Comunicação redundante:** estados acompanhados por texto e ícone, além da cor.
- **Temas:** disponibilização das aparências clara e escura.

<p align="center">
  <img src="./img/heuristicas/locatario-acessibilidade-claro.png" alt="Tela de configurações de acessibilidade" width="250">
</p>

<p align="center"><em>Figura 36 — Configurações de acessibilidade do LocH.</em></p>

### 6.4.1. Contraste e pontos de atenção

Conforme a análise de paleta documentada em `2-paleta-tipografia.md`, os pares de texto avaliados atendem ao nível AA da WCAG. A documentação também registra limitações nos elementos de contorno:

| Elemento | Contraste registrado | Referência |
|---|---:|---:|
| Borda dos campos no tema claro | 1,5:1 | Aproximadamente 3:1 para componentes visuais |
| Borda dos campos no tema escuro | 1,6:1 | Aproximadamente 3:1 para componentes visuais |
| Forma do botão verde sobre fundo branco | 2,2:1 | A forma isolada apresenta contraste reduzido |

Assim, apesar dos bons resultados de contraste dos textos, as bordas dos campos e a forma isolada dos botões podem ser aprimoradas para facilitar a percepção dos limites dos componentes.

**Observação sobre os perfis:** o fluxo de cadastro do locatário apresenta uma etapa dedicada à acessibilidade. No fluxo do locador, as configurações de acessibilidade são acessadas pelo perfil. Portanto, a adaptação não ocorre na mesma etapa para os dois perfis.

## 6.5. Coerência visual e comunicabilidade

A coerência visual é mantida pela aplicação recorrente da paleta verde, dos temas claro e escuro, da tipografia Poppins nos títulos e Nunito nos textos, dos cartões arredondados e da biblioteca Material Symbols Outlined.

A regra de ícones contornados para estados padrão e preenchidos para estados ativos ou confirmados ajuda a manter a consistência semântica. A comunicação de estados combina cor, ícone e texto: verde para sucesso ou atividade, âmbar para pendência e vermelho para erro ou cancelamento.

A interface também utiliza signos metalinguísticos, isto é, elementos que explicam o funcionamento do sistema e orientam as ações do usuário.

| Elemento | Exemplo no LocH | Mensagem transmitida |
|---|---|---|
| Indicador de etapa | “Etapa 2 de 4” | Informa a posição no cadastro. |
| Texto de apoio | “Enviaremos um código de verificação.” | Explica a próxima ação do sistema. |
| Estado com ícone e texto | “Em análise” | Informa a situação da solicitação. |
| Progresso do rascunho | “4 de 6 seções completas” | Mostra o que falta para concluir o anúncio. |
| Valor total mensal | Aluguel + encargos | Explica o custo de forma mais completa. |
| Horários indisponíveis | Datas e horários riscados | Indica opções que não podem ser selecionadas. |
| Confirmação | “Anúncio publicado” | Informa que a publicação foi concluída. |

As microinterações documentadas complementam essa comunicação: alternância entre tema claro e escuro, expansão dos dados de emergência, animação do botão Continuar, navegação por deslizamento lateral e alternância entre lista e mapa. Elas reforçam a previsibilidade e a continuidade da navegação.

## 6.6. Conclusão da avaliação

A análise das telas dos perfis de locatário e locador demonstra que o LocH utiliza recursos de interface voltados à clareza das informações, ao acompanhamento das tarefas e à consistência visual. Os indicadores de progresso, os estados das solicitações, a divisão do cadastro em etapas, os filtros e a apresentação do valor total mensal são evidências importantes dessa preocupação com a usabilidade.

Também foram identificadas oportunidades de melhoria, principalmente na apresentação de mensagens de erro, na recuperação de situações inválidas e na disponibilização de uma área de ajuda consultável. Na acessibilidade, os ajustes de fonte, contraste e tema representam recursos positivos, enquanto os limites visuais de alguns componentes ainda podem ser aprimorados.

Dessa forma, considera-se que o protótipo apresenta evidências relevantes de aplicação das heurísticas de Nielsen, sem que isso represente uma validação definitiva de usabilidade. Uma avaliação com usuários seria necessária para verificar a compreensão, a eficiência e a satisfação durante a execução das tarefas.

## Referências

- NIELSEN, Jakob. *10 Usability Heuristics for User Interface Design*. Nielsen Norman Group.
- W3C. *Web Content Accessibility Guidelines (WCAG)*.
- GOOGLE. *Material Design 3*.
- DE SOUZA, Clarisse Sieckenius. *The Semiotic Engineering of Human-Computer Interaction*.
