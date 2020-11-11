# Inicio

### 1. Implemente o método exibirPrompt(): 
[#1.1](https://github.com/prosperor/JSH-PROSPERO/issues/1) escreve o prompt de linha de comando do shell 

[#1.2](https://github.com/prosperor/JSH-PROSPERO/issues/2) indica qual o usuário está utilizando e qual o diretório de trabalho atual.

[#1.3](https://github.com/prosperor/JSH-PROSPERO/issues/3) prompt do nosso shell é da forma “login#UID:workdir>”.

#### Exemplo:
Como exemplo, se tivermos um usuário cujo UID é 1337, nome de login é “alunos2012”, e o diretório atual de trabalho do processo do shell é “/home/shared/”, o prompt será da seguinte forma:

alunos2012#1337:/home/shared/%

#
 
### 2. Implemente o método lerComando(): 

[#2.1](https://github.com/prosperor/JSH-PROSPERO/issues/5) ler o comando digitado pelo usuário

[#2.2](https://github.com/prosperor/JSH-PROSPERO/issues/4) criar uma instância da classe ComandoPrompt, que será utilizada adiante pelo programa do shell para interpretar e executar o comando. 

As especificações desse método e do construtor de ComandoPrompt encontram-se na página de bibliografia deste projeto. Leia-as e implemente-as.

#

### 3. Implemente o método executarComando():
Recebe o comando lido e seus parâmetros para realizar uma ação, desde que o comando seja entendido e suportado. Os comandos suportados são: 

[#3.1](https://github.com/prosperor/JSH-PROSPERO/issues/11) encerrar: termina o programa retornando 0 (significa que terminou com sucesso, sem erros);

[#3.2](https://github.com/prosperor/JSH-PROSPERO/issues/10) relogio: exibe a data e a hora atual do sistema. Implementar esta ação no método exibirRelogio();

[#3.3](https://github.com/prosperor/JSH-PROSPERO/issues/9) la: lista os nomes de todos os arquivos e diretórios do atual diretório de trabalho, um em cada linha. Implementar esta ação no método escreverListaArquivos().

[#3.4](https://github.com/prosperor/JSH-PROSPERO/issues/8) cd: cria um novo diretório com nome definido pelo primeiro argumento em ComandoPrompt::getArgumentos. Este diretório é colocado no diretório atual de trabalho. Implementar esta ação no método criarNovoDiretorio();

[#3.5](https://github.com/prosperor/JSH-PROSPERO/issues/7) ad: apaga o diretório especificado pelo primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no método apagarDiretorio();

[#3.6](https://github.com/prosperor/JSH-PROSPERO/issues/6) mdt: troca o atual diretório de trabalho pelo especificado pelo primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no método mudarDiretorioTrabalho();

### 4. Implemente o método executarPrograma():

[#4.1](https://github.com/prosperor/JSH-PROSPERO/issues/16) Se comando não for nenhum dos embutidos no requisito 3, executarComando() repassa o comando e argumentos para executarPrograma();

[#4.2](https://github.com/prosperor/JSH-PROSPERO/issues/15) executarPrograma() obtém uma lista com todos os arquivos do diretório de trabalho atual e verifica se algum deles tem o mesmo nome do comando. Se não houver, o shell indica que o comando ou programa não existe e abre o prompt para o usuário;

[#4.3](https://github.com/prosperor/JSH-PROSPERO/issues/14) Se houver um arquivo com o mesmo nome de comando, executarPrograma verifica se esse arquivo tem permissão de execução. Se não houver, o terminal indica que o arquivo não tem permissão para execução;

[#4.4](https://github.com/prosperor/JSH-PROSPERO/issues/13) Se o arquivo tiver permissão, executarPrograma() cria um novo processo, que inicia execução enquanto o processo do shell espera por seu término para prosseguir para o próximo comando.

[#4.5](https://github.com/prosperor/JSH-PROSPERO/issues/12) Quando o processo lançado se encerrar, o shell volta ao prompt, lançando uma mensagem indicando erro na execução do processo filho caso seu valor de retorno seja diferente de 0.

# Configuração do Maven

A partir do projeto do Jsh, iniciado na disciplina de Sistemas Operacionais, seguem as próximas mudanças e evoluções:

[#4.6](https://github.com/prosperor/JSH-PROSPERO/issues/21) Transforme a estrutura de diretórios do código do projeto para se adequar ao Maven.

[#4.7](https://github.com/prosperor/JSH-PROSPERO/issues/22) Crie uma configuração Maven pom.xml para o projeto e certifique-se de que ele consegue cumprir o ciclo de contrução completo, gerando o .JAR funcional ao final, na pasta target.

[#4.8](https://github.com/prosperor/JSH-PROSPERO/issues/23) Utilizar o Maven SCM para configurar o projeto Jsh, de forma que ele tenha releases automáticos toda vez que uma nova versão for lançada, indicada por um incremento em x, y ou z, do padrão de versões _semver_, utilizado tanto pelo GitHub quanto pelo Maven.

[#4.9](https://github.com/prosperor/JSH-PROSPERO/issues/24) Produzir um arquivo de unit testing, com o junit.
