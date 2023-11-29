# 1. Introdução
## 1.1 Finalidade
Este documento tem como objetivo listar, definir, analisar e organizar uma solução para os problemas com a distribuição de chaves dos laboratórios e salas específicas.
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento das chaves responsáveis por abrir os laboratórios e salas específicas, inicialmente gerenciados pelos servidores de segurança do Instituto Federal do Piauí, Campus Angical.

A direção juntamente com os professores do curso técnico de Informática buscam uma solução em software para substituir um sistema previamente implementado, sendo que, deve possuir como características fundamentais a confiabilidade, fácil gerenciamento, atender as especificações sugeridas pelos servidores, controle de "saída e entrada" dos objetos referidos.

O software, a ser implementado, deve monitorar a distribuição das chaves de acesso aos laboratórios e salas específicas aos cuidados dos chamados Monitores, tendo em vista que os mesmos passarão a possuir a responsabilidade pela chave.

# 2. Visão dos casos de uso
# ![image](https://github.com/kevmendes007/controle_de_chave/blob/main/diagramas/unnamed.jpg)

## 2.1 Atores de casos de uso
|Ator|Descrição|
|----|---------|
|ADM|Mantem os dados das chaves|
|Coordenador|Autoriza o recibo e transferência e faz o cadastro de posse|
|Professor|Faz o cadastro de posse|
|Usuário|Confirma o recibo e a devolução da chave|
|Segurança|Faz o Cadastro do recibo e a retirada|

## 2.2 Descrições de Casos de Uso
|Caso de Uso|Descrição|
|-----------|---------|
|UC01 - Cadastrar posse |Registrar a posse de chave à um aluno |
|UC02 - Retirar posse |Retirar posse da chave de um usuário |
|UC03 - Autorizar |Autorizar que um usuário tenha acesso à posse |
|UC04 - Manter chave |Criar, alterar e remover uma chave no sistema |
|UC05 - Notificação |Notificar o usuário do cadastro da posse e remoção dela |

# 3. Visão Lógica
## 3.1 Classes
![](https://github.com/kevmendes007/controle_de_chave/blob/main/diagramas/diagrama.jpg?raw=true)

## 3.2 Colaboração entre as Classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

## 3.2.1 Cartão CRC
![](https://github.com/kevmendes007/controle_de_chave/blob/main/cartao%20crc.png)

## 3.2.2 Lógica das Responsabilidades
**Classe:** Posse  
**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.
* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe.
* Verificar se a chave existe.
* Verificar se a chave está disponível.
* Verificar autorização do usuário para posse da chave.

**Responsabilidade:** emAberto - Listar todas as chaves em aberto

* Verificar se as posses sem data de devolução.
* Retornar a lista de posses em aberto.
* Retornar dados do usuário.
* Retornar dados da chave.

**Responsabilidade:** Retirar - Remover posse de usuário

* Verificar dados do usuário em posse da chave.
* Remover posse da chave.
* Notificar o usuário.

**Responsabilidade:** Notificar - Notificar o usuário.

* Verificar dados do usuário em posse da chave.
* Notificar usuário em posse da chave.
* Retornar dados do usuário.
* Retornar dados da chave.

**Responsabilidade:** Transferir - Transferir a posse da chave.

* Verificar dados do usuário em posse da chave.
* Verificar dados da chave.
* Notificar usuário em posse da chave.
* Retornar dados do usuário.
* Retornar dados da chave.


**Responsabilidade:** Pesquisar - Pesquisar a posse de chave.

* Verificar dados do usuário em posse da chave.
* Retornar dados do usuário.
* Retornar dados da chave.



