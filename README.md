<p align="center">
  <img src="imagens/icone.png" alt="Ícone do Polaris: uma estrela azul de oito pontas" width="160">
</p>

# Polaris - RPG AI Chat

O Polaris é um aplicativo de RPG por chat para Android e Windows. Você escreve o que o seu personagem faz ou fala, e a IA, no papel de Mestre, narra o que acontece.

**[Baixar a versão mais nova](https://github.com/Kewen-silva/polaris-versoes/releases/latest)**

O app é para maiores de 18 anos e está disponível em português, inglês e espanhol.

## Conteúdo

- [O que você pode fazer](#o-que-você-pode-fazer)
- [Como instalar](#como-instalar)
- [Primeiros passos](#primeiros-passos)
- [Como jogar](#como-jogar)
- [Narração por voz](#narração-por-voz)
- [IA local no seu PC](#ia-local-no-seu-pc)
- [Backup](#backup)
- [Atualizações](#atualizações)
- [Privacidade](#privacidade)
- [Problemas comuns](#problemas-comuns)

## O que você pode fazer

- **Criar uma campanha do seu jeito.** Escreva as regras do mundo ou descreva o estilo e deixe a IA montar mundo, regras e NPCs para você revisar.
- **Jogar com ou sem dados.** Escolha entre só história, história com atributos (Força, Destreza e outros) ou atributos com dados. Quem rola o dado é o app, não a IA.
- **Conviver com NPCs que mudam.** O Mestre registra os personagens importantes e atualiza o estado e a relação deles com você.
- **Explorar outros caminhos.** Crie uma linha do tempo a partir de qualquer fala do Mestre, sem apagar a história original.
- **Ser surpreendido.** Com os Segredos do Mestre ligados, a IA guarda planos e reviravoltas que você não consegue ler.
- **Conversar com um personagem.** No modo RP com personagem, a IA não é o Mestre: ela interpreta só um NPC seu. Funciona apenas com a IA local.
- **Mostrar imagens e documentos ao Mestre.** Anexe um mapa, um retrato ou a ficha em PDF à sua mensagem.
- **Ouvir a história.** Escolha uma voz para narrar as mensagens.
- **Escolher a IA de cada campanha.** Uma pode usar o Gemini e outra um programa de IA do seu PC, com vozes diferentes também.

## Como instalar

| Aparelho | Requisito | Arquivo para baixar |
|---|---|---|
| Android | Android 7.0 ou mais novo | `polaris-X.Y.Z.apk` |
| Windows | Windows 10 ou 11, 64 bits | `polaris-X.Y.Z-windows.zip` |

Os arquivos ficam em **Assets**, no fim da página da [versão mais nova](https://github.com/Kewen-silva/polaris-versoes/releases/latest). Baixe o Polaris sempre por aqui.

### Android

1. Baixe o arquivo `.apk` pelo navegador do celular.
2. Abra o arquivo baixado.
3. Se o Android pedir, permita que o navegador ou o gerenciador de arquivos instale apps de fontes desconhecidas.
4. Toque em **Instalar**.

### Windows

1. Baixe o arquivo `.zip`.
2. Extraia tudo para uma pasta só do Polaris. Não abra o programa de dentro do `.zip`.
3. Abra o `polaris.exe`.
4. Se aparecer o aviso "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**.

## Primeiros passos

### 1. Aceite os termos e veja o tutorial

Na primeira abertura, o app mostra os termos de uso e oferece um tutorial que passa por cada tela. Você pode revê-lo em **Configurações** ou no botão **?** das telas.

Os termos mudaram na 2.10.0: agora falam da IA local, dos anexos, da proteção de menores e de que nenhum dado de uso é coletado. Quem já usava o app precisa aceitar de novo.

### 2. Cadastre a sua chave do Gemini

O Mestre usa o Gemini, a IA do Google, com uma chave sua. Criar a chave é grátis.

1. Entre em [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) com a sua conta Google.
2. Clique em **Create API key** (Criar chave de API) e copie a chave.
3. No Polaris, abra **Configurações** e cole a chave em **Chave API Gemini**.
4. Toque em **Salvar Chave**.

A chave funciona como uma senha: não mostre a ninguém, nem em prints. Se preferir não usar o Gemini, veja [IA local no seu PC](#ia-local-no-seu-pc).

### 3. Crie o seu personagem

Em **Personagens Jogáveis**, toque em **Criar novo personagem jogável**, dê um nome e descreva aparência, personalidade e história. Você também pode anexar uma imagem e deixar a IA escrever a descrição. O mesmo personagem serve para várias campanhas.

### 4. Comece uma campanha

Toque em **Nova Campanha** e escolha **Automática** ou **Manual**. A opção **RP com personagem** é explicada em [IA local no seu PC](#rp-com-personagem).

- **Automática:** descreva o estilo ("terror em uma vila de pescadores", por exemplo) e escolha um personagem ou peça um novo. A IA cria o resto, e você revisa tudo antes de começar. É o jeito mais rápido.
- **Manual:** dê um nome, escolha o template, escreva as regras do mundo e vincule o personagem. Ligue **IA inicia a conversa com a cena inicial** se quiser que o Mestre comece.

| Template | Como funciona |
|---|---|
| RPG Narrativo | Só história, sem fichas nem dados. Bom para começar. |
| RPG Narrativo com atributos | A IA usa a ficha dos personagens para decidir o que dá certo. |
| RPG Narrativo com atributos e dados | O app rola um d20, e o Mestre narra o resultado. |
| Livre | Você escreve as regras e decide se usa atributos e dados. |

## Como jogar

Escreva a sua ação e envie. Ações claras rendem histórias melhores: "Saco a espada e pergunto ao guarda quem o mandou" funciona melhor do que "ok".

### Botões das mensagens

| Botão | Onde aparece | O que faz |
|---|---|---|
| Copiar | Todas as mensagens | Copia o texto. |
| Narrar mensagem | Todas as mensagens | Lê o texto em voz alta. |
| Refazer resposta | Falas do Mestre | Gera outra resposta. O app guarda até 3 versões, e você escolhe pelas setas. |
| Criar linha do tempo a partir daqui | Falas do Mestre | Começa uma história paralela daquele ponto. |
| Editar a partir daqui | Suas mensagens | Troca a sua ação e apaga tudo o que veio depois. |
| Apagar a partir daqui | Suas mensagens | Apaga a mensagem e tudo o que veio depois. |

Se quiser só testar outro caminho, crie uma linha do tempo em vez de editar ou apagar.

### Outros recursos do chat

- **Anexos:** o clipe ao lado do campo de texto aceita imagens (JPG, PNG, WEBP) de até 10 MB e documentos (PDF, TXT, MD) de até 15 MB. O arquivo é lido só no envio. Depois, o Mestre se lembra dele por uma descrição curta.
- **Dados:** quando o Mestre pede um teste, aparece o botão **Rolar**. O ícone de dado permite rolar quando você quiser.
- **Capítulos:** a história é dividida em capítulos de até 100 mensagens. Quando um termina, o Mestre escreve um resumo. O ícone de livro mostra os capítulos e as linhas do tempo.
- **Estado de Mundo:** é o resumo da situação atual, que ajuda o Mestre a se lembrar da história. A IA o atualiza sozinha, e você pode corrigir.
- **Status e inventário:** ligue na configuração da campanha para acompanhar vida, dinheiro, itens e condições pelo ícone de mochila.
- **Morte do personagem:** se ele morrer, a história fica só para leitura. Para continuar, edite uma mensagem sua de antes da morte ou crie uma linha do tempo a partir de uma fala anterior.

A **engrenagem** no topo do chat abre a configuração da campanha, com regras, Segredos do Mestre, IA de texto e de voz, narrador, travas de segurança, cores e papel de parede.

### NPCs

O Mestre registra sozinho os NPCs importantes, e você pode criar ou editar os seus em **NPCs**. Marque **Sempre ativo na cena** para companheiros que andam sempre com você. Os demais entram na cena quando são mencionados.

### Recursos opcionais

Estes ficam em **Configurações**:

- **Sugerir ações após cada resposta do Mestre:** mostra 3 ideias do que fazer, para enviar ou editar.
- **Modo Autônomo:** depois de um tempo sem você jogar (de 10 a 60 minutos), a IA decide a próxima ação do seu personagem e continua a história. Cada turno usa a sua cota do Gemini, a menos que a campanha use a IA local.
- **Notificações (Android):** um personagem da sua última campanha chama você de volta quando você passa mais de 1 hora fora.

## Narração por voz

Toque em **Narrar mensagem** em qualquer balão para ouvir. A voz padrão é escolhida em **Configurações**, na seção **Narração por IA**, e cada campanha pode ter a sua.

- **Vozes do Gemini:** usam a mesma chave do Mestre.
- **Vozes do Fish Audio (opcional):** crie uma chave em [fish.audio](https://fish.audio) e salve em **Chave API Fish Audio**. Para adicionar uma voz, cole o link dela em **ID do modelo de voz** e toque em **Adicionar à seleção**. No plano gratuito, escolha o modelo **S3 Pro Free**.
- **Voz do seu PC:** veja a próxima seção.

Os áudios mais recentes ficam guardados no aparelho. Ouvir um deles de novo não gasta outra chamada.

## IA local no seu PC

> [!WARNING]
> Modelos pequenos às vezes erram a ficha do personagem, como o dinheiro ou os itens. Confira de vez em quando pelo ícone de mochila e corrija se precisar.
>
> A geração de texto foi testada com o Ollama. A voz local e os outros programas ainda foram pouco testados. Se algo falhar, desligue a opção: o app volta a usar o Gemini e as vozes de antes.

Você pode trocar o Gemini por um programa de IA que roda no seu computador. O texto e a voz são ligados separadamente. Com o texto local ligado, dá para jogar sem a chave do Gemini. As vozes do Gemini continuam precisando dela.

**Programas de texto:** Ollama, LM Studio, KoboldCpp, Jan, llama.cpp, Text Generation WebUI e LocalAI.

**Programas de voz:** Kokoro-FastAPI, Chatterbox, openedai-speech, LocalAI e KoboldCpp.

Outros programas também podem servir, se tiverem uma API compatível com a da OpenAI.

1. Instale um dos programas no PC, baixe um modelo e ligue o servidor local dele. O Ollama liga o servidor sozinho.
2. No Polaris, abra **Configurações** e vá até **IA local (open source)**.
3. Escolha o programa em **Configurar IA de texto** ou **Configurar voz** e toque em **Procurar**.
4. Escolha o modelo ou a voz e toque em **Testar** ou **Ouvir teste**.
5. Ligue a chave **Usar IA de texto do PC no lugar do Gemini** ou **Usar voz do PC no lugar do Gemini e do Fish Audio**.

**O que muda:** modelos pequenos podem esquecer regras e personagens mais do que o Gemini, e só modelos com visão leem imagens. As travas de segurança do Gemini não existem na IA local. As que você ligar viram apenas um pedido escrito ao modelo. A proibição de conteúdo sexual com menores vai em todos os pedidos e não pode ser desligada.

### No celular, pela rede da casa

1. Deixe o celular e o PC no mesmo Wi-Fi. A rede de visitantes não serve.
2. No PC, permita o acesso pela rede local no programa de IA e no firewall do Windows.
3. No Polaris do celular, escolha o programa e toque em **Procurar**: o app procura o PC na rede. Se ele não aparecer, digite o IP do PC (`192.168.0.10:11434`, por exemplo).

Se parar de funcionar, o IP do PC pode ter mudado: toque em **Procurar** de novo. Não abra essa porta para a internet.

### Uma IA para cada campanha

Na engrenagem da campanha, em **IA de geração e narração**, escolha a **IA de texto** e a **IA de voz** só daquela campanha. Dá para usar a IA local em uma e o Gemini em outra. Basta ter escolhido o modelo ou a voz local em **Configurações**, mesmo com a chave desligada. O app nunca troca uma IA pela outra sozinho.

### Se estiver lento

- **Modo leve:** para PCs sem placa de vídeo. O Mestre recebe instruções mais curtas e responde mais rápido. As sugestões de ação ficam desligadas.
- **Tamanho das respostas do Mestre:** escolha até 80, 150 ou 300 palavras, ou sem limite. O padrão é 150.
- **Modelo e contexto menores** também deixam tudo mais rápido.

A resposta aparece enquanto é escrita. Quando a conversa enche o contexto, a parte antiga vira um resumo.

### Permitir que a IA pense

Com esta opção, o modelo raciocina antes de cada resposta. Ele pode errar menos, mas a resposta demora mais, principalmente em PCs sem placa de vídeo. O raciocínio não aparece no chat nem fica guardado.

Ela vem desligada e fica na configuração da IA de texto do PC. Só funciona em modelos que sabem pensar, como o Gemma 4: toque em **Testar** para conferir.

### RP com personagem

Neste modo não há Mestre: a IA interpreta só um NPC, e você interpreta o seu personagem. Ele funciona apenas com a IA local.

1. Em **Nova Campanha**, escolha **RP com personagem**.
2. Escolha o NPC que a IA vai interpretar, desta campanha ou da Biblioteca Geral, ou toque em **Criar NPC da IA**. Informe a idade dele. **O NPC precisa ter 18 anos ou mais.**
3. Escreva o cenário e a situação inicial.
4. Decida se **A IA também pode mudar o cenário**. Desligado, só você muda, e ela apenas reage.

Fichas, dados, Segredos do Mestre, registro de NPCs e Modo Autônomo não funcionam neste modo.

**RPs criados na 2.10.0:** são convertidos ao abrir. A ficha do personagem que a IA interpretava é copiada para um NPC da campanha, e o original continua em **Personagens Jogáveis**.

## Backup

As campanhas ficam só no seu aparelho. Faça um backup de vez em quando, e sempre antes de desinstalar o app ou trocar de celular.

- **Salvar:** em **Configurações**, toque em **Exportar Tudo (.zip)** e guarde o arquivo fora do aparelho.
- **Restaurar:** no outro aparelho, toque em **Importar Tudo (.zip)**.

O backup leva campanhas, personagens, NPCs e configurações. Ele **não leva as chaves de API nem as imagens**.

Para compartilhar uma aventura, abra a engrenagem da campanha. **Exportar Campanha (.json)** envia a história inteira, e **Compartilhar começo (sem histórico)** envia só o início, para outra pessoa jogar do zero. Quem recebe usa **Importar Campanha (.json)** na tela **Campanhas**.

## Atualizações

O app procura versões novas uma vez por dia e avisa quando encontra. Você também pode tocar em **Procurar atualizações**, em **Configurações**. Suas campanhas continuam no aparelho.

- **Android:** o app baixa o instalador pelo navegador. Abra o arquivo e confirme.
- **Windows:** o app baixa a versão nova, fecha, troca os arquivos e abre de novo.

> [!IMPORTANT]
> No Windows, a atualização a partir da **2.7.0 ou de uma versão anterior** pode parar em uma janela preta. Se acontecer, abra o Gerenciador de Tarefas e finalize o Polaris, sem fechar a janela preta. Outra saída é baixar o `.zip` da versão nova e extrair por cima da pasta do Polaris.

As novidades de cada versão estão na página de [versões](https://github.com/Kewen-silva/polaris-versoes/releases).

## Privacidade

- Campanhas, personagens, NPCs e chaves de API ficam salvos no seu aparelho. Quem faz o Polaris não tem acesso às suas conversas.
- O Polaris não tem servidor próprio e não coleta dados de uso.
- Nas campanhas com o Gemini, as mensagens e os anexos vão direto do seu aparelho para o Google, com a sua chave. **Na conta gratuita do Gemini, o Google pode usar esse conteúdo para melhorar os produtos dele, inclusive com leitura por revisores humanos.** Veja os [termos da API do Gemini](https://ai.google.dev/gemini-api/terms).
- Na narração, o texto vai para o Google ou para o Fish Audio, conforme a voz escolhida.
- Nas campanhas com a IA local, o texto vai direto para o programa no endereço que você configurou. Se a voz for do Gemini ou do Fish Audio, o trecho narrado ainda é enviado a eles: para nada sair, use também a voz local.
- Para procurar atualizações, o app consulta o GitHub, sem enviar nada das suas conversas.

## Problemas comuns

**O Mestre não respondeu.**
Toque em **Reenviar**. O Gemini às vezes fica com alta demanda por alguns segundos.

**O limite do Gemini foi atingido.**
A conta gratuita tem um limite de chamadas por dia, e cada resposta, narração, imagem analisada ou resumo conta. O app tenta trocar sozinho para outro modelo com cota. Se todos acabarem, espere a renovação, à meia-noite do horário do Pacífico (4h ou 5h da manhã em Brasília). Os modelos **Flash Lite** costumam ter o maior limite gratuito.

**A chave do Gemini não funciona.**
Confira se ela foi copiada inteira, sem espaços. Se for uma chave antiga, crie outra no [Google AI Studio](https://aistudio.google.com/app/apikey), porque o Google passou a bloquear algumas chaves criadas sem restrição.

**A IA local não foi encontrada.**
Veja se o programa está aberto, com um modelo carregado e o servidor ligado. No celular, confira também se ele está no mesmo Wi-Fi e se o firewall do Windows permite o acesso, e toque em **Procurar** de novo, porque o IP do PC pode ter mudado.

**O Mestre errou o dinheiro ou os itens.**
Isso acontece às vezes com modelos locais pequenos. Abra o ícone de mochila e corrija a ficha. Se for frequente, tente um modelo maior.

**As imagens sumiram depois de restaurar um backup.**
O backup não leva imagens. Anexe de novo os retratos e os papéis de parede.

**Encontrou outro problema ou tem uma sugestão?**
Abra uma [issue](https://github.com/Kewen-silva/polaris-versoes/issues) contando o que você fez antes do erro, o aparelho e a versão do Polaris, que aparece na tela inicial. A página é pública: não envie chaves de API nem conversas que você não queira mostrar.

---

Este repositório guarda só os instaladores. O código-fonte do Polaris não é público.
