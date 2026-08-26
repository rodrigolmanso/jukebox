# Jukebox + Videoke com IA — Documento de Requisitos

> Versão 0.1 — 26/08/2026 · [English version](./requirements.en.md)

## 1. Visão do produto

Uma plataforma que mistura **jukebox social** com **karaokê (videoke)** potencializado por IA:

- O usuário escolhe uma música do catálogo (ou sugere a partir do seu app de streaming favorito).
- A IA separa o canal de voz do instrumental, gerando a versão karaokê sob demanda.
- O sistema exibe a **letra sincronizada** e **pontua o canto** em tempo real, avaliando **entonação (pitch)** e **ritmo (timing)**.
- No modo jukebox, uma fila colaborativa controla o que toca na festa ou no estabelecimento.

**Modelo híbrido**: o produto nasce B2C (uso em casa e festas) e evolui para B2B (bares, restaurantes e casas de eventos), onde há maior potencial de receita recorrente e microtransações.

**Proposta de valor**:
- Para o usuário final: qualquer música vira karaokê com pontuação divertida e competitiva, sem depender de catálogos limitados de karaokê tradicionais.
- Para o estabelecimento: entretenimento que aumenta permanência e consumo, com gestão de fila, monetização integrada e conformidade com direitos autorais (ECAD).

## 2. Personas e cenários

| Persona | Cenário |
|---|---|
| **Cantor casual** | Em casa, escolhe uma música, canta com letra na TV e compete com amigos pelo placar. |
| **Host de festa** | Cria uma "sessão de festa"; convidados entram via QR code, sugerem músicas e votam na fila. |
| **Dono de bar** | Assina o plano B2B; o telão roda o videoke, clientes pagam para furar fila ou dedicar músicas; recebe relatório de execuções para o ECAD. |
| **Cliente do bar** | Escaneia o QR na mesa, sugere uma música do Spotify/Deezer, entra na fila para cantar e acompanha sua pontuação no telão. |

## 3. Requisitos funcionais

### 3.1 Catálogo & Jukebox

- **RF-01** — Catálogo próprio de músicas com metadados (título, artista, álbum, ISRC, gênero, idioma, duração, capa) e busca com filtros.
- **RF-02** — Sugestão de músicas a partir de apps de streaming — Deezer, YouTube Music, Spotify, Amazon Music — via APIs de busca/metadados e deeplinks. *Nota legal: as APIs desses serviços permitem busca e metadados, mas **não** a reprodução do áudio completo fora dos seus apps (ver §7).*
- **RF-03** — Fila colaborativa: qualquer participante da sessão pode sugerir; a fila é ordenada por votação e/ou prioridade paga.
- **RF-04** — Entrada na sessão via QR code (festa ou mesa do estabelecimento), sem fricção (login opcional para convidados).
- **RF-05** — Curadoria: playlists temáticas, top da semana, recomendações personalizadas por histórico.
- **RF-06** — Ingestão de faixas: pipeline que recebe o áudio licenciado, extrai metadados, roda a separação de voz e o alinhamento de letra, e publica no catálogo.

### 3.2 Videoke (karaokê com IA)

- **RF-10** — **Separação de voz/instrumental** via modelo de source separation (Demucs ou equivalente), executada sob demanda na primeira solicitação e **cacheada** (processa 1x por música).
- **RF-11** — **Letra sincronizada** em nível de palavra (estilo karaokê): obtenção da letra via provedores licenciados (ex.: Musixmatch/LyricFind) + **alinhamento forçado** (forced alignment) do texto com o áudio vocal separado para gerar timestamps por palavra.
- **RF-12** — **Pontuação de canto** em tempo real no dispositivo:
  - *Entonação*: extração de pitch da voz do usuário (CREPE ou autocorrelação otimizada) comparada à *pitch track* de referência pré-computada da voz original.
  - *Ritmo*: alinhamento de onsets/sílabas cantadas contra os timestamps da letra.
  - Score final combinando pitch + timing, com multiplicadores de combo, estrelas e feedback visual ao vivo (barra de pitch estilo "singstar").
- **RF-13** — Modos de jogo: solo, dueto (2 microfones/celulares), batalha (mesma música, placares comparados) e modo festa (ranking da sessão).
- **RF-14** — Controle da mixagem durante a performance: volume da voz-guia original (0–100%), tom (transposição ±6 semitons) e andamento.
- **RF-15** — Gravação da performance (áudio, opcionalmente vídeo) com consentimento explícito, para replay e compartilhamento.

### 3.3 Modo TV / telão

- **RF-20** — Tela dedicada (web fullscreen ou app de TV) exibindo: letra sincronizada, vídeo/visual de fundo, barra de pitch, placar e próximos da fila.
- **RF-21** — Pareamento de celulares com a TV via QR code; o celular atua como controle remoto e microfone.
- **RF-22** — Espaços de anúncio no telão entre músicas (ver §4).

### 3.4 Contas & sessões

- **RF-30** — Cadastro/login (e-mail, Google, Apple) e perfil com avatar, histórico de performances e estatísticas.
- **RF-31** — Sessões de festa: host cria, define regras (votação, limite por pessoa), convidados entram sem conta (guest) ou logados.
- **RF-32** — Perfis de estabelecimento (B2B): múltiplos ambientes/telões, equipe com papéis (gerente, operador).

### 3.5 Billing

- **RF-40** — Planos B2C: **Free** (com anúncios, catálogo parcial, N músicas/dia) e **Premium** (assinatura mensal/anual: sem anúncios, catálogo completo, gravações, estatísticas avançadas).
- **RF-41** — Planos B2B: licença mensal por estabelecimento (por telão/ambiente), incluindo dashboard e relatórios de direitos autorais.
- **RF-42** — Microtransações: créditos consumíveis para furar fila, dedicatórias no telão, escolha prioritária etc.
- **RF-43** — Integração de pagamento: Stripe (web/B2B) + In-App Purchase (Apple/Google) no mobile; notas fiscais para B2B.
- **RF-44** — Gestão de assinatura: upgrade/downgrade, cancelamento, trial, dunning (recuperação de pagamento falho).

### 3.6 Direitos autorais

- **RF-50** — **Log imutável de execuções**: cada reprodução registra música (ISRC/ISWC), data/hora, contexto (B2C ou estabelecimento X), duração executada. Armazenamento append-only com trilha de auditoria.
- **RF-51** — Relatórios de execução exportáveis (CSV/planilha) no formato exigido pelo **ECAD** e entidades equivalentes em outros países, por período e por estabelecimento.
- **RF-52** — Gestão de catálogo por licença: cada faixa vinculada à sua origem de licenciamento; bloqueio automático de faixas com licença expirada; fluxo de takedown.
- **RF-53** — Consentimento e direitos sobre gravações dos usuários (a performance gravada pertence ao usuário; a obra permanece dos detentores).

## 4. Monetização

### 4.1 Anúncios (tier Free e telão)

- Banner e intersticial no app (free tier).
- **Anúncio em áudio/vídeo entre músicas** — momento natural de pausa, alta atenção da audiência.
- Telão: cartela "a próxima música é um oferecimento de..." e rodapé patrocinado durante a fila.
- **Anúncios locais do estabelecimento** (B2B upsell): o bar vende seu próprio espaço no telão (promoções de bebidas, cardápio) — o app cobra pela feature.

### 4.2 Assinaturas

- Premium B2C (sem anúncios, catálogo completo, gravações, tom/andamento ilimitados, estatísticas).
- Plano família/festa (até N contas ou sessões ilimitadas).
- B2B por telão/ambiente com faixas de preço por porte do estabelecimento.

### 4.3 Microtransações

- **Furar fila** pagando (dinâmico: preço sobe conforme tamanho da fila).
- **Dedicatórias** exibidas no telão ("Parabéns, Ana! 🎉").
- Créditos de música no modo jukebox B2B (o clássico "ficha" da jukebox, digital).
- Cosméticos: temas do player, avatares, molduras de placar.

### 4.4 Receita B2B adicional

- Comissão sobre microtransações realizadas dentro do estabelecimento.
- Dashboard de analytics para o dono (horários de pico, músicas mais pedidas, receita gerada) — tier avançado pago.
- Campeonatos/ligas de karaokê com inscrição paga e patrocínio.

### 4.5 Crescimento/viralização

- Compartilhamento de clipes das performances (com marca d'água do app) em redes sociais.
- Rankings públicos semanais por cidade/música; desafios entre amigos.
- Programa de indicação (créditos por convite).

## 5. Requisitos não-funcionais

- **RNF-01 Latência**: o scoring roda **no dispositivo** (WebAudio/áudio nativo) contra a pitch track pré-computada; latência de captura-análise < 50 ms; nenhuma dependência de rede durante a performance.
- **RNF-02 Custo de IA**: cada música é processada **uma única vez** (separação + alinhamento + pitch track) e cacheada em object storage; custo alvo < US$ 0,05/faixa em GPU spot.
- **RNF-03 Disponibilidade**: 99,5% para o serviço de sessão/fila; degradação graciosa (modo offline parcial no app com faixas já baixadas — premium).
- **RNF-04 Privacidade (LGPD/GDPR)**: gravações de voz são dado pessoal — consentimento explícito, retenção configurável, exclusão sob demanda; dados de menores com atenção redobrada.
- **RNF-05 Escalabilidade**: workers de IA autoescaláveis por fila de jobs; picos de sexta/sábado à noite (padrão de uso de bares).
- **RNF-06 Segurança**: pagamento via provedores PCI-compliant (sem armazenar cartão); áudio do catálogo servido com URLs assinadas e DRM leve para evitar extração.
- **RNF-07 Acessibilidade e i18n**: interface pt-BR e en no lançamento; letras em qualquer idioma; modo daltônico na barra de pitch.

## 6. Arquitetura proposta (alto nível)

```
┌─────────────┐  ┌──────────────┐  ┌─────────────┐
│  PWA (Next) │  │ Mobile (RN/  │  │  TV / Telão │
│  jukebox +  │  │ Expo) mic +  │  │  (web full- │
│  videoke    │  │ scoring      │  │  screen)    │
└──────┬──────┘  └──────┬───────┘  └──────┬──────┘
       │    realtime (fila, placar) │
       └──────────┬─────────────────┘
            ┌─────▼──────┐      ┌────────────────┐
            │  API core   │─────▶│ Billing (Stripe│
            │ (Node/Next) │      │  + IAP stores) │
            └─────┬──────┘      └────────────────┘
        ┌─────────┼──────────────┐
  ┌─────▼────┐ ┌──▼─────────┐ ┌──▼────────────┐
  │ Postgres │ │ Job queue  │ │ Object storage │
  │ catálogo │ │ (pipeline  │ │ áudio, stems,  │
  │ users,   │ │  de IA)    │ │ pitch tracks,  │
  │ exec.log │ └──┬─────────┘ │ letras .lrc    │
  └──────────┘    │           └────────────────┘
            ┌─────▼─────────────────┐
            │ Workers GPU:          │
            │ 1. Demucs (stems)     │
            │ 2. Forced alignment   │
            │    (letra → timestamps│
            │ 3. Pitch track (CREPE)│
            └───────────────────────┘
```

Pontos-chave:

- **Pipeline de IA assíncrono**: ao entrar no catálogo (ou na 1ª solicitação), a faixa passa por separação (Demucs) → alinhamento da letra → extração da pitch track de referência. Resultados cacheados; a reprodução é sempre servida do cache.
- **Scoring no cliente**: o app baixa `instrumental + letra sincronizada + pitch track` e faz captura/análise do microfone localmente, enviando só o score/telemetria — elimina latência de rede e custo de servidor em tempo real.
- **Realtime** (fila, votação, placar ao vivo): WebSockets no backend (Vercel Functions com Fluid Compute suporta WebSockets) ou serviço realtime dedicado.
- **Log de execuções**: tabela append-only no Postgres + exportação periódica para relatórios ECAD.

## 7. Riscos e questões legais

| Risco | Impacto | Mitigação |
|---|---|---|
| **Licenciamento do catálogo**: reproduzir fonogramas exige licença dos detentores (gravadoras/editoras), além da execução pública (ECAD). Criar versão karaokê é **obra derivada** — pode exigir licença específica. | Alto (bloqueante) | Começar com catálogo licenciado via agregadores/distribuidores de karaokê; consultar advogado de propriedade intelectual antes do lançamento; ECAD cobre execução pública, não a reprodução/derivação. |
| **APIs de streaming**: Spotify/Deezer/YT Music **não permitem** tocar o áudio completo fora dos seus apps. | Alto | Usar as APIs apenas para busca/metadados/preview e deeplink; a reprodução no videoke usa sempre o catálogo próprio licenciado. |
| **Qualidade da separação de voz** varia por gênero musical/mixagem. | Médio | Pipeline com métrica de qualidade automática; fallback para versões instrumentais oficiais quando existirem. |
| **Custo de GPU** em picos de ingestão. | Médio | Cache agressivo, processamento em lote com instâncias spot, priorização por demanda. |
| **Latência de microfone no browser** (PWA) pode prejudicar o scoring. | Médio | Calibração automática de offset por dispositivo; app nativo como caminho premium de precisão. |
| **LGPD** sobre gravações de voz. | Médio | Consentimento explícito, retenção mínima, exclusão sob demanda. |

## 8. Roadmap por fases

| Fase | Escopo | Critério de saída |
|---|---|---|
| **F0 — Validação** | Requisitos (este doc), validação legal do licenciamento, protótipo do pipeline de IA (separação + alinhamento + scoring) com ~20 músicas. | Pipeline gera karaokê jogável com score confiável. |
| **F1 — MVP Videoke B2C** | PWA: catálogo inicial, player karaokê com letra sincronizada, scoring solo, contas. | Usuários completam músicas e voltam (retenção D7). |
| **F2 — Jukebox social** | Sessões de festa, QR code, fila com votação, modo TV/telão, dueto/batalha, sugestões via APIs de streaming. | Sessões multiusuário estáveis; NPS de festa. |
| **F3 — Monetização** | Billing (free/premium, Stripe + IAP), anúncios (app e entre músicas), microtransações (furar fila, dedicatórias). | Receita recorrente; conversão free→premium. |
| **F4 — B2B** | Planos por estabelecimento, dashboard, anúncios locais, relatórios ECAD, mobile nativo para scoring de precisão. | Primeiros estabelecimentos pagantes; relatório ECAD aceito. |

## 9. Métricas de sucesso

- **Produto**: músicas cantadas/sessão, retenção D1/D7/D30, duração média da sessão de festa, taxa de conclusão de música.
- **IA**: precisão do alinhamento de letra (erro < 200 ms/palavra), correlação do score com avaliação humana, taxa de faixas com separação aprovada.
- **Receita**: conversão free→premium, ARPU, receita por estabelecimento/mês, receita de anúncios por mil músicas (eCPM entre músicas).
- **B2B**: churn de estabelecimentos, receita de microtransações por casa, tempo de permanência dos clientes nas noites de karaokê.
