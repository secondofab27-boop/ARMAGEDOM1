# ARMAGEDOM Online — Central de Combate

Central de combate para o RPG de mesa ARMAGEDOM, sem mapa. Cada jogador entra com a própria conta Google numa mesa por código, e tudo aparece em tempo real para todos.

**Recursos:** fichas completas (recursos, atributos, status de combate, condições, habilidades, inventário), barras de HP/Energia/Sanidade com Dano e Cura, rolador de d20 com vantagem e desvantagem, iniciativa compartilhada, registro da mesa, painel do mestre com NPCs e exclusão de personagens.

## Arquivos

- `index.html` — o site inteiro (um arquivo só)
- `firestore.rules` — regras de segurança do banco
- `README.md` — este guia

## Como colocar no ar

O site é estático (vai no GitHub Pages), mas contas e tempo real precisam de um banco. Usamos o **Firebase**, que tem plano gratuito.

### 1. Criar o projeto Firebase
1. Acesse https://console.firebase.google.com e clique em **Adicionar projeto**.
2. Em **Build → Authentication → Sign-in method**, ative **Google**.
3. Em **Build → Firestore Database**, clique em **Criar banco de dados** (modo produção).
4. Na aba **Regras** do Firestore, cole o conteúdo de `firestore.rules` e publique.
5. Em **Configurações do projeto (engrenagem) → Seus apps**, adicione um app **Web (`</>`)**. Copie o objeto `firebaseConfig` que aparece.

### 2. Colar as chaves
Abra o `index.html`, procure `FIREBASE_CONFIG` perto do topo do script e substitua `apiKey`, `authDomain`, `projectId` e `appId` pelos seus valores. (Essas chaves podem ficar públicas; quem protege os dados são as regras do passo 1.4.)

### 3. Hospedar no GitHub Pages
1. Crie um repositório no GitHub e envie o `index.html` (e os outros arquivos, se quiser).
2. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Aguarde um minuto. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

### 4. Liberar o domínio no login
No Firebase, em **Authentication → Settings → Domínios autorizados**, adicione `SEU-USUARIO.github.io`. Sem isso o login com Google dá erro.

## Como jogar
1. O mestre entra, clica em **Criar nova mesa** e passa o código de 6 letras.
2. Os jogadores entram com Google, digitam o código e preenchem a ficha.
3. O mestre adiciona inimigos pelo painel e conduz a iniciativa.

## Limitações
- As regras do banco impedem que jogadores editem fichas alheias, mas qualquer pessoa logada que souber o código entra na mesa. Não compartilhe o código publicamente.
- Dano e Cura mexem direto no HP, sem aplicar RD.

## Privacidade (atualizado)
- Cada jogador vê **apenas a própria ficha**. Só o mestre vê todos os personagens.
- Inimigos, NPCs e bosses são **invisíveis para os jogadores**: ficha, iniciativa e ações no registro ficam só com o mestre.
- A iniciativa é sempre **1d20 puro**, sem bônus.
- Essa privacidade é garantida pelas regras do Firestore: **você precisa publicar de novo o `firestore.rules`** (Firestore → Regras → colar → Publicar).
- O registro da mesa e a ordem de iniciativa dos jogadores continuam compartilhados entre os jogadores (nomes e rolagens de d20).

## Novidades (rolador, exportar/importar, foto)
- **Rolador de dados** customizável: `5d20+10`, `2d6+1d4+3`, `4d8-2`. Botões rápidos d4–d100. O mestre pode rolar em segredo.
- **Limpar histórico** do registro da mesa: só o mestre (precisa republicar o `firestore.rules`).
- **Exportar** qualquer personagem que você pode editar (botão na ficha) em arquivo `.json`.
- **Importar**: o mestre importa arquivos `.json` pelo Painel do Mestre; o personagem entra como NPC/boss, invisível para os jogadores.
- **Foto do personagem**: clique no círculo do avatar. A imagem é reduzida para 160×160 e guardada junto com a ficha.

## Código do personagem
- **Copiar código** (botão na ficha): copia o personagem como texto, para guardar, enviar ou duplicar. O código não inclui a foto; para levar a foto, use **Baixar arquivo**.
- **Importar personagem** (cartão na mesa): cole o código ou escolha um arquivo `.json`. Jogador substitui a própria ficha; o mestre adiciona como NPC/boss.
- **Duplicar** (só mestre): cria uma cópia da ficha como NPC.

## Bosses e dados customizados
- **Status com dado** (Dodge, Parry, Resistir, Acerto): o campo aceita uma expressão completa, como `5d20+10`; o 🎲 rola exatamente isso. Um número simples (ex.: `10`) continua rolando 1d20 somando o número.
- **Bosses/inimigos** não têm Atributos, Status de combate, Energia nem Sanidade. Têm HP e uma lista de **Dados** (nome + expressão) que o mestre rola; o resultado aparece para todos no registro como "Inimigo — nome do dado", sem revelar a ficha.

## Fichas com abas e recolhimento
- Cada ficha tem abas laterais: **Recursos, Atributos, Combate, Habilidades, Inventário e ⚙ Opções** (bosses: Recursos, Dados, Habilidades, Notas, Opções).
- A setinha **▾/▸** no canto da ficha recolhe e expande; recolhida, só aparecem foto, nome e a barra de HP. Há também **Recolher todas / Expandir todas**.
- O site lembra, neste navegador, quais fichas estão recolhidas e qual aba cada uma usa.

## Dados nas habilidades e fichas liberadas
- Cada habilidade pode ter um **dado** (ex.: `3d20+10`). **Usar** desconta a Energia e rola o dado; o 🎲 ao lado rola só o dado. O campo de dado de cada habilidade pode ser editado depois.
- O mestre pode **liberar uma ficha oculta para contas específicas**: aba ⚙ Opções → **Visível para**. As contas marcadas veem a ficha em modo leitura. Só o mestre faz isso. (**Republique o `firestore.rules`** para isso funcionar.)

## Cores do personagem
- Aba **🎨 Cores** em cada ficha: duas barras (**cor principal** e **cor de destaque**) que o jogador arrasta com o mouse. São 30 cores: Preto, Cinza Escuro, Cinza, Prateado, Branco, Bege, Pêssego, Marrom, Dourado, Amarelo, Laranja, Laranja Escuro, Coral, Vermelho, Vermelho Escuro, Bordô, Rosa, Magenta, Lavanda, Violeta, Roxo, Roxo Escuro, Índigo, Azul Escuro, Azul, Ciano, Turquesa, Menta, Verde e Oliva.
- A ficha muda de cor enquanto você arrasta; ao soltar, a escolha é salva. O botão ↺ volta ao padrão. Cores muito escuras (como Preto) são clareadas na tela para continuarem legíveis.

## Condições por turnos, histórico do mestre e calculadora
- **Condições:** cada condição tem nome e número de turnos. A duração cai 1 quando termina o turno do personagem afetado (jogador ou NPC); ao chegar a 0 ela é removida e registrada. Condição aplicada durante o próprio turno do personagem só começa a contar a partir do turno seguinte. Dá para editar nome e turnos ou remover manualmente; turnos em branco = condição manual.
- **Histórico do mestre:** painel só do mestre com rolagens, habilidades, alterações de ficha (valor anterior → novo), condições e calculadora, com autor e data. Exporta em **CSV** e **JSON**.
- **Calculadora:** escolha personagem, recurso (HP, Energia, Sanidade), valor e descrição opcional; causar/remover ou recuperar. Respeita 0 e o máximo configurado na ficha.
- **Republique o `firestore.rules`** (há uma coleção nova, `historico`).
