# Histórico de Alterações — Hub OSINT

Data/Hora: 2025-09-13 15:03 (-03:00)

## Resumo
- Página única consolidada: conteúdo “Brasil” foi integrado ao final do arquivo `hub-osint.html`.
- Nova seção “🤖 Assistente OSINT” adicionada no topo do conteúdo (após a nota de uso responsável), com motor de regras e integração opcional com OpenAI (`gpt-4o-mini`).
- Geração de relatório em Markdown (copiar/baixar) diretamente no navegador, sem backend.

## Detalhes das mudanças
### 1) Fusão do conteúdo Brasil
- Seção adicionada antes do rodapé, com `id="brasil"`:
  - Gratuitas — Nacionais (CNPJ/Receita Federal, Portal da Transparência, DOU).
  - Justiça & Eleições (CNJ-PJe, TSE DivulgaCandContas, JusBrasil).
  - Gratuitas — Regionais:
    - Tribunais Estaduais (TJ-SP, TJ-RJ, TJ-MG, TJ-BA).
    - Diários Oficiais Estaduais (SP, RJ, MG).
  - Pagas / Freemium — Brasil (Escavador, Boa Vista, Serasa, ConJur, Migalhas).
- Reuso de classes existentes: `.grid`, `.card`, `.badge`, `.btn`, `.actions` — sem CSS novo duplicado.

### 2) Assistente OSINT (UI + regras + OpenAI)
- Seção "🤖 Assistente OSINT" com:
  - Campo "OpenAI API Key" (opcional, **não persistida**).
  - Seleção de modelo (padrão: `gpt-4o-mini`).
  - "Descrição do caso" (textarea).
  - Checkboxes de escopo: DNS/Domínios, IPs/Redes, Web/Arquivos, E-mails/Credenciais, Pessoas/Redes Sociais, Malware/URL, Automação/Frameworks, Metadados/Arquivos, Brasil (Nacionais, Justiça & Eleições, Regionais, Pagas).
  - Ações: Sugerir plano, Limpar, Copiar relatório, Baixar .md.
- Motor de regras (front-end):
  - Analisa a descrição para detectar categorias (regex/keywords) e cruza com as ferramentas presentes na página (indexadas via DOM por `.card`).
  - Gera plano passo a passo priorizando o Hub atual.
  - Produz Markdown com esqueleto de relatório.
- Integração OpenAI (opcional):
  - Endpoint: `POST https://api.openai.com/v1/chat/completions`.
  - Modelo: `gpt-4o-mini`.
  - Prompt inclui: descrição do caso, catálogo de ferramentas do Hub e plano preliminar (regras), solicitando refinamento somente com as ferramentas listadas.
  - Resposta em PT-BR, incorporada ao relatório.

### 3) Estilos e script
- CSS mínimo para inputs e blocos do assistente adicionado dentro do `<style>` de `hub-osint.html`.
- `<script>` no final de `hub-osint.html` com toda a lógica (desmodularizado conforme padrão do projeto).

## Como usar
1. Abrir `hub-osint.html` no navegador (se houver bloqueios, sugerido rodar com um servidor local simples).
2. Na seção "🤖 Assistente OSINT":
   - (Opcional) Informar sua OpenAI API Key (`sk-...`) para refinamento de plano.
   - Descrever o caso (domínio, IP, username, phishing, CNPJ, tribunal, etc.).
   - Ajustar escopos se necessário e clicar em "Sugerir plano".
3. Usar os botões "Copiar relatório" ou "Baixar .md" para exportar.

## Observações importantes
- Segurança: a OpenAI API Key agora é mantida no `localStorage` do navegador e reaplicada automaticamente após recarregar/limpar. Ela só é removida se você apagar o campo. Para uso profissional, considere adicionar uma rota `/api/`/backend para proteger a chave.
- Privacidade: ao usar OpenAI, a descrição do caso é enviada à API — evite informações sensíveis.
- Custos: o uso do `gpt-4o-mini` consome sua cota na OpenAI.

## Atualização — 2025-09-13 15:14 (-03:00)
- Adicionada navegação no header com botões para `#assistente`, `#global` e `#brasil`.
- Marcado `id="global"` no primeiro h2 de ferramentas.

## Atualização — 2025-09-13 15:23 (-03:00)
- Adicionada rolagem suave (`scroll-behavior`) e compensação do header fixo (`scroll-padding-top` e `scroll-margin-top`) para as âncoras `#assistente`, `#global` e `#brasil`.

## Atualização — 2025-09-13 15:45 (-03:00)
- Adicionados presets rápidos no Assistente OSINT (Phishing, Domínio, Username, Brasil).
- Cada preset preenche automaticamente a descrição do caso e ajusta os escopos (checkboxes) para acelerar o início da investigação.

## Atualização — 2025-09-13 16:04 (-03:00)
- Adicionados botões "Salvar caso" e "Carregar caso" no Assistente OSINT.
- Persistência em `localStorage` (por origem/navegador). A OpenAI API Key NÃO é salva.
- Ao salvar, registramos: descrição do caso, escopos selecionados e modelo.

## Atualização — 2025-09-13 16:15 (-03:00)
- Adicionada ferramenta "Link Rastreamento" na seção "Malware / URL" (badge: Segurança).
- URL: https://link-rastreamento.onrender.com/
- Observação: cria links de rastreio para capturar IP e metadados de cliques (uso responsável).
- O Assistente OSINT passa a indexar automaticamente este card e poderá recomendá-lo em casos pertinentes (ex.: phishing/URLs suspeitas).

## Atualização — 2025-09-13 16:25 (-03:00)
- Adicionado botão em destaque no header (classe `.btn primary`) para "Link Rastreamento", abrindo em nova aba.

## Atualização — 2025-09-13 16:29 (-03:00)
- Reordenado o card "Link Rastreamento" para a primeira posição da seção "Malware / URL".
- Objetivo: aumentar a proeminência na lista e facilitar o acesso no fluxo de phishing/URL.

## Atualização — 2025-09-13 16:32 (-03:00)
- Destaque visual aplicado ao card "Link Rastreamento": classe `.featured`.
- CSS adicionado no `<style>`: `.card.featured { border-color:#7aa7ff; box-shadow: 0 0 0 2px rgba(122,167,255,.2), var(--shadow) }` e `.card.featured .badge { background:#0f264f; color:#bfe0ff; border-color:#6aa8ff }`.
- O card foi marcado como `<div class="card featured">` na seção "Malware / URL".

## Atualização — 2025-09-13 16:39 (-03:00)
- Assistente OSINT: priorização dinâmica para casos de phishing.
- Heurística ampliada em `detectCategoriesFromText()` para reconhecer: `ip logger`, `grabify`, `rastreamento de link`, `tracking link`, além de `phishing`.
- Ordenação dinâmica em `currentOrder(desc)`: quando detectar phishing, move "Malware / URL" para antes de "Web & Arquivos Públicos" ao montar o plano.
- `sortCategories()` passou a usar a ordem dinâmica baseada na descrição do caso.

## Atualização — 2025-09-13 16:54 (-03:00)
- Adicionada seção "Buscadores & Metabuscadores (Privacidade)" com DuckDuckGo, Startpage, Brave Search e Metager (gratuitas).
- Local: em Gratuitas, após "Web & Arquivos Públicos".
- Cada card usa badge "Web"; o Assistente OSINT indexa automaticamente e pode recomendar em casos pertinentes.

## Atualização — 2025-09-13 17:05 (-03:00)
- Adicionada seção "Busca Reversa de Imagens" (gratuitas): Google Images, TinEye, Yandex Images.
- Adicionada seção "Comparação de Fotos e Rostos" (gratuitas): FaceComparison.toolpie, ProFaceFinder, PimEyes (nota: uso responsável/limitações legais).
- Complementado "Redes & IPs" (gratuitas) com bloco "Geo IP & Geolocalização": KeyCDN IP Location Finder, IP Geolocation.io, IPLocation.io, MaxMind GeoIP Demo, Geolocation.com.
- "E-mails & Credenciais" (gratuitas): adicionado Epieos.
- "E-mails & Credenciais" (pagas/freemium): adicionados Leak-Lookup, BreachDirectory e Skrapp.io (evitando duplicar HIBP/DeHashed que já existiam).
- "Redes Sociais & Pessoas" (gratuitas): adicionados Instagram, Twitter (X) e Facebook como pontos de partida.
- Todas as adições evitam duplicidade e reaproveitam as classes existentes (`.grid`, `.card`, `.badge`, `.btn`, `.actions`).

## Atualização — 2025-09-13 17:10 (-03:00)
- Assistente OSINT: heurísticas ampliadas para casos de imagem/rosto.
- `currentOrder(desc)`: quando detectar termos de imagem/rosto, traz "Redes Sociais & Pessoas" e "Web & Arquivos Públicos" para o topo do plano.
- `detectCategoriesFromText()`: passou a reconhecer termos como "imagem", "foto", "rosto", "PimEyes", "TinEye", "Yandex", "Google Images" etc.
- `buildPlan()`: cria um pré-passo "Imagens & Rostos" com Google Images, TinEye, Yandex Images, FaceComparison, ProFaceFinder e PimEyes; evita duplicar essas ferramentas nos passos seguintes.

## Atualização — 2025-09-13 17:28 (-03:00)
- Preset adicionado: "Imagem/Rosto" na UI do Assistente OSINT.
- Implementação em `setPreset('imagemrosto')`: preenche descrição e marca escopos "Redes Sociais & Pessoas", "Web & Arquivos Públicos" e "Metadados & Arquivos".
- Botão inserido ao lado dos demais presets rápidos.

## Atualização — 2025-09-13 22:21 (-03:00)
- Assistente OSINT (refino anti-redundância):
  - Escopos inteligentes por sinais do caso: e-mail, telefone, CPF, domínio, URL, IP, imagem/rosto (`extractSignals`, `signalsToCategories`, `isDefaultScopes`).
  - Limite de 3 ferramentas por categoria e priorização por caso (`scoreTool`, `sortToolsForCategory`).
  - Notas por categoria condicionadas aos sinais (`computeNote`).
  - Prompt OpenAI com restrições (≤6 passos, ≤3 ferramentas/ passo, sem repetição e sem categorias irrelevantes) e temperatura menor.
  - Exibição: quando houver OpenAI, mostra o plano refinado como principal e o plano por regras fica em `<details>` para evitar redundância.

## Atualização — 2025-09-13 22:28 (-03:00)
- Persistência da OpenAI API Key: salva no `localStorage` e restaurada automaticamente após reload/limpar. Só é removida se o usuário apagar manualmente o campo.

## Próximos passos sugeridos
- Backend/Serverless opcional para proteger a API Key e habilitar features avançadas (memória de casos, templates dinâmicos, etc.).
- Ajustes finos no motor de regras (novas keywords/categorias) conforme feedback do uso.

## Arquivos
- Modificado: `hub-osint.html`
  - Adicionado CSS do assistente no `<style>`.
  - Inserida a seção "🤖 Assistente OSINT" no `<main>`.
  - Inserido `<script>` com motor de regras e integração OpenAI.
  - Inserida a seção "🇧🇷 Brasil" com `id="brasil"` antes do rodapé.
- Criado: `HISTORICO.md` (este arquivo).
