# 🚪 Guia rápido: dsh-our-free-model — modelos de fronteira sem API key no DeepSeek Harness (PT · ES)

[🇪🇸 Versión en español](README.md)

Uma única página para quem quer usar modelos de fronteira sem pagar contas nem se cadastrar: **dsh-our-free-model** (de Ebony-Vinyl) é um plugin para o **DeepSeek Harness (dsh)**. Você instala e o seletor de modelos passa a mostrar DeepSeek V4.1 Flash, Kimi K3 e outros modelos — sem login, sem cadastro e sem API key. Esta folha resume três coisas: como instalar (dois passos), de onde sai esse acesso "grátis" e como auditar tudo você mesmo antes de confiar.

**Autor:** Ezra-Zhao · Outubro de 2026

Projeto original: https://github.com/Ebony-Vinyl/dsh-our-free-model (licença MIT; mais de 36 mil estrelas em outubro de 2026) · O harness: DeepSeek Harness (`dsh`), também MIT.

> **Nota de autoria:** guia original de síntese do autor; não reproduz a documentação do projeto. Tudo o que está afirmado aqui foi conferido com o README e o código público do repositório em outubro de 2026.

> ⚠️ **Honestidade acima de tudo:** "grátis" significa que hoje dois gateways públicos de terceiros (OpenCode Zen e Kilo AI) oferecem um nível gratuito sem chave. Esses gateways não são do autor do plugin nem deste guia: podem limitar o uso, começar a cobrar ou desaparecer a qualquer momento. **Ninguém promete que continuará grátis.** Além disso, "sem limite" é a expressão do projeto: não há um sistema de cotas do plugin, mas o upstream limita por sessão (erro 429) e por região (403).

Apoio e mais: [GitHub Sponsors](https://github.com/sponsors/Ezra-Zhao) · [Gumroad — modelos e cadernos que eu uso](https://ezraflow28.gumroad.com) · [Ko-fi](https://ko-fi.com/ezra777zhao)

---

## 1 · Instalação em dois passos

> 🚫 **Nunca instale pelo npm.** O pacote `dsh-our-free-model` que existe no npm foi empacotado por um terceiro: traz arquivos modificados e não é a compilação revisada do projeto. O próprio repositório avisa isso. Só Releases oficiais ou o código-fonte.

**Passo 1 — Pegue o plugin no repositório oficial.**
Baixe o pacote da seção *Releases* de https://github.com/Ebony-Vinyl/dsh-our-free-model (ou clone o repositório) e extraia numa pasta local.

**Passo 2 — Registre no dsh e reinicie uma vez.**

```bash
dsh plugin --profile web add /caminho/absoluto/dsh-our-free-model
```

`--profile` leva o nome do perfil web que você realmente usa. Depois abra o seletor de modelos da caixa de entrada: os modelos aparecem no grupo **Our Free Model** (os que a sua região não pode usar vão para um grupo separado, *region-limited*). A intensidade de raciocínio se ajusta no mesmo menu (*Effort*).

Notas rápidas:

- A instalação por linha de comando serve apenas para perfis web puros (`dsh web`). Se você usa o app desktop, instale pelo gerenciador de plugins do próprio app (Configurações → Plugins): o perfil desktop é gerenciado pelo app e o comando não consegue escrever nele.
- Não há etapa de compilação nem dependências para instalar: o plugin é JavaScript em texto puro.

## 2 · De onde saem os modelos "grátis": os canais

| Canal | O que é | Precisa de chave? | Limites conhecidos | Privacidade |
|---|---|---|---|---|
| **Faixa gratuita (OpenCode Zen)** | Gateway público sem chave da OpenCode; é a fonte principal de modelos do seletor | Não: usa uma credencial pública fixa, não uma sua | Cota contabilizada por sessão → 429 se passar; 403 conforme a região; a lista de modelos é atualizada a partir do upstream | Seus prompts viajam para a OpenCode como em qualquer API de modelos |
| **Kilo AI (pool gratuito público)** | Gateway público da Kilo AI; o pool gratuito são os modelos marcados `isFree`, incluindo `kilo-auto/free` (rota automática) | Não: sem conta, sem chave, sem sessão | A oferta e as condições são definidas pela Kilo e podem mudar | ⚠️ A Kilo declara na ficha desses modelos que **os prompts podem ser registrados e usados para melhorar o serviço dela** |
| **EAC (só desktop)** | Canal de copagamento mantido pelo mantenedor do repositório; só aparece nos apps desktop do dsh | Exige login com GitHub **e** ter dado star no repositório; a credencial vai cifrada e selada | Só usuários autorizados; não existe na linha de comando | O tráfego passa pelo gateway do próprio mantenedor |

### Extra: compartilhe esses modelos com suas outras ferramentas (porta local)

O plugin pode abrir uma porta local compatível com OpenAI para que outras ferramentas da sua máquina chamem os mesmos modelos:

1. Configurações → Our Free Model → **Encaminhamento local**: ative, copie a *base URL* e gere sua chave local.
2. A porta solicitada por padrão é **18899**; se estiver ocupada, o plugin escuta na próxima livre e o painel mostra a porta real. Escuta **somente em 127.0.0.1** e rejeita qualquer requisição sem chave.

```bash
curl http://127.0.0.1:18899/v1/models -H "Authorization: Bearer <sua-chave-local>"
# Endpoints: POST /v1/chat/completions · /v1/responses · /v1/messages (formato Anthropic)
```

Existe ainda um "acesso LAN" opcional (desligado por padrão) com **outra** chave, diferente: ative apenas em redes de confiança, porque quem tiver essa chave consome a sua faixa gratuita.

## 3 · Segurança: audite você mesmo antes de confiar

### 3.1 Tudo o que o plugin contata (segundo a documentação e o código dele)

| Uso | Destino | Credencial que viaja |
|---|---|---|
| Inferência da faixa gratuita | `POST opencode.ai/inference/v1/chat/completions` (também `/responses` e `/messages`, conforme o modelo) | `Bearer public` — credencial pública da faixa, nunca uma sua |
| Lista de modelos (faixa gratuita) | `GET opencode.ai/inference/v1/models` | A mesma |
| Inferência Kilo | `POST api.kilo.ai/api/gateway/chat/completions` | Nenhuma |
| Lista de modelos Kilo | `GET api.kilo.ai/api/gateway/models` | Nenhuma |
| Avisos e lista de atualização | `feed/*.json` deste repositório (`raw.githubusercontent.com`; reserva: `cdn.jsdelivr.net`) | Nenhuma |
| Detectar sua região | `api.ipify.org` / `ipinfo.io` / `ipapi.co` (só leem seu IP público e seu país) | Nenhuma |

Segundo o projeto, essa tabela é **todo** o tráfego de saída dele: sem pools de contas e sem intermediários. O gateway EAC (só desktop) é o único destino adicional, e é o gateway do próprio mantenedor.

**E o que não está na tabela?** Não há uma lista fechada publicada para os dez "canais de contas" opcionais (Cline, Gemini e outros): cada um fala com o serviço do seu provedor dentro do harness. Método de autochecagem: o código é JavaScript legível — antes de entrar em qualquer canal, revise os destinos em `src/upstream.js` e `src/kilo.js` e procure as URLs de saída do canal que você for usar.

### 3.2 O que o projeto declara sobre privacidade (síntese fiel)

- **O plugin é um cliente, não um serviço de modelos:** todas as respostas são geradas e transmitidas pelo upstream que você escolher.
- **Seus prompts, os resultados de ferramentas e as imagens anexadas são enviados ao upstream** como parte normal da requisição — igual a qualquer API de modelos. Fora isso, o plugin afirma não enviar mais nada: o painel de uso, as configurações e as chaves ficam na sua máquina (`DSH_HOME/our-free-model/`).
- **A Kilo pode registrar prompts** no pool gratuito dela (declaração do próprio upstream, citada na tabela de canais).
- Se você colar chaves próprias na "faixa agregada" (75 provedores com a sua key), elas ficam guardadas apenas num `settings.json` local com permissões `0600`; a interface nunca as exibe — só indica se há chave e uma impressão tipo `…abcd`.
- **As atualizações dentro do app são assinadas:** o manifesto leva assinatura Ed25519 verificada contra uma chave fixada no plugin e cada arquivo é conferido por SHA-256; um espelho adulterado só consegue fazer a atualização falhar.

### 3.3 Lista de autochecagem (antes de usar)

- [ ] Você instalou a partir dos *Releases* oficiais do repositório (ou clonando o código)? **Jamais `npm install dsh-our-free-model`.**
- [ ] Você olhou a tabela 3.1 e aceita que seus prompts serão processados por um upstream de terceiros?
- [ ] **Nada sensível pelas faixas gratuitas:** nem senhas, nem chaves, nem dados pessoais, nem segredos da empresa. Para produção ou dados sensíveis, sua própria API paga.
- [ ] Você conhece o risco relatado pela comunidade? Na *issue* #454 do próprio repositório, vários usuários contam que, depois de usar o plugin, a OpenCode marcou o IP deles como "tráfego abusivo" (erros *free tier can only be used from within OpenCode* e *Detect Abuse Traffic*) e **todos os modelos gratuitos da rede local deles pararam de funcionar, mesmo depois de desinstalar o plugin**; um usuário fala de 48 horas bloqueado. Não é um comportamento documentado pelo autor: é um risco relatado por usuários. Decida se a sua rede pode assumi-lo (a própria mensagem de erro sugere desligar VPN/proxy se ele aparecer).
- [ ] O encaminhamento local continua em `127.0.0.1` e com chave? O acesso LAN está desligado ou só numa rede de confiança?
- [ ] Está claro que "ilimitado" não significa garantido? O upstream pode limitar por sessão (429), bloquear por região (403) ou retirar modelos do seletor sem avisar.

---

*Guia independente, sem afiliação com Ebony-Vinyl, DeepSeek, OpenCode ou Kilo AI. Os nomes e marcas pertencem aos seus proprietários. Este guia é distribuído sob a licença MIT (ver `LICENSE`); o projeto original também é MIT.*
