# Instalar o Time de agentes no OpenBot (versão 1.0.3)

Estas instruções são para o agente do OpenBot que recebeu o pedido. Quem pediu tem ou cuida de uma empresa e não programa. Leia tudo antes de começar e siga na ordem.

**O que a instalação faz:** baixa um pacote, confere se ele chegou inteiro, cria a pasta da empresa dentro da pasta compartilhada do OpenBot e cria 16 agentes e 3 canais com as ferramentas do próprio OpenBot. Nada pede senha, e nada que já existe é alterado ou apagado.

## Como falar com a pessoa

- Português do Brasil, frases curtas, sem termo técnico. Não mostre comando, código nem erro em inglês.
- Uma linha antes de cada etapa, para ela saber o que está acontecendo.
- Nunca peça senha, cartão ou código. Nunca use modo administrador. Nunca apague nada nem ofereça apagar.
- Falhou? Tente mais uma vez. Falhou de novo? Pare, diga o que não funcionou e o que ela pode fazer. Não invente outro caminho nem baixe de outro lugar.

**No PowerShell do Windows, os acentos podem chegar trocados** (`Ã§` ou `├º` no lugar de `ç`). Leia todo texto com `Get-Content -Raw -Encoding UTF8 ARQUIVO`. Este guia apareceu assim? Baixe de novo com `curl.exe -o`, para um arquivo, e leia desse jeito.

## 1. Confira se você está no OpenBot

Você vai usar estas ferramentas do OpenBot: `list_agents`, `read_agent`, `create_agent`, `list_sections`, `create_section`, `assign_agent_section`, `list_channels` e `create_channel`. Se não estiverem na sua lista, procure pelo nome na busca de ferramentas.

**Não tem `create_agent` de jeito nenhum?** Então esta conversa não é no OpenBot. Explique e pare: "Esta equipe foi feita para o OpenBot. Baixe em openbot.run, abra, escolha a sua inteligência artificial e cole esta mesma mensagem na conversa com o primeiro agente."

## 2. Veja como está, explique e pergunte o nome da empresa

Antes de falar com ela, veja duas coisas:

1. **A equipe já está neste computador?** Chame `list_agents`. Algum agente tem a descrição que começa com "Equipe" e o nome de uma empresa, com ou sem "(Mojak" e um número depois? Então a equipe já está, e esse é o nome da empresa. Nenhum tem? Olhe dentro de cada pasta da pasta compartilhada do OpenBot (nas suas instruções ela aparece como "shared directory"). Alguma tem `equipe/versao.txt` ou uma pasta `equipe-antiga-...`? Então também já está, e a instalação parou antes de criar os agentes.
2. **Qual é a sua inteligência artificial?** Chame `read_agent`, sem argumento. Provedor `opencode` com um modelo que termina em "free", ou com o `big-pickle`, é a grátis do OpenBot.

**A equipe já está?** Time de agentes é o nome deste pacote, não de uma empresa. A equipe que você achou é ele, com o nome da empresa dela. Pergunte com `ask_user`: "A equipe da empresa X já está neste computador. É para continuar ou atualizar essa?", com as opções "Sim, é essa" e "Não, é outra empresa". É essa? Use a pasta e o nome que já existem e vá para **Continuar ou atualizar**, no fim. Só achou a pasta, sem nenhum agente? Pergunte também como se escreve o nome da empresa, porque o da pasta não tem acento nem maiúscula.

**Não está, ou é outra empresa?** Em uma mensagem curta, conte:

- são 16 agentes, de graça: direção, marketing, vendas, atendimento, financeiro e administrativo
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
P="$PWD/time-de-agentes-1.0.3"; mkdir -p "$P"
curl -fsSL --retry 2 "ENDERECO/time-de-agentes-1.0.3.zip" -o "$P/pacote.zip" && { shasum -a 256 "$P/pacote.zip" 2>/dev/null || sha256sum "$P/pacote.zip"; }
```

Windows, no PowerShell:

```powershell
$p = "$PWD\time-de-agentes-1.0.3"; New-Item -ItemType Directory -Force $p | Out-Null
curl.exe -fsSL --retry 2 "ENDERECO/time-de-agentes-1.0.3.zip" -o "$p\pacote.zip"
(Get-FileHash "$p\pacote.zip" -Algorithm SHA256).Hash.ToLower()
```

Se o `ENDERECO` for uma pasta do computador, copie o arquivo em vez de baixar.

O resultado precisa ser exatamente este:

`a1f821f35ddd9000af813fcae8028591903a03dccd35e191ee7ed359a91dce73`

Deu diferente? O download veio errado ou o arquivo foi trocado. Não abra. Espere cinco minutos, baixe este guia e o pacote de novo e, se continuar, pare e avise.

## 4. Crie a pasta da empresa

Mac, Linux ou Git Bash:

```sh
P="$PWD/time-de-agentes-1.0.3"; D="PASTA"
unzip -q -o "$P/pacote.zip" -d "$P" && if [ -e "$D" ]; then echo "JA EXISTE: pule para a parte Continuar ou atualizar, no fim do guia"; else mkdir -p "$D.nova" && cp -R "$P/time-de-agentes/." "$D.nova/" && mv "$D.nova" "$D" && ls "$D" "$D/equipe/agentes"; fi
```

Windows, no PowerShell:

```powershell
$ErrorActionPreference = "Stop"; $p = "$PWD\time-de-agentes-1.0.3"; $d = "PASTA"
Expand-Archive "$p\pacote.zip" $p -Force
if (Test-Path $d) { "JA EXISTE: pule para a parte Continuar ou atualizar, no fim do guia" } else { New-Item -ItemType Directory -Force "$d.nova" | Out-Null; Copy-Item "$p\time-de-agentes\*" "$d.nova" -Recurse -Force; Rename-Item "$d.nova" (Split-Path $d -Leaf); Get-ChildItem $d, "$d\equipe\agentes" -Name }
```

Confira se apareceram `COMECE-AQUI.html`, `empresa`, `entrada`, `aprovar`, `trabalho` e `equipe`, com 6 arquivos numerados e o `canais.md` em `equipe/agentes`.

## 5. Crie os agentes

1. Chame `list_agents` e `list_sections`. Guarde em qual pasta da barra lateral você está agora, ou se não está em nenhuma. O seu próprio id vem em `read_agent`, sem argumento.
2. Crie com `create_section` uma pasta da barra lateral com o nome da `EMPRESA`. Já existe? Use a que existe.
3. Mude você mesmo para ela, com `assign_agent_section`. Assim os agentes novos já nascem no lugar certo.
4. Abra os arquivos de `PASTA/equipe/agentes/`, inteiros, um de cada vez, **de trás para a frente**: `6-financeiro-e-administrativo.md` (Lara - Analista, Cris - Administrativo, Otto - Financeiro), `5-vendas-e-atendimento.md` (Nina - Atendimento, Beto - Vendedor, Malu - Prospecção), `4-marketing.md` (Íris - Radar, Lia - Site, Rafa - Gestor de tráfego), `3-marketing.md` (Nico - Redator, Theo - Editor de vídeo), `2-marketing.md` (Duda - Designer, Bia - Social media, Caio - Diretor de marketing), `1-diretoria.md` (Davi - Revisor, Léo - Diretor-geral). Siga essa ordem também dentro de cada arquivo e crie um agente por vez, esperando um terminar para começar o outro. No OpenBot, o último criado fica em cima, e quem precisa ficar no topo é o Léo. Para cada agente do arquivo, procure em `list_agents` o nome dele e também o nome seguido de " · " e o nome da `EMPRESA`, como "Duda - Designer · Padaria Dona Célia":
   - **Não está lá:** algum outro da lista tem, no começo da descrição, "Equipe", o nome da `EMPRESA` e a mesma frase do arquivo? A pessoa só trocou o nome dele. Pule. Nenhum tem? Crie com o nome do arquivo.
   - **Está, e a descrição começa com "Equipe" e o nome da `EMPRESA`:** já foi criado. Pule.
   - **Está, mas a descrição começa de outro jeito:** veja ela inteira com `read_agent`. Tem a linha "Pasta da empresa:" com a sua `PASTA`? É desta equipe, e a pessoa mudou o texto ou parou o agente. Pule. Não tem? É de outra equipe ou de outro assunto: não mexa nele, e crie o novo com o nome seguido de " · " e o nome da `EMPRESA`.
5. Para criar, chame `create_agent` com `name`, `title`, `avatarHue`, `description` e `initialMessage` **iguais aos do arquivo que você acabou de abrir**, nunca de memória: mesmas palavras, mesmos acentos, mesmas quebras de linha. Troque só `{{EMPRESA}}` e `{{PASTA}}` pelos seus valores. Não passe `provider`, `model` nem `folders`.
6. A cada arquivo terminado, diga à pessoa em uma linha quem chegou.

**As apresentações.** Cada agente novo se apresenta na conversa dele, e o OpenBot manda uma cópia para você. Elas são para o dono ler lá. Não repasse, não comente e não responda. Se alguma chegar depois que você terminou, encerre com `routine_no_update`.

**O limite do plano acabou no meio?** Pare e explique: "Já criei X de 16. O limite do seu plano acabou por agora. Quando ele voltar, cole a mesma mensagem aqui, e eu continuo de onde parei. O Léo, que recebe os seus pedidos, é o último a chegar."

## 6. Crie os canais

Canal é uma conversa em que vários agentes trabalham juntos. Abra `PASTA/equipe/agentes/canais.md` e chame `create_channel` para cada canal, com os dados do arquivo, trocando os nomes dos agentes pelos ids deles. Depois coloque o canal, com `assign_agent_section` e o id dele, em outra pasta da barra lateral, com o nome da `EMPRESA` seguido de " - Canais". O nome da pasta aceita até 40 letras: passou, encurte o da empresa. Ela não existe? Crie com `create_section`. Na pasta da equipe, os canais ficariam acima do Léo.

Antes de criar cada um, confira em `list_channels`: já existe um com o mesmo nome, ou com o nome seguido de " · " e o nome da `EMPRESA`, liderado por um agente desta equipe? Pule. Quem lidera é de outra equipe? Não mexa nele, e crie o novo com o nome seguido de " · " e o nome da `EMPRESA`.

## 7. Confira e entregue

1. Chame `list_agents` e `list_channels`: os 16 agentes e os 3 canais estão lá, e nenhum texto ficou com `{{`.
2. Volte para onde você estava na barra lateral, com `assign_agent_section`. Use `sectionId` nulo se você não estava em nenhuma pasta, ou se já começou dentro da pasta desta empresa porque uma instalação anterior parou no meio.
3. Abra o guia para ela: `open "PASTA/COMECE-AQUI.html"` no Mac, `Start-Process "PASTA\COMECE-AQUI.html"` no Windows, `xdg-open` no Linux.
4. Feche em até seis linhas:
   - a equipe está na barra lateral, na pasta com o nome da empresa
   - **o próximo passo: abrir a conversa "Léo - Diretor-geral", que já tem uma mensagem dele, e responder com o site ou o Instagram da empresa**
   - **um clique que só ela pode dar:** na barra lateral, botão direito em "Léo - Diretor-geral", **Fixar**. Assim ele fica sempre no topo, mesmo quando chegar agente novo
   - o guia que abriu no navegador mostra o que pedir a cada um. Fechou? É só escrever ao Léo: "abre o guia"
   - nenhuma conta foi conectada e nenhuma rotina automática foi ligada

Não faça a entrevista sobre a empresa aqui. Quem conduz é o Léo, na conversa dele.

---

## Continuar ou atualizar

Leia `PASTA/equipe/versao.txt`.

- **O arquivo não existe, mas há `empresa/ficha.md`:** uma atualização parou no meio. Faça a etapa 3, abra o pacote e copie dele para dentro da `PASTA` a pasta `equipe` e o `COMECE-AQUI.html`. Depois faça **Atualize os agentes**, abaixo, com a pasta `equipe-antiga-...` mais recente.
- **Nenhum dos dois existe:** a pasta é de outra coisa. Não mexa nela. Use o mesmo nome com `-equipe` no fim e siga da etapa 3.
- **É a versão 1.0.3:** a pasta está pronta, mas isso não diz nada sobre os agentes: a última vez pode ter parado no meio. Faça **Atualize os agentes**, abaixo.
- **É outra versão:** faça a etapa 3 e depois troque só a parte da equipe, com os comandos abaixo. A antiga fica guardada com outro nome. Em `empresa`, só entram arquivos que ainda não existiam. `entrada`, `aprovar` e `trabalho` não são tocadas.

Mac, Linux ou Git Bash:

```sh
P="$PWD/time-de-agentes-1.0.3"; N="$P/time-de-agentes"; D="PASTA"; A="$D/equipe-antiga-$(cat "$D/equipe/versao.txt")"
unzip -q -o "$P/pacote.zip" -d "$P" && [ ! -e "$A" ] && mkdir -p "$D/equipe.nova" && cp -R "$N/equipe/." "$D/equipe.nova/" && mv "$D/equipe" "$A" && mv "$D/equipe.nova" "$D/equipe" && { [ ! -e "$D/COMECE-AQUI.html" ] || cp "$D/COMECE-AQUI.html" "$A/"; } && cp "$N/COMECE-AQUI.html" "$D/"
for f in "$N/empresa/"*; do [ -e "$D/empresa/$(basename "$f")" ] || cp "$f" "$D/empresa/"; done; cat "$D/equipe/versao.txt"
```

Windows, no PowerShell:

```powershell
$ErrorActionPreference = "Stop"; $p = "$PWD\time-de-agentes-1.0.3"; $n = "$p\time-de-agentes"; $d = "PASTA"; $a = "$d\equipe-antiga-" + (Get-Content "$d\equipe\versao.txt")
Expand-Archive "$p\pacote.zip" $p -Force
if (-not (Test-Path $a)) { New-Item -ItemType Directory -Force "$d\equipe.nova" | Out-Null; Copy-Item "$n\equipe\*" "$d\equipe.nova" -Recurse -Force; Rename-Item "$d\equipe" (Split-Path $a -Leaf); Rename-Item "$d\equipe.nova" "equipe"; if (Test-Path "$d\COMECE-AQUI.html") { Copy-Item "$d\COMECE-AQUI.html" $a }; Copy-Item "$n\COMECE-AQUI.html" $d -Force }
Get-ChildItem "$n\empresa" -File | Where-Object { -not (Test-Path "$d\empresa\$($_.Name)") } | Copy-Item -Destination "$d\empresa"
Get-Content "$d\equipe\versao.txt"
```

O último número que aparece precisa ser 1.0.3. Não é? Nada se perdeu: peça para ela fechar as janelas abertas nessa pasta e tente mais uma vez.

### Atualize os agentes

**Trocar os arquivos não muda os agentes.** Cada um guarda o próprio texto no OpenBot, e quem troca é você. Faça os cinco passos, nesta ordem:

1. **Veja quem trocar.** A descrição de cada agente começa com "Equipe", o nome da empresa e o número do texto dele, entre parênteses. O certo agora: os 16 mostram **(Mojak 1.0.3)**. Chame `list_agents` e olhe os 16, um por um. Quem mostra outro número, ou nenhum, está com o texto antigo. Escreva a lista deles. Agente que a pessoa contratou depois não está nos arquivos: não mexa. Ninguém na lista? Vá para o passo 4.
2. **Descubra o que é da pessoa.** Leia `PASTA/empresa/regras.md`, na parte "Ajustes em um agente só": o que está lá continua valendo. Depois chame `read_agent` em cada agente da lista. A linha "Pasta da empresa:" mostra outra pasta? É de outra empresa: tire da lista e não mexa. Procure no texto dele, frase por frase, o que não está em nenhuma pasta `equipe-antiga-...` nem no arquivo novo: foi a pessoa que pôs. Anote essas frases, quem ela chamou de outro jeito (nem só a função, nem o nome do arquivo) e quem está parado (começa com "Parado, não chame.").
3. **Troque, arquivo por arquivo.** Em `PASTA/equipe/agentes/`: `1-diretoria.md` (Léo - Diretor-geral, Davi - Revisor), `2-marketing.md` (Caio - Diretor de marketing, Bia - Social media, Duda - Designer), `3-marketing.md` (Theo - Editor de vídeo, Nico - Redator), `4-marketing.md` (Rafa - Gestor de tráfego, Lia - Site, Íris - Radar), `5-vendas-e-atendimento.md` (Malu - Prospecção, Beto - Vendedor, Nina - Atendimento), `6-financeiro-e-administrativo.md` (Otto - Financeiro, Cris - Administrativo, Lara - Analista). Abra um, inteiro, e troque os agentes dele que estão na lista, um por um, antes de abrir o próximo. **Nunca escreva um texto de memória nem com um programa:** ele sai do arquivo que você acabou de abrir. Para cada agente:
   - Chame `update_profile` com o `agentId` dele e a `description` do arquivo, igual e inteira, com o número, trocando só `{{EMPRESA}}` e `{{PASTA}}`. Só em Davi - Revisor, mande também o `title`: “Confere campanha, anúncio, página, proposta e contrato, e o que mais você pedir”. Só em Duda - Designer, mande também o `title`: “Posts, cartazes, banners e toda arte da empresa”. Só em Nico - Redator, mande também o `title`: “Textos, matérias para o blog e SEO”.
   - **O nome.** Até a versão 1.0.1, era só a função: "Designer". Agora tem um nome curto na frente: "Duda - Designer". O dele ainda é só a função, com ou sem " · " e o nome da `EMPRESA` depois? Mande junto o `name` do arquivo, com esse final, se ele tinha. Já existe um agente de outra empresa com esse nome? Ponha o final também. O nome dele é outro? A pessoa escolheu: não mande `name`.
   - O que é da pessoa vai junto no texto novo. Quem estava parado continua parado: o texto novo começa com "Parado, não chame.", antes do resto.
   - O OpenBot recusou porque passou de 2.000 letras? Não corte nada do arquivo. Escreva a frase da pessoa naquela parte de `PASTA/empresa/regras.md`, com o nome do agente na frente ("Nico - Redator: ..."), e mande a `description` sem ela.
4. **Falta algum agente ou canal?** Crie, como nas etapas 5 e 6. O agente que você acabou de criar entra também no canal dele: veja em `canais.md` onde o nome aparece e, se o canal já existia, acrescente com `update_channel`, em `addMemberAgentIds`. Não mexa em mais nada no canal, nem ponha de volta quem a pessoa tirou. Canal que já existia fica na pasta em que está.
5. **Confira.** Chame `list_agents` de novo. Todos mostram o número certo e o nome novo, ou o que a pessoa escolheu? Quem não mostra ficou para trás: troque. Depois chame `read_agent` nos que você trocou: o texto está inteiro, com o que era da pessoa? Faltou algo? Troque mais uma vez, só esse agente.

No fim, abra o guia, como na etapa 7, e conte em palavras simples o que foi atualizado, quem mudou de nome e o que ficou do jeito dela. Ensine também o clique que deixa o Léo sempre no topo, porque agente novo entra acima dele: botão direito nele, na barra lateral, e **Fixar**.
