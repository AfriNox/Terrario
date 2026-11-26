# Terrário — guia de instalação

A app é um conjunto de ficheiros que pões num site grátis e instalas no telemóvel como uma app normal, com ícone. Não precisa do Claude e funciona sem internet (só os lembretes do Google Calendar precisam de rede). Os dados ficam guardados no próprio telemóvel.

Ficheiros: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (este LEIA-ME não é preciso no site).

---

## 1. Pôr a app online (GitHub Pages, grátis) — ~5 minutos

1. Cria uma conta em **github.com** (o nome de utilizador vai fazer parte do endereço, por exemplo `joao`).
2. Carrega em **New repository** (o botão “+” no topo → New repository).
   - Nome: `terrario`
   - Escolhe **Public** e carrega em **Create repository**.
3. Na página do repositório, carrega em **uploading an existing file** (ou *Add file → Upload files*).
4. Arrasta os 6 ficheiros da app (descomprime o .zip antes) e carrega em **Commit changes**.
5. Vai a **Settings → Pages**. Em *Branch* escolhe **main** e **/ (root)** e carrega em **Save**.
6. Espera 1–2 minutos. A app fica em:
   **https://O-TEU-UTILIZADOR.github.io/terrario/**

> Para atualizar a app no futuro, basta voltar a carregar o `index.html` novo da mesma forma.

## 2. Instalar no telemóvel

- **iPhone:** abre o endereço no **Safari** → botão Partilhar (quadrado com seta) → **Adicionar ao ecrã principal** → Adicionar.
- **Android:** abre no **Chrome** → menu ⋮ → **Instalar app** (ou *Adicionar ao ecrã principal*).

Fica com o ícone da cobra verde e abre em ecrã inteiro, sem barra do navegador.

## 3. Trazer os dados da versão do Claude (se já usaste)

1. Na versão do Claude: roda dentada → **Exportar cópia (.json)**.
2. Na nova app: roda dentada → **Importar cópia** → escolhe esse ficheiro.

---

## 4. Lembretes

Na app, roda dentada → **Lembretes no calendário**. Há duas opções:

### Opção A — Botão “Adicionar ao calendário” (sem configurar nada)
Quando confirmas uma refeição aparece um botão. Tocas nele e o lembrete da próxima refeição abre no calendário do telemóvel (iPhone: toca em *Adicionar*; Android: abre com a app Calendário). Tem alerta à hora que escolheres.

### Opção B — Automático no Google Calendar (configuração única, ~10 minutos)
Cada refeição confirmada cria sozinha o evento da próxima no teu Google Calendar e apaga o anterior. O telemóvel avisa-te com a notificação normal do calendário.

Para isso, crias uma “chave” (Client ID) na Google, só tua:

1. Abre **console.cloud.google.com** com a tua conta Google.
2. No topo, **Selecionar projeto → Novo projeto** → nome `Terrario` → Criar. Confirma que fica selecionado.
3. Menu ☰ → **APIs e serviços → Biblioteca** → procura **Google Calendar API** → **Ativar**.
4. Menu ☰ → **Google Auth Platform** (ou *APIs e serviços → Ecrã de consentimento OAuth*) → **Começar**:
   - Nome da app: `Terrário`; email de apoio: o teu.
   - Público-alvo: **Externo**.
   - Contacto: o teu email → aceita e **Criar**.
5. Em **Público-alvo** (*Audience*) → **Utilizadores de teste → Adicionar utilizadores** → escreve o teu próprio email Gmail → Guardar.
   (A app fica em modo “Teste”, que é o certo para uso pessoal.)
6. Em **Clientes** (*Clients*, ou *Credenciais → Criar credenciais → ID de cliente OAuth*):
   - Tipo de aplicação: **Aplicação Web**.
   - **Origens JavaScript autorizadas → Adicionar URI:** `https://O-TEU-UTILIZADOR.github.io`
     (só isto — sem `/terrario` e sem barra no fim).
   - **Criar**. Copia o **ID de cliente** (termina em `.apps.googleusercontent.com`).
7. Na app: roda dentada → **Automático no Google Calendar** → cola o Client ID → **Ligar à Google e criar lembretes**.
8. Escolhe a tua conta. Vai aparecer *“A Google não validou esta app”* → **Continuar** (é a tua própria app) → permite o acesso ao calendário.

Notas:
- A autorização dura cerca de 1 hora; depois disso, ao confirmares uma refeição pode abrir-se uma janela rápida da Google para escolheres a conta. É normal.
- Se der erro *origin_mismatch*, o endereço no passo 6 não coincide com o do site — corrige-o (pode demorar uns minutos a ter efeito).
- Os eventos ficam a verde, marcados como “livre” e com alerta à hora escolhida.

---

## Cuidados com os dados

Os dados ficam só neste telemóvel (no armazenamento da app). Se apagares a app do ecrã principal ou os dados do navegador, perdes os registos. **Exporta uma cópia de vez em quando** (roda dentada → Exportar cópia) e guarda-a, por exemplo, no Google Drive ou no iCloud.
