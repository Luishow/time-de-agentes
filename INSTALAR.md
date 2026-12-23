# Instalar a equipe de agentes no OpenBot (Mojak Agents, versão 1.0.0)

Estas instruções são para o agente do OpenBot que recebeu o pedido. Quem pediu tem ou cuida de uma empresa e não programa. Leia tudo antes de começar e siga na ordem.

**O que a instalação faz:** baixa um pacote, confere se ele chegou inteiro, cria a pasta da empresa dentro da pasta compartilhada do OpenBot e cria 15 agentes e 3 canais com as ferramentas do próprio OpenBot. Nada pede senha, e nada que já existe é alterado ou apagado.

## Como falar com a pessoa

- Português do Brasil, frases curtas, sem termo técnico. Não mostre comando, código nem erro em inglês.
- Uma linha antes de cada etapa, para ela saber o que está acontecendo.
- Nunca peça senha, cartão ou código. Nunca use modo administrador. Nunca apague nada.
- Falhou? Tente mais uma vez. Falhou de novo? Pare, diga o que não funcionou e o que ela pode fazer. Não invente outro caminho nem baixe de outro lugar.

**No PowerShell do Windows, os acentos podem chegar trocados** (`Ã§` ou `├º` no lugar de `ç`). Leia todo texto com `Get-Content -Raw -Encoding UTF8 ARQUIVO`. Este guia apareceu assim? Baixe de novo com `curl.exe -o`, para um arquivo, e leia desse jeito.

## 1. Confira se você está no OpenBot

Você vai usar estas ferramentas do OpenBot: `list_agents`, `read_agent`, `create_agent`, `list_sections`, `create_section`, `assign_agent_section`, `list_channels` e `create_channel`. Se não estiverem na sua lista, procure pelo nome na busca de ferramentas.

**Não tem `create_agent` de jeito nenhum?** Então esta conversa não é no OpenBot. Explique e pare: "Esta equipe foi feita para o OpenBot. Baixe em openbot.run, abra, escolha a sua inteligência artificial e cole esta mesma mensagem na conversa com o primeiro agente."

## 2. Veja como está, explique e pergunte o nome da empresa

Antes de falar com ela, veja duas coisas:

1. **A equipe já está neste computador?** Olhe cada pasta dentro da pasta compartilhada do OpenBot (nas suas instruções ela aparece como "shared directory"). Alguma tem `equipe/versao.txt`? O nome da empresa está em `list_agents`: a descrição dos agentes dela começa com "Equipe" e o nome.
2. **Qual é a sua inteligência artificial?** Chame `read_agent`, sem argumento. Provedor `opencode` com um modelo que termina em "free", ou com o `big-pickle`, é a grátis do OpenBot.

**A equipe já está?** Pergunte com `ask_user`: "A equipe da empresa X já está neste computador. É para continuar ou atualizar essa?", com as opções "Sim, é essa" e "Não, é outra empresa". É essa? Use a pasta e o nome que já existem e vá para **Continuar ou atualizar**, no fim.

**Não está, ou é outra empresa?** Em uma mensagem curta, conte:

- são 15 agentes, de graça: direção, marketing, vendas, atendimento, financeiro e administrativo
- eles usam a inteligência artificial que já está ligada no OpenBot dela e gastam desse plano. Criar a equipe leva uns 5 minutos
- eles preparam o trabalho. Postar e enviar, só com o OK dela. Pagar, assinar e apagar, eles nunca fazem
- o OpenBot é grátis para uso pessoal. Para usar em empresa, ele pede uma licença paga: openbot.run/pt/pricing
- só se você estiver na grátis: o limite dela é menor, e ela pode usar o que lê para treinar. Nela, não se põe mensagem de cliente, extrato nem lista de contatos

E pergunte, com `ask_user`, uma pergunta aberta, sem opções: **Qual é o nome da empresa?** Se você estiver na grátis, faça no mesmo cartão uma segunda pergunta: **Você já paga ChatGPT, Gemini ou outra inteligência artificial?**, com as opções "Não, seguir na grátis" e "Sim, quero usar a minha".

**Ela quer usar a dela?** Troque antes de criar os agentes, porque eles nascem com a mesma que você estiver usando:

1. Peça para ela clicar em **Mais**, na barra do lado, depois em **Provedores**, entrar na conta e escrever "entrei" aqui. Termine a sua resposta.
2. No "entrei", veja em `list_models` o provedor dela e o modelo padrão dele. Troque a sua com `update_profile` e peça para ela escrever "pode criar". Termine a sua resposta de novo, porque a troca só vale na próxima.
3. No "pode criar", confira com `read_agent` se trocou e siga daqui.

Com a resposta, monte estes três valores e use sempre os mesmos:

| Valor | O que é | Exemplo |
|---|---|---|
| `EMPRESA` | o nome como ela escreveu, com até 40 letras | Padaria Dona Célia |
| `PASTA` | caminho completo: a pasta compartilhada do OpenBot e, dentro dela, o nome em minúsculas, só com letras sem acento, números e hífen: "Zé & Cia 100%" vira `ze-cia-100`. Não sobrou nenhuma letra? Use `minha-empresa` | /Users/ana/OpenBot/Shared/padaria-dona-celia |
| `ENDERECO` | o endereço deste arquivo, sem o `/INSTALAR.md` do fim. Se ele veio de uma pasta do computador, é essa pasta | |

A `PASTA` já existe? Se for desta empresa, vá para **Continuar ou atualizar**, no fim. Se for de outra, acrescente `-2` ao nome da pasta.

## 3. Baixe e confira

O pacote vai para a sua pasta de trabalho. Mac, Linux ou Git Bash:

```sh
P="$PWD/mojak-agents-1.0.0"; mkdir -p "$P"
curl -fsSL --retry 2 "ENDERECO/mojak-agents-1.0.0.zip" -o "$P/pacote.zip" && { shasum -a 256 "$P/pacote.zip" 2>/dev/null || sha256sum "$P/pacote.zip"; }
```

Windows, no PowerShell:

```powershell
$p = "$PWD\mojak-agents-1.0.0"; New-Item -ItemType Directory -Force $p | Out-Null
curl.exe -fsSL --retry 2 "ENDERECO/mojak-agents-1.0.0.zip" -o "$p\pacote.zip"
(Get-FileHash "$p\pacote.zip" -Algorithm SHA256).Hash.ToLower()
```

Se o `ENDERECO` for uma pasta do computador, copie o arquivo em vez de baixar.

O resultado precisa ser exatamente este:

`5bea39b77fed4c29aa38e697b47bd89a4b85f7b4d559d6d5e29cee26e527947d`

Deu diferente? O download veio errado ou o arquivo foi trocado. Não abra. Espere cinco minutos, baixe este guia e o pacote de novo e, se continuar, pare e avise.

## 4. Crie a pasta da empresa

Mac, Linux ou Git Bash:

```sh
P="$PWD/mojak-agents-1.0.0"; D="PASTA"
unzip -q -o "$P/pacote.zip" -d "$P" && if [ -e "$D" ]; then echo "JA EXISTE"; else mkdir -p "$D.nova" && cp -R "$P/mojak-agents/." "$D.nova/" && mv "$D.nova" "$D" && ls "$D" "$D/equipe/agentes"; fi
```

Windows, no PowerShell:

```powershell
$ErrorActionPreference = "Stop"; $p = "$PWD\mojak-agents-1.0.0"; $d = "PASTA"
Expand-Archive "$p\pacote.zip" $p -Force
if (Test-Path $d) { "JA EXISTE" } else { New-Item -ItemType Directory -Force "$d.nova" | Out-Null; Copy-Item "$p\mojak-agents\*" "$d.nova" -Recurse -Force; Rename-Item "$d.nova" (Split-Path $d -Leaf); Get-ChildItem $d, "$d\equipe\agentes" -Name }
```

Confira se apareceram `COMECE-AQUI.html`, `empresa`, `entrada`, `aprovar`, `trabalho` e `equipe`, com 5 arquivos numerados e o `canais.md` em `equipe/agentes`.

## 5. Crie os agentes

1. Chame `list_agents` e `list_sections`. Guarde em qual pasta da barra lateral você está agora, ou se não está em nenhuma. O seu próprio id vem em `read_agent`, sem argumento.
2. Crie com `create_section` uma pasta da barra lateral com o nome da `EMPRESA`. Já existe? Use a que existe.
3. Mude você mesmo para ela, com `assign_agent_section`. Assim os agentes novos já nascem no lugar certo.
4. Abra os arquivos numerados de `PASTA/equipe/agentes/`, um de cada vez, na ordem. Para cada agente do arquivo, procure o nome dele em `list_agents`:
   - **Não está lá:** crie com o nome do arquivo.
   - **Está, e a descrição começa com "Equipe" e o nome da `EMPRESA`:** já foi criado. Pule.
   - **Está, mas é de outra equipe ou de outro assunto:** não mexa nele. Crie o novo com o nome seguido de " · " e o nome da `EMPRESA`, como "Designer · Padaria Dona Célia".
5. Para criar, chame `create_agent` com `name`, `title`, `avatarHue`, `description` e `initialMessage` **iguais aos do arquivo**: mesmas palavras, mesmos acentos, mesmas quebras de linha. Troque só `{{EMPRESA}}` e `{{PASTA}}` pelos seus valores. Não passe `provider`, `model` nem `folders`.
6. A cada arquivo terminado, diga à pessoa em uma linha quem chegou.

**As apresentações.** Cada agente novo se apresenta na conversa dele, e o OpenBot manda uma cópia para você. Elas são para o dono ler lá. Não repasse, não comente e não responda. Se alguma chegar depois que você terminou, encerre com `routine_no_update`.

**O limite do plano acabou no meio?** Pare e explique: "Já criei X de 15. O limite do seu plano acabou por agora. Quando ele voltar, cole a mesma mensagem aqui, e eu continuo de onde parei."

## 6. Crie os canais

Canal é uma conversa em que vários agentes trabalham juntos. Abra `PASTA/equipe/agentes/canais.md` e chame `create_channel` para cada canal, com os dados do arquivo, trocando os nomes dos agentes pelos ids deles. Depois coloque o canal na mesma pasta da barra lateral, com `assign_agent_section` e o id do canal.

Antes de criar cada um, confira em `list_channels`: já existe um com o mesmo nome, liderado por um agente desta equipe? Pule. Quem lidera é de outra equipe? Não mexa nele, e crie o novo com o nome seguido de " · " e o nome da `EMPRESA`.

## 7. Confira e entregue

1. Chame `list_agents` e `list_channels`: os 15 agentes e os 3 canais estão lá, e nenhum texto ficou com `{{`.
2. Volte para onde você estava na barra lateral, com `assign_agent_section`. Use `sectionId` nulo se você não estava em nenhuma pasta, ou se já começou dentro da pasta desta empresa porque uma instalação anterior parou no meio.
3. Abra o guia para ela: `open "PASTA/COMECE-AQUI.html"` no Mac, `Start-Process "PASTA\COMECE-AQUI.html"` no Windows, `xdg-open` no Linux.
4. Feche em até seis linhas:
   - a equipe está na barra lateral, na pasta com o nome da empresa
   - **o próximo passo: abrir o Diretor-geral, que já deixou uma mensagem, e responder com o site ou o Instagram da empresa**
   - o guia que abriu no navegador mostra o que pedir a cada um. Fechou? É só escrever ao Diretor-geral: "abre o guia"
   - nenhuma conta foi conectada e nenhuma rotina automática foi ligada

Não faça a entrevista sobre a empresa aqui. Quem conduz é o Diretor-geral, na conversa dele.

---

## Continuar ou atualizar

Leia `PASTA/equipe/versao.txt`.

- **O arquivo não existe, mas há `empresa/ficha.md`:** uma atualização parou no meio. Faça a etapa 3, abra o pacote e copie a pasta `equipe` dele para dentro da `PASTA`. Depois siga para a etapa 5.
- **Nenhum dos dois existe:** a pasta é de outra coisa. Não mexa nela. Use o mesmo nome com `-equipe` no fim e siga da etapa 3.
- **É a versão 1.0.0:** a pasta está pronta. Vá para a etapa 5 e crie só o que falta.
- **É outra versão:** faça a etapa 3 e depois troque só a parte da equipe, com os comandos abaixo. A antiga fica guardada com outro nome. Em `empresa`, só entram arquivos que ainda não existiam. `entrada`, `aprovar` e `trabalho` não são tocadas.

Mac, Linux ou Git Bash:

```sh
P="$PWD/mojak-agents-1.0.0"; N="$P/mojak-agents"; D="PASTA"; A="$D/equipe-antiga-$(cat "$D/equipe/versao.txt")"
unzip -q -o "$P/pacote.zip" -d "$P" && [ ! -e "$A" ] && mkdir -p "$D/equipe.nova" && cp -R "$N/equipe/." "$D/equipe.nova/" && mv "$D/equipe" "$A" && mv "$D/equipe.nova" "$D/equipe" && { [ ! -e "$D/COMECE-AQUI.html" ] || cp "$D/COMECE-AQUI.html" "$A/"; } && cp "$N/COMECE-AQUI.html" "$D/"
for f in "$N/empresa/"*; do [ -e "$D/empresa/$(basename "$f")" ] || cp "$f" "$D/empresa/"; done; cat "$D/equipe/versao.txt"
```

Windows, no PowerShell:

```powershell
$ErrorActionPreference = "Stop"; $p = "$PWD\mojak-agents-1.0.0"; $n = "$p\mojak-agents"; $d = "PASTA"; $a = "$d\equipe-antiga-" + (Get-Content "$d\equipe\versao.txt")
Expand-Archive "$p\pacote.zip" $p -Force
if (-not (Test-Path $a)) { New-Item -ItemType Directory -Force "$d\equipe.nova" | Out-Null; Copy-Item "$n\equipe\*" "$d\equipe.nova" -Recurse -Force; Rename-Item "$d\equipe" (Split-Path $a -Leaf); Rename-Item "$d\equipe.nova" "equipe"; if (Test-Path "$d\COMECE-AQUI.html") { Copy-Item "$d\COMECE-AQUI.html" $a }; Copy-Item "$n\COMECE-AQUI.html" $d -Force }
Get-ChildItem "$n\empresa" -File | Where-Object { -not (Test-Path "$d\empresa\$($_.Name)") } | Copy-Item -Destination "$d\empresa"
Get-Content "$d\equipe\versao.txt"
```

O último número que aparece precisa ser 1.0.0. Não é? Nada se perdeu: peça para ela fechar as janelas abertas nessa pasta e tente mais uma vez.

Depois vá para a etapa 5 e crie os agentes e os canais que faltam. Para os que já existem, compare os arquivos novos de `equipe/agentes` com os da pasta antiga. A `description` de algum mudou? Veja com `read_agent` como ela está no agente. Se for igual à antiga, troque com `update_profile`. Se a pessoa tiver mexido nela, deixe como está.

No fim, conte em palavras simples o que foi atualizado e o que ficou do jeito dela.
