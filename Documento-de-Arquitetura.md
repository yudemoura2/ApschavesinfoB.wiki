# 1.Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento de uma aplicação web para o gerenciamento da posse das chaves em uma escola. 
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da entrega e posse das chaves dos setores em escola.

A direção busca uma solução em software para substituir a forma manual da identificação da entrega e posse das chaves aos seus servidores e alunos.

O software, a ser implementado, deve permitir identificar o servidor e/ou aluno de posse da chave,assim como quando(data e hora)esta foi entregue e devolvida. A solução não implementa

## 2. Visão dos Casos de Uso 
![unnamed](https://github.com/yudemoura2/ApschavesinfoB/assets/144709040/a1111eea-a1e9-4dce-ac49-e2c33583e4de)


## 2.1 Altores de Casos de Uso
| Ator  | Descrição | |
| ------------- | ------------- |------------- |
|ADM(Diretor) | O adm irá manter os dados do corpo docente, dos alunos e poderá consultar os dados dos alunos  |  |
| Aluno  | O aluno irá registrar sua entrada e saída e poderá consultar seus dados  |  |
| Responsável  |O responsável pode consultar os dados do aluno e será notificado da sua entrada e saída  |  |
| Professor  | O professor pode consultar dados dos alunos e gerar notificação |  |
| Secretário  | O secretário pode registrar nota e consultar dados dos aluno  |  |

## 2.2 Descrição de Casos de Uso 
| Caso de uso  | Descrição | |
| ------------- | ------------- |------------- |
|Login | Entrar no sistema usando as credencias do SUAP.  |  |
## 3. Visão Logica

## 3.1 Classe
![Diagrama sem nome drawio](https://github.com/yudemoura2/ApschavesinfoB/assets/144709040/44fc2e54-910e-4eae-ba35-8dc43fa54084)

## 3.2  Colaboração entre Classes
*O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

## 3.2.1  Cartão CRC
![classe](https://github.com/CJZIIM/APS-INFO-2B/assets/144709508/80415464-0e6b-4e90-ae44-11ad0e751526)



## 3.2.2 Lógica das Responsabilidades
Classe: Posse

Responsabilidade: cadastrar() - Cadastrar a posse de uma chave para um usuário.

Criar um objeto usuário com os dados repassados.

Criar um objeto chave com os dados repassados.

Verificar se o usuário existe

Verificar se a chave existe

Verificar se a chave está disponível

Verificar autorização do usuário para posse da chave

Responsabilidade: emAberto() - Listar as chaves não devolvidas.


Verificar as posses sem data de devolução

Criar uma lista de posses em abertos

Exibir os dados dos usuários e das chaves da lista de posses em abertos


