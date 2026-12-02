# Paleta de cores e tipografia

## Paleta de cores
A paleta-base tem seis valores: `#3DCC8E`, `#00C68E`, `#03B898`, `#4A4A4A`, `#D6D6D6` e branco. O verde é a cor principal e de destaque, e os demais verdes são de apoio. O app tem **tema claro e escuro**, com opção de alternar.

<img src="img/paleta-base.png" alt="Paleta-base" width="260">
<img src="img/paleta-tema-claro.png" alt="Tema claro" width="260">
<img src="img/paleta-tema-escuro.png" alt="Tema escuro" width="260">

| Função | Tema claro | Tema escuro | Uso |
|---|---|---|---|
| Verde principal | `#00C68E` | `#3DCC8E` | Botões, chips, progresso, aba ativa |
| Verde-floresta | `#06281D` | `#06281D` | Texto sobre o verde principal |
| Verde de link | `#00694B` | `#3DCC8E` | Links e selos de sucesso |
| Painel de apoio | `#E9F8F1` | `#13241D` | Painel em folha e blocos de destaque |
| Fundo | `#FFFFFF` | `#0E1512` | Fundo das telas |
| Superfície | `#FFFFFF` | `#16211C` | Cartões e campos |
| Texto principal | `#14201B` | `#F1F6F3` | Títulos e corpo |
| Texto secundário | `#4A4A4A` | `#AEBBB5` | Legendas e apoio |
| Bordas | `#D6D6D6` | `#2E3E37` | Contornos |
| Atenção | fundo `#FFF1D6` / texto `#7A4B00` | fundo `#3B2E12` / texto `#F5C969` | Pendente, rascunho |
| Erro | `#B3261E` | `#FF9C94` | Erros e ações destrutivas |

<img src="img/tema-claro.png" alt="Tema claro" width="180"> <img src="img/tema-escuro.png" alt="Tema escuro" width="180">

*A mesma tela nos dois temas, mostrando a adaptação das cores.*

## Psicologia das cores

| Cor | Significado | Uso no LocH |
|---|---|---|
| Verde | Natureza, calma, confiança | Identidade amazônica e segurança em um app de moradia e dinheiro |
| Verde-floresta | Seriedade e estabilidade | Dá peso ao texto sobre o verde claro |
| Cinza e branco | Neutralidade e clareza | Destacam as fotos e os valores |
| Âmbar | Atenção e espera | "Em análise", "Rascunho" |
| Vermelho | Alerta | Erro, cancelar, sair |

## Contraste (WCAG)

| Par | Claro | Escuro |
|---|---|---|
| Texto principal sobre fundo | 16,8:1 | 16,9:1 |
| Texto secundário | 8,9:1 | 9,3:1 |
| Texto do botão sobre o verde | 7,1:1 | 7,7:1 |
| Link sobre fundo | 6,7:1 | 9,0:1 |
| Selo de sucesso | 5,9:1 | 8,3:1 |
| Selo de atenção | 6,6:1 | 8,5:1 |
| Erro | 6,5:1 | 9,2:1 |

Todos os pares de texto passam do nível AA (4,5:1) e a maioria chega ao AAA (7:1). O branco sobre `#00C68E` tem só 2,2:1, por isso o texto dos botões usa o verde-floresta `#06281D`.

<img src="img/contraste-webaim.png" alt="Teste de contraste no WebAIM" width="300">

*Teste dos pares principais no WebAIM Contrast Checker.*

**Limitações:** a borda dos campos (`#D6D6D6`) tem 1,5:1 no tema claro e 1,6:1 no escuro, abaixo dos cerca de 3:1 recomendados pela WCAG para identificar o limite de um campo.

## Tipografia

| Função | Fonte | Pesos | Uso |
|---|---|---|---|
| Títulos | **Poppins** | SemiBold 600, Bold 700 (logotipo) | Títulos, botões, preços |
| Corpo | **Nunito** | Regular 400, SemiBold 600, Bold 700 | Parágrafos, rótulos, chips, dicas |

Ambas são do Google Fonts e têm licença SIL Open Font License.

<img src="img/fonte-poppins.jpg" alt="Amostra da fonte Poppins" width="260">

*Poppins nos títulos, botões e preços.*

<img src="img/fonte-nunito.jpg" alt="Amostra da fonte Nunito" width="260">

*Nunito no corpo de texto, rótulos e chips.*
### Escala usada nas telas

| Elemento | Estilo |
|---|---|
| Título de tela (onboarding) | Poppins SemiBold 27/35 |
| Título interno | Poppins SemiBold 24/32 |
| Barra superior | Poppins SemiBold 17 |
| Botões | Poppins SemiBold 16 |
| Preço em destaque | Poppins SemiBold 20 (cartão grande), 16 (compacto), 34 (detalhes) |
| Corpo | Nunito Regular 15–16, entrelinha 22–24 |
| Rótulos e chips | Nunito Bold 14 |
| Dicas, legendas e abas | Nunito SemiBold/Bold 12–13 |

### Justificativa
- **Legibilidade:** a Poppins é geométrica e aberta, ideal para títulos e preços. A Nunito tem terminações arredondadas e boa leitura em tamanhos pequenos.
- **Identidade:** as formas arredondadas combinam com os cantos arredondados e o clima acolhedor do app.
- **Hierarquia:** poucos pesos e tamanhos, com contraste claro entre título e corpo.
- **Acessibilidade:** o cadastro prevê o ajuste do tamanho da fonte, com prévia.

<img src="img/hierarquia-tipografica.png" alt="Hierarquia tipográfica no LocH" width="180">

*Tela de boas-vindas mostrando a hierarquia entre título (Poppins) e corpo (Nunito).*