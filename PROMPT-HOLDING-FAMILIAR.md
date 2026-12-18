# Prompt — Site institucional de holding familiar

> Copie tudo abaixo da linha e cole no Claude (ou Claude Code). Preencha os campos entre [colchetes] antes de enviar, ou deixe que o Claude pergunte.

---

Quero criar o site institucional da holding de participações da minha família. Construa um site estático (HTML + CSS + JS puro, sem framework), pronto para deploy no Railway e domínio próprio.

## Dados da holding (preencher)
- Nome: [NOME] Holding S/A
- Cidade/UF da sede: [CIDADE/UF]
- Endereço completo e CEP: [ENDEREÇO]
- CNPJ: [CNPJ]
- E-mail corporativo: [EMAIL]
- Domínio: [dominio.com.br]
- Setores de atuação: [ex.: saúde, tecnologia, agro, imobiliário]
- Empresas controladas (para cada uma: nome, setor/segmento, descrição de 1–2 frases): [LISTA]
- Estrutura societária: [ex.: 2 sócios fundadores + N herdeiros da próxima geração]

## Estrutura do projeto
```
index.html            # site principal (one-page)
privacidade.html      # Política de Privacidade (LGPD)
marca-conceitos.html  # página interna com 3 conceitos de logo para eu escolher
package.json          # "start": "serve -s . -l $PORT", dependência serve 14.2.1
.gitignore            # node_modules, .env, .DS_Store, *.log
README.md             # passo a passo de deploy no Railway + DNS no Cloudflare
```
Importante: no package.json use `$PORT` (o Railway injeta a porta), nunca porta fixa.

## Identidade visual
- Estilo: institucional, sóbrio, "old money"/private equity, elegante e atemporal.
- Paleta (variáveis CSS): tinta `#15110D`, `#1F1A14`, `#2A241C`; marfim `#F6F0E4`; papel `#FBF7EE`; ouro velho `#B6894C` e `#CDA873`; cinzas quentes `#8C8270`, `#A99E88`; linhas em ouro com 22% de opacidade.
- Tipografia (Google Fonts): **Fraunces** (serifada, títulos, com palavras-chave em itálico dourado) + **Instrument Sans** (texto).
- "Eyebrows" em caixa alta, espaçamento largo, cor ouro, acima de cada título.
- Seções alternando fundo escuro (tinta) e claro (papel).
- Animações discretas: entrada "rise" no hero, revelação suave das seções ao rolar (IntersectionObserver), nav fixa que ganha fundo escuro com blur ao rolar.
- Totalmente responsivo, com menu hambúrguer no mobile.

## Logo
Crie em `marca-conceitos.html` três conceitos em SVG inline, mesma paleta:
- A — "Os Dois Pilares": pórtico com duas colunas (os fundadores) e uma central (a próxima geração).
- B — Monograma geométrico tipo "pedra angular".
- C — Barras ascendentes (gráfico de valor em alta) dentro de um contorno quadrado arredondado que representa a holding.
Aplique o conceito escolhido (padrão: C) na nav, no rodapé e como favicon SVG embutido (data URI).

## Seções do index.html
1. **Nav**: logo + nome + subtítulo "Holding"; links Sobre, Portfólio, Tese de Investimento, Governança; botão "Fale com a holding".
2. **Hero** (escuro, tela cheia, gradientes radiais dourados + grade sutil com máscara): eyebrow "Holding de Participações · [Cidade] · Brasil"; título grande com palavra em itálico; parágrafo de apresentação; botões "Conheça o portfólio" e "Tese de investimento"; rodapé do hero com números-chave (nº de empresas, nº de setores, "capital familiar · governança de longo prazo").
3. **Sobre / A Holding** (claro): texto sobre organizar, proteger e expandir os negócios da família; holding concentra estratégia, governança e alocação de capital; empresas operam com autonomia. Ao lado, 3 pilares com borda dourada: Operação de excelência, Investimento disciplinado, Governança familiar.
4. **Portfólio** (escuro): grid de cards (um por empresa controlada) com número grande translúcido, tag de setor, nome, "Empresa controlada", descrição e segmento no rodapé do card; hover eleva o card e dourado na borda.
5. **Tese de investimento** (claro): texto sobre capital próprio e horizonte longo ("não somos investidor de saída rápida"); 4 critérios numerados (Setores resilientes, Fundadores fortes, Modelo sustentável, Sinergia com o grupo); chips com os setores de interesse.
6. **Números** (faixa escura): 4 estatísticas grandes (empresas controladas, setores, sócios na estrutura, "∞ horizonte de longo prazo").
7. **Governança & Estrutura societária** (claro): texto sobre holding familiar, separação entre propriedade e gestão, sucessão; lista com Sócios Fundadores, Próxima Geração, Comitê de Investimentos, Gestão Executiva por empresa.
8. **Contato**: razão social, CNPJ, sede, e-mail; formulário (Nome, E-mail, Empresa/Projeto, Mensagem) que, sem backend, monta um `mailto:` para o e-mail corporativo com assunto "Contato via site — [nome]".
9. **Rodapé**: logo, frase institucional, colunas Navegação / Empresas / Institucional (Privacidade, Relações com Investidores), linha final com © ano, razão social e CNPJ.

## privacidade.html
Mesmo visual. Política de Privacidade conforme LGPD (Lei 13.709/2018): quem somos, dados coletados, finalidade, compartilhamento (não vendemos dados), direitos do titular, segurança, contato do encarregado (DPO), dados oficiais da empresa e link "Voltar ao site".

## SEO e qualidade
`<title>` e meta description descritivos, Open Graph, `lang="pt-BR"`, HTML semântico, contraste adequado, `aria-hidden` nos SVG decorativos, tudo em português do Brasil.

## Entrega
Gere todos os arquivos completos e, ao final, me explique o deploy: subir no GitHub → Railway "Deploy from GitHub repo" → Custom Domain (raiz e www) → CNAME no Cloudflare.
