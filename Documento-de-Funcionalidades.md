                                   
## Documentação de Funcionalidades

## Funcionalidade 1 : Gerar Currículo

* **SENDO** um usuário com permissão de acesso aos documentos.
* **POSSO** gerar um relatório, se já disponível.
* **PARA** ter controle das medidas arquivadas e alterá-la, se necessário.

  **Cenário 1**: Relatório gerado com sucesso
  
  * **Dado** que o sistema foi iniciado
  * **E** consta que o relatório já está disponível
  * **Quando** o usuário acessá-lo para fazer o download
  * **Então** o sistema executa o comando
  * **E** com o comando solicitado, ele é gerado
  * **E** conclui a operação

   **Cenário 2**: Falha ao gerá-lo

   * **Dado** que o sistema foi iniciado
   * **E** consta que o relatório não está disponível
   * **Quando** o usuário tentar acessá-lo, ele transmitirá um erro informando que não está disponível.
   * **E** retorna a página principal
   * **OU** mostra a mensagem de erro para o usuário.

## Funcionalidade 2: Alerta Automático

* **SENDO** um usuário com permissão ao sistema
* **POSSO** gerar um alerta automático
* **PARA** facilitar o aviso de que o relatório já está disponível.

**Cenário 1**: O alerta foi feito com sucesso

* **Dado** que o sistema está funcionando
* **E** consta que o relatório já está disponível
* **Quando** o usuário gerar o alerta, todos se avisados
* **E** será possível já acessar o relatório.

**Cenário 2**: Não foi gerado o alerta

* **Dado** que o sistema foi iniciado
* **E** o alerta não foi feito
* **Quando** o usuário tentar gerar, verá uma mensagem de erro 
* **E** retorna a página principal 
* **OU** indica o erro a ser corrigido

## Funcionalidade 3: Histórico 

* **SENDO** um usuário autenticado no sistema 
* **POSSO** criar um histórico com todos os dados dos autos 
* **PARA** obter todos os dados que foram arquivados ao longo do tempo

**Cenário 1**: Histórico foi criado

* **Dado** que o sistema foi iniciado
* **E** o usuário tem acesso permitido ao sistema 
* **Quando** criar o histórico, obterá uma mensagem de sucesso 
* **E** se possível, alterar os dados posteriormente
* **E** retorna a página principal 

**Cenário 2**: Histórico com problema de criação

* **Dado** que o usuário acessa o sistema 
* **E** o sistema impossibilita a criação do histórico 
* **Quando** houver o ocorrido, o sistema exibirá uma mensagem de erro 
* **E** retorna a página principal 
* **OU** pede que você reinsira os dados e tente novamente. 

## Funcionalidade 4: Cadastros

* **SENDO** um usuário autenticado no sistema 
* **POSSO** criar cadastros 
* **PARA** obter dados e ter controle de todas as medidas existentes 

**Cenário 1**: Cadastro efetuado com sucesso 

* **Dado** que o sistema possui um cadastro 
* **E** o usuário tem acesso a ele 
* **Quando** ele inserir todos os dados, completos, receberá uma mensagem de sucesso 
* **E** retornará a página principal do sistema

**Cenário 2**: Erro no cadastro 

* **Dado** que o sistema foi iniciado 
* **E** o usuário fará um cadastro
* **Quando** tentar inserir os dados, ele receberá uma mensagem de erro, indicando o qual é
* **E** retorna ao princípio
* **OU** pede pra que você tente novamente. 
