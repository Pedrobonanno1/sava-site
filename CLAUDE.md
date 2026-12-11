# savatecnologia.com.br — o site institucional da SAVA

Site estático publicado pelo GitHub Pages (branch `main`, raiz). O arquivo `CNAME` diz qual
domínio ele atende. Mudou algo aqui e deu push, entra no ar em ~1 minuto.

Desde 11/11/2026 o site É a landing do anúncio na versão clara (lp2, repo `sava-landing-2`), com o
menu (Emitir nota, Como funciona, Comparativo, Preços, Dúvidas), a seção Comparativo e o rodapé de
colunas trazidos do site antigo, a pedido do Pedro. Tudo num `index.html` só, sem build.

- As landings do anúncio (lp e lp2) vão ser apagadas pelo Pedro (11/11/2026): toda mudança é só aqui, sem
  replicar nelas.
- **No celular** o site tem topo de uma linha com botão de menu, desenho do "Como funciona" em pé, conferência em duas
  linhas, carrossel dos 4 passos e rodapé compacto (12/11/2026). Onde mora cada coisa e como testar: `ferramentas-app/celular/`.
- **O contato é só pelo WhatsApp** (12/11/2026, pedido do Pedro): a seção do formulário saiu, e o site não grava
  mais nada na tabela `inscricoes` da SAVA Gestão. Todo botão de "falar com a SAVA" abre a conversa; no computador,
  pela ponte `/whatsapp.html`. Antes de mexer em qualquer botão de WhatsApp, ler e rodar
  `ferramentas-app/whatsapp/` (o link comum quebra pra quem tem o WhatsApp Web instalado como app do Chrome).
- O site antigo (React empacotado) está na tag `site-antigo-2026-11-11`.

Antes de 05/11/2026 o site vivia num HTML único "empacotado" na Netlify (conta que ninguém achou); de
05/11 a 11/11 foi esse pacote desempacotado (histórico em `lina-code`, pasta `sava/site/`).

## Git — salvar tudo, sempre (regra do Pedro, vale em todo projeto)

- Toda mudança que deixa o site funcionando vira **commit e push** na hora, sem perguntar.
- **Nunca** vai pro git: segredo e credencial, `node_modules`, saída gerada e dado real de cliente.
- Pedir confirmação só antes de force-push, reescrever histórico, apagar branch, ou trocar o `CNAME`.
- Publicar (push na `main`) não pede confirmação: regra do Pedro de 05/11/2026.
- A versão completa está no repositório `Pedrobonanno1/claude-config`.

## Páginas legais

Privacidade, termos e exclusão de conta moram no domínio do app (app.savatecnologia.com.br/privacidade,
/termos, /excluir-conta), que é o endereço cadastrado na App Store. Aqui os arquivos `privacidade.html`,
`termos.html` e `excluir-conta.html` só redirecionam pra lá (o GitHub Pages não faz 301; é refresh +
canonical). Não recriar o texto aqui: duas versões no ar foi exatamente o que se quis evitar (09/11/2026).

## A apresentação (`/apresentacao/`)

Desde 11/12/2026, `apresentacao/` é a apresentação "SAVA × contabilidade tradicional" (6 cenas interativas), feita
pra circular por link num grupo de médicos. É uma página solta: nada no site aponta pra ela, está fora do
`sitemap.xml` e tem `noindex`. Um arquivo só, com duas formas decididas ao abrir: no computador, as cenas uma embaixo
da outra; no celular (lado menor da tela abaixo de 600 px), uma cena por tela, passando de lado como carrossel.
`?formato=celular` ou `?formato=computador` força uma delas. `og.jpg` é a prévia do link no WhatsApp.

O teste das duas formas (10 cenários, em Chromium e WebKit) e o gerador da prévia não moram aqui: ficam com o
Felipe, em `LINA Code/apresentacao-upgrade-cliente/site/`, com um `LEIA-ME.md`. O caminho seguro pra mudar a
apresentação é por lá: editar, rodar o teste e copiar os dois arquivos pra cá.
