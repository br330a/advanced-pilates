# Advanced Studio Pilates & Fisioterapia

Website institucional desenvolvido para uma cliente real, com foco em presença digital, experiência do usuário, acessibilidade, desempenho e SEO técnico.

**Status:** publicado em produção.

**Website:** [pilatesadvanced.com.br](https://pilatesadvanced.com.br/)

## Sobre o projeto

O projeto foi desenvolvido para o Advanced Studio Pilates & Fisioterapia, localizado na Vila Prudente, em São Paulo.

O desenvolvimento envolveu levantamento de requisitos, planejamento da interface, validação com a cliente, otimização de desempenho e publicação em domínio próprio.

## Principais entregas

- Interface responsiva com abordagem mobile-first.
- Design e experiência do usuário (UI/UX).
- Apresentação de serviços, qualificações profissionais e avaliações.
- Galeria interativa de fotografias.
- Formulário de contato integrado ao WhatsApp.
- Integração com Google Maps mediante consentimento.
- SEO técnico e metadados de compartilhamento.
- Otimização de imagens, fontes e carregamento de recursos.
- Configuração de domínio, DNS e HTTPS.
- Testes automatizados e integração contínua com GitHub Actions.

## Resultados

Pontuações registradas no Google Lighthouse:

| Indicador | Pontuação |
| --- | --- |
| Desempenho | 94/100 |
| Acessibilidade | 100/100 |
| Boas práticas | 100/100 |
| SEO | 100/100 |

As pontuações podem variar conforme o dispositivo, a rede e o ambiente de execução.

## Tecnologias utilizadas

| Categoria | Tecnologias |
| --- | --- |
| Front-end | React 19, Vite 8, CSS |
| Qualidade | ESLint, testes Node.js, Lighthouse |
| Integração contínua | GitHub Actions |
| Infraestrutura | Cloudflare Pages, DNS, HTTPS |
| Versionamento | Git, GitHub |

## Minhas contribuições

- Levantamento de requisitos e comunicação com a cliente.
- Planejamento de funcionalidades e experiência do usuário.
- Desenvolvimento e validação das interfaces.
- Testes e identificação de problemas.
- Otimização de desempenho e SEO.
- Configuração de infraestrutura e publicação em produção.
- Implementação de melhorias com base no feedback da cliente.

## Arquitetura

Aplicação estática construída com React e Vite, utilizando CSS próprio e sem necessidade de backend.

O formulário prepara uma mensagem para o WhatsApp, permitindo que o visitante entre em contato diretamente com o estabelecimento. Não realiza reservas automáticas.

---

## Documentação técnica

As seções seguintes apresentam as decisões técnicas, procedimentos de validação e orientações de manutenção do projeto.

---

## Performance e tipografia

- O hero utiliza `srcset` e `sizes` com versões otimizadas para telas menores, preservando a composição original.
- O retrato da profissional e as fotos da galeria têm versões leves para dispositivos móveis.
- A galeria continua **manual**. Apenas a primeira foto é montada na renderização inicial do React; as demais são pré-carregadas individualmente ao aproximar a galeria da tela ou ao escolher uma foto. Isso evita baixar as cinco fotos na abertura do site.
- **Fontes locais:** DM Sans Variable, Manrope Variable e DM Serif Display Italic são instaladas pelo npm via Fontsource e incluídas pelo Vite nos arquivos gerados. Não há requisições ao Google Fonts durante a visita. São usadas versões variáveis para reduzir downloads de pesos diferentes, mantendo os tipos e pesos originais. Os pacotes incluem suas respectivas licenças de fontes.
- O logotipo exibido pela aplicação usa WebP em largura adequada ao cabeçalho.
- Confira o impacto em `npm run build && npm run preview` e rode o Lighthouse Mobile em `http://localhost:4173/`. Compare três execuções antes/depois; a nota varia conforme rede, CPU e cache.

## Desenvolvimento e validação

Requer Node.js compatível com o Vite 8 e npm. As fontes locais foram incorporadas na Etapa 10. Em uma máquina nova, execute `npm ci` usando o `package-lock.json` atualizado. Na raiz do projeto:

```bash
npm ci             # instala versões do package-lock.json
npm run verify     # valida testes, lint e gera dist/
npm run preview    # confira o build localmente
```

`npm run verify` executa `check:content`, `check:publication`, testes Node (`npm test`), ESLint e build de produção. No GitHub, `.github/workflows/quality.yml` verifica pushes e pull requests. O comando `npm run preview` depende de um build anterior. Execute `npm audit --omit=dev` periodicamente para revisar vulnerabilidades de dependências de produção, avaliando cada alerta antes de modificar versões.

## Estrutura da página

A apresentação é deliberadamente curta e cada seção tem um papel distinto:

1. **Hero:** posicionamento do estúdio e primeiro agendamento; fotografia original mantida em `/images/pilates-pose.webp`.
2. **Serviços:** duas opções concretas — Pilates com aparelhos e Fisioterapia.
3. **Profissional:** retrato, registro **CREFITO-3 190575-F** informado pela cliente e qualificações de Jessica Edwirges Alves Silva. As três formações em destaque aparecem inicialmente; os outros nove cursos e eventos ficam recolhidos.
4. **Espaço:** carrossel manual com cinco fotos reais, setas, indicadores, swipe e teclado. As fotos 1 e 3 foram substituídas pelas imagens selecionadas pela responsável em 23/11/2026. Ambas possuem versões responsivas de 480/960 px (e original otimizado). Sem reprodução automática.
5. **Avaliações:** duas visíveis por padrão; outras duas mediante escolha da pessoa. As quatro notas individuais de cinco estrelas foram conferidas nas capturas originais, sem exibir nota média do estúdio. Autores exibidos somente com primeiro nome e inicial do último sobrenome; os textos não são imagens clicáveis.
6. **FAQ:** quatro perguntas reais indicadas pelo estúdio: planos/valores, TotalPass/Wellhub (não aceitos), limite de quatro alunos por sessão de Pilates e atendimento de segunda a sábado com horários sob consulta. A grade diária não é publicada, pois pode variar. Os planos mensal, trimestral e semestral também aparecem no cartão de Pilates. O título do FAQ não acompanha a rolagem.
7. **Localização:** endereço, mapa opcional com zoom inicial 15 e CTA de aula experimental no mesmo bloco. Em celulares, o mapa incorporado exige dois dedos para deslocar; o botão “Explorar no Google Maps” abre a navegação completa com gestos de toque convencionais.

Removemos a faixa de diferenciais, o segundo convite de agendamento dentro dos serviços e o CTA final isolado porque repetiam informações. O layout usa contrastes de seção e espaçamentos menores para reduzir a sensação de página interminável, sem retirar conteúdos importantes.

### Arquivos para manutenção

| Arquivo | Conteúdo |
|---|---|
| `src/data/site.js` | Endereço, WhatsApp, Instagram, serviços, avaliações, FAQ |
| `src/data/team.js` | Perfil real, registro profissional, formações e cursos |
| `src/data/gallery.js` | Sequência e descrições das cinco fotos |
| `src/App.jsx` | Seções, navegação e interações |
| `src/App.css` e `src/index.css` | Identidade visual, responsividade e tokens de cor; famílias variáveis |
| `src/main.jsx` | Importações do Fontsource incorporadas ao build do Vite |
| `src/components/BookingModal.jsx` | Formulário que prepara a mensagem WhatsApp |
| `src/components/PrivacyBanner.jsx` | Preferência de incorporação do Google Maps |
| `scripts/validate-content.mjs` | Checagem de conteúdo, imagens e avisos profissionais |
| `scripts/validate-publication.mjs` | Checagem de páginas, headers, âncoras e SEO básico |
| `public/_headers` | CSP e headers configurados para Cloudflare Pages |
| `scripts/postbuild-seo.mjs` | Canonical, sitemap, robots e URLs de compartilhamento |

## Publicação e infraestrutura

O site está publicado na Cloudflare Pages, utilizando domínio personalizado.

- Domínio: https://pilatesadvanced.com.br/
- Hospedagem: Cloudflare Pages
- DNS: Cloudflare
- Protocolo: HTTPS
- Comando de build: `npm run build`
- Diretório de saída: `dist`

A variável de ambiente utilizada para definir a origem canônica é:

    SITE_URL=https://pilatesadvanced.com.br

Após alterações ou novos deploys, verificar:

- Redirecionamentos entre www e domínio raiz.
- HTTPS e headers de segurança.
- Canonical, sitemap.xml e robots.txt.
- Metadados Open Graph.
- Páginas de privacidade e termos.
- Funcionamento dos links e integrações.
- Desempenho e responsividade.

## Checklist de manutenção e conformidade

- **CREFITO da Jéssica:** a responsável informou `190575-F`, exibido no site como `CREFITO-3 190575-F` e validado quanto ao formato pelo script. Antes de divulgar oficialmente, confira a identificação com a profissional e, se necessário, perante o conselho; o script não verifica registros em bases externas.
- **Autorizações:** a cliente encaminhou uma cláusula contratual de cessão de imagem para homepage e divulgação. Confirmar que **cada pessoa fotografada** efetivamente assinou o documento aplicável e que o uso específico está abrangido; essa cláusula não comprova automaticamente autorização de **texto de depoimento**, que precisa de validação separada. O retrato e as qualificações profissionais também exigem aprovação da própria profissional.
- **Dados e conformidade:** validar telefone, endereço, serviços oferecidos, horários e textos de Privacidade/Termos com a responsável; verificar controlador de dados, finalidades e meios de atendimento às solicitações dos titulares.
- **Validação final:** `npm run verify`, `npm audit --omit=dev`, GitHub Actions, testes de largura 320/360/390/768/1024/1440, navegação com teclado, modal, mapa, links, console e Lighthouse mobile/desktop.
- **Infraestrutura:** registrar domínio na titularidade do estabelecimento, conectar DNS e HTTPS, definir `SITE_URL`, verificar Search Console e Perfil da Empresa, testar o ambiente público em dispositivos reais.

A aprovação técnica do código não comprova, por si só, autorização de imagem, cumprimento de normas profissionais nem conformidade integral com a LGPD.

## Ajustes de conteúdo e fotos — 23/11/2026

- Fotografia do hero **mantida**, com `object-position` priorizando o rosto em desktop e mobile (sem alterar a imagem original). Se o rosto ainda estiver cortado em um aparelho específico, ajuste somente `.hero-image-shape img` em `src/App.css`.
- Arquivos da galeria substituídos **nas mesmas posições** (`public/images/01-estudio*.webp` e `03-ambiente*.webp`): novas fotos com EXIF removido, versões 480/960 px e original otimizado. A primeira é vertical; o enquadramento amplo do carrossel recorta o topo e a base, por isso sua `position` é configurada em `src/data/gallery.js`.
- Para alterar títulos/alt/ordem das imagens, editar `src/data/gallery.js`, mantendo sincronizados `srcSet`, dimensões e arquivos correspondentes.
- Planos, não aceitação de TotalPass/Wellhub, máximo de quatro alunos/sessão de Pilates e atendimento de segunda a sábado são dados informados pela cliente. Confirmar informações periodicamente em `src/data/site.js`.
