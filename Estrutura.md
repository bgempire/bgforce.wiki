A estrutura de arquivos do BGForce possui um padrão conciso e otimizado para o uso com o Blender / UPBGE.
A seguir será explicado o objetivo de cada pasta e arquivo relevante do framework.

# `database`
TODO

# `fonts`
A pasta `fonts` contém as fontes utilizadas pelos widgets de interface de usuário do framework. Basta substituir 
os arquivos de fontes existentes para alterar as fontes padrão das interfaces de usuário.

# `lang`
A pasta `lang` contém os arquivos de tradução usados pelos widgets com suporte a texto. O modelo dos arquivos de 
tradução segue o padrão: `"PalavraChave" : "Tradução"`, onde a palavra chave deve existir e ser igual em todos 
os arquivos da pasta `lang` e a tradução deve conter o texto traduzido de fato.

# `scripts`
A pasta `scripts` contém os scripts da lógica de programação do jogo. Em geral o usuário está livre para adicionar seus 
próprios scripts nesta pasta e remover o script `scripts/game.py` (que pertence apenas ao jogo de exemplo).

**Observação:** Recomendamos que não altere o conteúdo da pasta `scripts/bgf` e nem remova a 
linha 1 do script `scripts/__init__.py` (onde há a importação do `scripts/bgf`), pois através destes intermediários que 
o framework carregará os dados e funcionará corretamente.

## `scripts/bgf`
O módulo `scripts/bgf` contém toda a lógica do framework. **Recomendamos que não altere o seu conteúdo.**

## `scripts/__init__.py`
O script `scripts/__init__.py` roda a inicialização do framework. O usuário está livre para editar este arquivo à vontade 
**contanto que não remova a linha 1** (onde há a importação do módulo `scripts/bgf`.

## `scripts/operators.py`
O script `scripts/operators.py` permite que funções sejam facilmente executadas através de mensagens. O usuário está 
livre para editar este arquivo à vontade **contanto que não remova a declaração do dicionário `OPERATORS`**. 
O dicionário `OPERATORS` deve conter o padrão `"NomeDoOperator" : funcaoEmPython`, e a partir disso será possível 
executar as funções através de uma mensagem como `RunOperator:NomeDoOperador`.

# `sounds`
A pasta `sounds` contém os sons utilizados no jogo. Ao iniciar o jogo, a lista de todos os sons dentro 
desta pasta será carregada, e permitirá ao framework reproduzir estes sons através de mensagens 
específicas para esse fim. Ela contém duas subpastas.

## `sounds/bgm`
A pasta `sounds/bgm` contém as músicas que serão tocadas no jogo. O usuário está livre para excluir 
as músicas de exemplo existentes nesta pasta e adicionar suas próprias músicas, que poderão ser 
facilmente reproduzidas através de uma mensagem `PlayBgm:NomeDaMusica` ou definindo a música para uma 
propriedade `"Bgm"` em algum contexto em `database/Contexts.json`.

## `sounds/sfx`
A pasta `sounds/sfx` contém os efeitos sonoros que serão tocados no jogo. O usuário está livre para excluir 
os sons de exemplo existentes nesta pasta e adicionar seus próprios sons, que poderão ser 
facilmente reproduzidos através de uma mensagem `PlaySfx:NomeDoSom`.

# `textures`
TODO

# `LibBgf.blend`
TODO

# `Config.json`
TODO