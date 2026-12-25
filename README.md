# TextForge

**Página da ferramenta:** https://biazin.com.br/ferramentas/textforge/

Editor de arquivos técnicos para Windows: `.txt` `.log` `.dat` `.csv` `.ini`
`.json` `.xml` `.yaml` `.py` `.php` `.js` `.ts` `.html` `.css` `.sql` `.md`
`.bat` `.ps1` `.sh` `.xlsx` e o resto do que aparece no dia a dia.

Existe para o que o Bloco de Notas não faz e a IDE faz pesado demais: abrir um
arquivo, olhar, procurar, corrigir e fechar — sem esperar indexação de projeto e
sem corromper a codificação no caminho.

**O que ele nunca faz** — e isso é projeto, não omissão:

- não executa nada do que você abre. Um `.py`, um `.bat` ou um `.ps1` é **dado**,
  e é exibido como texto. Não há comando "Executar", e não haverá.
- não altera arquivo em silêncio. Codificação, BOM, fim de linha, indentação e a
  ausência de quebra final são **preservados** ao salvar.
- não formata nada sozinho. Formatar é sempre uma ação sua.
- não é editor de documentos. DOC e DOCX estão fora de escopo.
- não é substituto do Excel. Planilha `.xlsx` abre numa grade e você edita o
  **valor** das células — nada além disso. Formato, gráfico, tabela dinâmica e
  macro não são editáveis aqui, e **sobrevivem intactos** ao salvar.

---

## Instalação a partir do fonte

```bat
py -3.13 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe app.py
```

Opcionais (o programa funciona inteiro sem eles):

```bat
.venv\Scripts\python.exe -m pip install -r requirements-extras.txt
```

`lxml` melhora a fidelidade do XML (sem ele, formatar um XML **com CDATA** é
recusado em vez de corrompido). `black` liga o formatador de Python — sem ele,
"Formatar documento" num `.py` avisa em vez de aplicar uma indentação caseira, que
é o caminho mais curto para quebrar código, porque em Python a indentação **é** a
sintaxe.

> **Ao gerar o `.exe`, instale as opcionais ANTES.** Elas entram no pacote se
> estiverem no venv na hora do build; num executável já gerado, `pip install` não
> resolve nada. O `--autoverificacao` do `build.bat` imprime quais foram incluídas,
> justamente para isso não passar despercebido.

## Gerar o executável

```bat
build.bat              :: dist\TextForge\    (one-dir, recomendado)
build.bat umarquivo    :: dist\TextForge.exe (portátil, um arquivo só)
```

### Qual dos dois copiar

Medido nesta máquina, e não estimado:

| | one-dir (padrão) | one-file (`umarquivo`) |
|---|---|---|
| O que copiar | a **pasta** `dist\TextForge\` inteira | só o `TextForge.exe` |
| Tamanho | 79 MB em 226 arquivos | **35 MB**, um arquivo |
| Partida (mediana) | **~1,3 s** | ~1,7 s |
| Processos no Gerenciador | 1 | 2 (normal — ver abaixo) |

**Por que o one-file demora mais.** O log registra quanto tempo o programa gasta
depois que o Python começa (`partida: JANELA NA TELA`). Medido: **0,6 s** no
one-file e 1,0 s no one-dir. Ou seja, no portátil cerca de **1 s se passa antes de o
Python existir** — é o bootloader descompactando em `%TEMP%` e o antivírus varrendo
o que saiu. Não é o programa, é o modo de empacotamento, e o tempo é proporcional ao
tamanho: o pacote encolheu de 43 para 35 MB e a partida caiu de ~5,7 s para ~1,7 s.

**A primeira abertura de um `.exe` recém-gerado é sempre a mais lenta** (chegou a
passar de 10 s aqui): o Windows Defender faz uma varredura completa de um arquivo que
nunca viu. As seguintes são as da tabela. Se isso incomodar, adicione a pasta às
exclusões do Defender.

**O que foi removido do pacote, e por quê.** O `.spec` descarta 32 MB de DLLs que
vinham por dependência e este programa nunca usa: o **OpenSSL** (12,3 MB, e vinha
duplicado — só serve ao TLS do QtNetwork, e aqui o QtNetwork é usado apenas para
named pipes; o Qt continua com TLS pelo `qschannelbackend.dll`, do Windows) e o
**`opengl32sw.dll`** (19,7 MB, o rasterizador de software do Qt). Este último foi
verificado com janela de verdade: abre no modo normal, com `QT_OPENGL=software` e
com `QT_OPENGL=desktop`. O motivo é que o TextForge é Widgets puro — nada aqui cria
um contexto OpenGL, e o Qt só carrega o rasterizador quando alguém cria um.

Se em alguma máquina o programa não abrir, o primeiro teste é tirar
`opengl32sw.dll` de `DLLS_DESNECESSARIAS` no `.spec` e gerar de novo.

**No one-dir, o `TextForge.exe` sozinho não funciona.** Ele tem 4 MB; os outros
75 MB estão em `_internal\` (Qt, Python, os recursos). Copiar só o `.exe` produz um
erro do Windows na abertura — foi verificado.

Por isso o `build.bat` gera, além da pasta, **`dist\TextForge-0.1.3-win64.zip`**
(33 MB comprimido) com a pasta `TextForge\` na raiz — extrair no Explorer produz a
pasta certa em vez de despejar 226 arquivos onde você estiver. Dentro do ZIP vai um
**`ARQUIVOS.txt`** listando tudo agrupado por função, dizendo o que quebra se cada
grupo faltar; o mesmo arquivo fica em `dist\TextForge-0.1.3-arquivos.txt`.

Nada precisa ser instalado, nada é escrito fora da pasta do programa e de
`%APPDATA%\TextForge`, e não é preciso administrador.

**No one-file**, o `.exe` basta. O preço é que ele descompacta ~35 MB em `%TEMP%` **a
cada abertura** — o que hoje custa pouco (~1,7 s de mediana), mas ainda é mais que o
one-dir. E ele aparece como **dois** processos no Gerenciador de
Tarefas: o bootloader que descompacta e o programa de verdade. É normal do
PyInstaller, não são duas instâncias — o que importa para a instância única é que
abrir um segundo arquivo não crie um segundo *par*.

O `build.bat` roda a suíte **antes** de empacotar e uma fumaça do `.exe` **depois**
(`TextForge.exe --autoverificacao`). Excludes agressivos quebram o programa só em
tempo de execução; sem a fumaça, isso chegaria como relatório de bug do usuário.

## Registrar em "Abrir com"

```powershell
.\associar.ps1 .log .xml .csv        # registra SÓ o que você pedir
.\associar.ps1 .log -Simular         # mostra o que faria, sem escrever
.\associar.ps1 -Remover              # desfaz
```

Escreve **apenas em HKCU** — sem administrador. Usa `OpenWithProgids`, que
**acrescenta** o TextForge à lista "Abrir com" sem roubar o programa padrão: seu
`.xml` continua abrindo no que você já usa.

**Aviso honesto:** no Windows 11 o item do menu de contexto aparece em *"Mostrar
mais opções"*. O menu novo exige uma extensão de shell `IExplorerCommand`
empacotada em MSIX, e isso não sai de um script.

O **programa padrão** também não sai daqui, e não é limitação de implementação:
desde o Windows 10 o `UserChoice` de cada extensão é protegido por um hash
amarrado ao seu usuário, à extensão e ao horário — escrever ali direto é
revertido pelo sistema. Forjar esse hash é o que fazem as ferramentas de
sequestro de associação. Para tornar o TextForge padrão, é uma vez por extensão
em *Abrir com → Escolher outro aplicativo → Sempre*.

Duas armadilhas do PowerShell estão travadas por teste em
`teste_empacotamento.py`, porque as duas quebram o script **em silêncio** —
estiveram aqui de verdade, e juntas faziam o script nunca chegar ao fim:

- Um parâmetro com `ValueFromRemainingArguments` fica **fora** da ligação
  posicional. Sem `PositionalBinding = $false`, `.ssociar.ps1 .log .xml` lê
  `.log` como o *caminho do executável* — e o script responde "não encontrei o
  TextForge.exe", mandando quem lê construir o `.exe` de novo.
- O menu de contexto mora numa chave chamada `*`, e o provedor de registro do
  PowerShell trata isso como **curinga**: sem `-LiteralPath` ele varre as
  milhares de chaves de `Software\Classes` e o script parece travado. O
  `New-Item` piora, porque nem aceita `-LiteralPath` no provedor de registro —
  daí a chamada direta a `Registry.CurrentUser.CreateSubKey`.

---

## O que ele faz

**Arquivo.** Abas, sessão restaurada, arrastar-e-soltar, arquivos recentes,
"Abrir com" com uma instância só, salvamento atômico (`ReplaceFileW`, que preserva
ACLs e fluxos alternativos), aviso de alteração externa com *Recarregar / Manter o
meu / Comparar*.

**Codificação (o motivo principal do programa existir).** Detecção em cascata:
BOM → binário? → UTF-16 sem BOM → UTF-8 estrito → codificação declarada →
charset-normalizer → cp1252. Se a leitura produzir um caractere inválido, a barra
de status mostra a codificação **em vermelho** e a aba entra em somente leitura —
salvar por cima de um arquivo que não foi lido direito destrói dados. Converter
avisa **antes**, listando os caracteres que seriam perdidos, com o nome Unicode de
cada um.

**Seleção em bloco (por coluna).** `Alt+arrastar` marca um **retângulo** em vez de
linhas inteiras. No editor, digitar altera todas as linhas na mesma coluna de uma
vez — e um `Ctrl+Z` desfaz tudo junto; uma linha curta demais é completada com
espaços até a coluna. No visor de arquivo grande é somente leitura, para copiar uma
coluna de um log de largura fixa. `Alt+Shift+setas` faz o mesmo pelo teclado, `Esc`
sai. As colunas são **visuais**: um TAB não vale uma coluna, então o retângulo sai
alinhado mesmo num arquivo indentado com TAB.

**Realce** para 23 linguagens, com contextos multi-linha de verdade: PHP dentro de
HTML, `<script>` e `<style>`, heredoc de PHP, comentário de bloco atravessando
linhas.

**Formatar e validar** XML, JSON, SQL, CSS, HTML e Python. Erro vai para um painel
navegável, não para um diálogo modal. Quando formatar **perderia informação**, o
programa **recusa** e explica — um JSON com chave duplicada não é reindentado, é
recusado, porque reindentar apagaria dados.

**Pesquisa** incremental com contador, regex com grupos, "na seleção", marcadores
na margem, e pesquisa em pasta com filtros, em thread cancelável.

**CSV em modo tabela.** Editar células numa grade e voltar para o texto. Sem
edição, o texto volta **byte a byte idêntico** — inclusive aspas desnecessárias e
espaços depois do delimitador.

**Planilha `.xlsx` e `.xlsm` em grade.** Abas embaixo como no Excel, coordenadas
`A1`, filtro e ordenação por coluna. A fórmula aparece como **fórmula** (o valor
que o Excel calculou fica na dica de contexto), e a data aparece como data.

O que faz esse recurso ser confiável está na gravação: o TextForge **nunca
regrava a planilha**, ele aplica um patch nos bytes da aba editada e copia o
resto do pacote como veio. Gráfico, imagem, tabela dinâmica, macro, formatação
condicional e validação de dados sobrevivem porque nunca são tocados — o caminho
óbvio (`openpyxl.load_workbook()` + `.save()`) descarta todos eles em silêncio.
Sem edição nenhuma, salvar devolve o arquivo **byte a byte**.

Fica de fora, e está escrito na tela quando esbarra: inserir ou remover linha e
coluna no meio (deslocaria referências e fórmulas), editar formatação, e
planilha protegida por senha ou `.xls` antigo — essas abrem em somente leitura
com o motivo, em vez de gravar errado.

**Arquivo grande.** Acima de 20 MB (ou com uma linha acima de 20 mil caracteres) o
arquivo abre num visor virtualizado, com índice esparso construído em thread.
178 MB abrem em **0,01 s**. Rolar, ir para linha, pesquisar e copiar continuam
funcionando.

**E dá para editar.** O botão **Habilitar edição** na barra do topo liga a edição
por linha: `F2` ou duplo clique edita a linha atual num campo sobreposto,
`Ctrl+Enter` insere, `Ctrl+D` duplica, `Ctrl+Z` desfaz. O arquivo **continua fora
da memória** — só as linhas alteradas ficam na RAM. Medido: 5 mil edições num
arquivo de 30 MB custam menos de **2 MB**, e salvar tem pico de poucos MB, porque
os trechos intocados vão do disco para o arquivo novo sem nunca virar texto.

A edição não vem ligada de propósito: um log de produção aberto para consulta não
deve virar editável por uma tecla distraída. Salvar exige espaço livre igual ao
tamanho do arquivo (a gravação é atômica) e é recusado se outro programa tiver
mexido no arquivo — inclusive quando a alteração preservou tamanho e data, que é o
caso que passava despercebido antes.

**Acompanhar log (tail).** Segue um `.log` que está sendo escrito, com pausar e
retomar, detecção de truncamento e de rotação, e teto de memória automático.

**Extras.** Base64, URL, HTML e JSON (escapar e desescapar), MD5/SHA-1/SHA-256/
SHA-512, paleta de comandos (`Ctrl+Shift+P`), abertura rápida (`Ctrl+P`).

---

## Onde ficam as coisas

| | |
|---|---|
| Configuração | `%APPDATA%\TextForge\config.json` |
| Log | `%APPDATA%\TextForge\textforge.log` |
| Erros não tratados | `%APPDATA%\TextForge\erro.log` |
| Sessão | `%APPDATA%\TextForge\sessao.json` |
| Recuperação | `%APPDATA%\TextForge\recuperacao\` |
| Temas do usuário | `%APPDATA%\TextForge\temas\*.json` |
| Linguagens do usuário | `%APPDATA%\TextForge\linguagens\*.json` |

**Modo portátil:** um `config.json` ao lado do `.exe` tem precedência sobre o de
`%APPDATA%`.

Não há diálogo de preferências, e é decisão consciente: **Ferramentas →
Configurações** abre o `config.json` numa aba do próprio editor, e salvar reaplica.
As ~40 chaves estão documentadas por comentário em
[configuracao.py](textforge/configuracao.py); o público deste programa edita JSON o
dia inteiro, e um diálogo seria mais interface para manter em sincronia com o
arquivo.

Um tema do usuário faz **merge** sobre o embutido — pode declarar só os três papéis
que quiser mudar.

---

## Privacidade e segurança

O modelo de ameaça em uma linha: **o TextForge abre arquivos não confiáveis que por
acaso são formatos executáveis.** Tudo decorre de *um arquivo é dado, sempre*.

- **Nada é executado.** `eval`, `exec`, `compile`, `os.system`, `subprocess` com
  `shell=True`, `pickle.load` e `yaml.load` sem `SafeLoader` são proibidos no
  pacote inteiro, e há um teste que **varre o próprio fonte** procurando por eles.
  `ast.parse` é permitido: analisa sem executar.
- **XML não expande DTD.** Entidade externa (XXE) e *billion laughs* são recusados
  com explicação e com um caminho de saída ("validar sem o DTD"), e não com uma
  parede.
- **O log nunca grava conteúdo de documento** — só caminhos e tamanhos. Um
  traceback com um trecho do seu arquivo dentro, enviado por e-mail, é vazamento
  de dados.
- **A pasta de recuperação guarda cópias em texto claro** em `%APPDATA%`. Se você
  edita arquivos sensíveis, use `recuperacao_pastas_excluidas` no `config.json`.

## Limites conhecidos

Escritos aqui para não serem descobertos no pior momento:

- Arquivo grande é **somente leitura**. Editar exigiria pilha de desfazer
  virtualizada e reescrever 1 GB a cada salvamento; o caso real é ler e pesquisar.
- `</script>` **dentro de uma string JavaScript** não fecha o bloco no realce (o
  navegador fecharia). Corrigir custaria uma busca separada por bloco no laço
  central do pintor.
- A barra de rolagem horizontal do visor de arquivo grande se ajusta à **maior
  linha já vista**, e cresce conforme você rola. Medir a linha mais longa de 1 GB
  exigiria lê-lo inteiro.
- A validação de SQL é **estrutural** (parênteses e apóstrofos), não sintática.
  Cada banco tem sua gramática, e prometer validação completa seria enganar.
- Não há filtro no acompanhamento de log. O que sairia barato filtraria só as
  linhas futuras, deixando o histórico completo na tela — confunde mais que ajuda.
- Nenhum teste exercita arquivo grande em **compartilhamento de rede** nem escreve
  no registro de verdade.

## Testes

```bat
.venv\Scripts\python.exe tests\rodar_todos.py
```

2.548 verificações em 31 suítes, sem pytest. `tests\README.md` diz o que cada suíte
cobre, quanto ocupa em `%TEMP%` e — a seção que importa — **quais regressões elas
guardam**.

`teste_indice_grande.py` gera ~200 MB em `%TEMP%` (1 GB com `--gigante`) e apaga no
fim.

## Licença

MIT — veja [LICENSE](LICENSE). PySide6-Essentials é LGPLv3, compatível.
PyQt e QScintilla ficaram **fora** de propósito: são GPL da Riverbank e
contaminariam a licença deste projeto.

As licenças dos componentes de terceiros, e o porquê de cada escolha, estão em
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
