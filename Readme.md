
**Teste Técnico - QA Tester – Processo Seletivo – 4Blue**

Você receberá acesso a um microssistema web contendo:

-   Tela de Login

-   Tela de Criação de Conta

-   Tela simples de Sucesso

O objetivo é avaliar sua capacidade de:

-   Identificar bugs funcionais

-   Identificar inconsistências de experiência

-   Avaliar problemas de segurança básicos

-   Classificar e priorizar problemas

Acesse o “microssistema” pelo: [https://qa-play-sim.lovable.app/](https://qa-play-sim.lovable.app/)

**Sua Tarefa**

Durante sua análise, você deverá:

1.  Explorar o sistema livremente.

2.  Identificar e descrever os bugs encontrados.

3.  Para cada bug encontrado, informar:

-   Título

-   Descrição

-   Passos para reproduzir (Pode ser em vídeo – nesse caso coloque o link dele)

-   Resultado atual

-   Resultado esperado

-   Severidade (Crítico / Alto / Médio / Baixo)

-   Prioridade (Alta / Média / Baixa)

Ao final, responder:

Quais 2 bugs você corrigiria primeiro e por quê?

Caso tenha, coloque suas sugestões de melhorias para essas telas.

**Relatório de Bugs e Melhorias - Microssistema Web**

Sistema testado: [https://qa-play-sim.lovable.app/](https://qa-play-sim.lovable.app/)

Escopo: Tela de Login, Criação de Conta e Tela de Sucesso.

**Metodologia Utilizada:** A aplicação foi testada utilizando testes exploratórios, simulando o comportamento de um usuário real, verificando:

-   Fluxos de autenticação

-   Validação de campos

-   Experiência do usuário

-   Possíveis falhas de segurança básicas

**Feature 01 – Criar Conta**

**Bug 01 - Campos de informação desconfigurados.**

**Descrição:** Ao entrar na tela de criação de conta os campos para inserir informações se encontram desconfigurados, não respeitando o espaço correto em tela.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar a tela ‘Crie sua conta’.

**Resultado atual:** Os campos de informações: Nome completo, Telefone, E-mail, Senha e Confirmar senha estão com espaçamento e tamanho incorretos, se sobrepondo e desconfigurando.

**Resultado esperado:** Os campos de informações devem possuir tamanho e configuração adequados ao tamanho da tela, respeitando espaçamento e ordenação.

O campo de informação ‘Nome Completo’ não deve invadir o espaço do campo de informação ‘Telefone’

O campo de informação ‘Senha’ não deve invadir o espaço do campo de informação ‘Confirmar senha’

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Bug 02 - Escrita da palavra ‘E-mail’ incorreta.**

**Descrição:** A palavra ‘E-mail’ está escrita de maneira incorreta.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar campo ‘E-mail’ na tela ‘Crie sua conta’

**Resultado atual:** A palavra ‘E-mail’ está escrita incorretamente: ‘Email’.

**Resultado esperado:** A forma mais recomendada e considerada correta na norma culta da língua portuguesa, inclusive pelo Vocabulário Ortográfico da Língua Portuguesa (VOLP) da Academia Brasileira de Letras (ABL), é com hífen.

Onde se lê ‘Email’ deve-se ler ‘E-mail’.

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Bug 03 - Permite criar conta com campo ‘Nome Completo’ vazio.**

**Descrição:** O sistema está permitindo criar uma conta com o campo ‘Nome Completo’ vazio. Como não temos Critério de Aceite informando se o campo é obrigatório ou não, partimos do pressuposto que ele seja.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Não colocar nada escrito no campo ‘Nome Completo’ -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem preencher o campo 'Nome completo' o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento do campo ‘Nome Completo’.

Cenário de Teste

Dado que o usuário não preencha o campo ‘Nome Completo’

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo ‘Nome Completo é obrigatório”.

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 04 - O campo ‘Nome Completo’ não possui limite de caracteres permitidos.**

**Descrição:** O sistema está permitindo inserir um nome completo com mais de 100 caracteres. Apesar de não haver uma regra firmada, a boa prática nos diz que um campo de nome em cadastro se recomenda possuir no mínimo 02 caracteres e no máximo 100.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Nome Completo’ com mais de 100 caracteres -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Nome Completo’ com mais de 100 caracteres o sistema está permitindo a criação da conta.  
O campo apesar de estar aceitando essa quantidade não permite ao usuário ter com clareza o final da digitação.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo nome contenha menos de 02 caracteres e mais de 100.

Cenário de Teste

Dado que o usuário preencha o campo ‘Nome Completo’ com <quantidade de caracteres>

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo ‘Nome Completo inválido”.

Exemplos:  
| Quantidade de Caracteres |

| 01 caractere |

| 100 caracteres ou mais |

**Severidade:** Baixa

**Prioridade:** Baixa.

**Bug 05 - O campo ‘Nome Completo’ permite criar nome contendo somente números.**

**Descrição:** O sistema está permitindo criar conta com o nome completo sendo composto somente por números.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Nome Completo’ com números -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Nome Completo’ com números o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo nome contenha números.

Como não possuímos Critérios de Aceite descritos para essa Feature, trabalhamos com o pressuposto que o cadastro só deva aceitar nomes válidos e com caracteres alfabéticos.

Cenário de Teste

Dado que o usuário preencha o campo ‘Nome Completo’ com números

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo ‘Nome Completo inválido”.

**Severidade:** Média.

**Prioridade:** Baixa.

**Bug 06 - O campo ‘Nome Completo’ permite criar nome contendo somente caracteres especiais.**

**Descrição:** O sistema está permitindo criar uma conta com o nome completo sendo composto somente por caracteres especiais.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Nome Completo’ com caracteres especiais -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Nome Completo’ com caracteres especiais o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo nome contenha caracteres especiais.

Como não possuímos Critérios de Aceite descritos para essa Feature, trabalhamos com o pressuposto que o cadastro só deva aceitar nomes válidos e com caracteres alfabéticos.

Cenário de Teste

Dado que o usuário preencha o campo ‘Nome Completo’ com caracteres especiais

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo ‘Nome Completo inválido”.

**Severidade:** Média.

**Prioridade:** Baixa.

**Bug 07 - O campo 'Telefone’ não está mantendo a máscara após inserir um número.**

**Descrição:** O sistema não está mantendo a máscara ‘(00) 00000-0000' após preencher o campo com um número de telefone.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Telefone’.

**Resultado atual:** Ao preencher o campo ‘Telefone’ a máscara de padrão telefônico não está sendo mantida.

**Resultado esperado:** Ao preencher o campo ‘Telefone’ o sistema deve manter a máscara de padrão telefônico, conforme exemplo: (47) 99988-7766.

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Bug 08 - Permite criar conta com campo ‘Telefone’ vazio.**

**Descrição**: O sistema está permitindo criar uma conta com o campo ‘Telefone’ vazio. Como não temos Critério de Aceite informando se o campo é obrigatório ou não, partimos do pressuposto que ele seja.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Não colocar nada escrito no campo ‘Telefone’ OU preencher com somente o número Zero -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem preencher o campo 'Telefone' o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento do campo ‘Telefone’.

Cenário de Teste

Dado que o usuário não preencha o campo ‘Telefone’

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo Telefone é obrigatório”.

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 09 - O campo ‘Telefone’ não possui limite de caracteres permitidos.**

**Descrição:** O sistema está permitindo criar uma conta com um número de telefone que não contenha 11 dígitos.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Telefone’ com qualquer valor diferente de 11 dígitos > Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo 'Telefone' com qualquer valor diferente de 11 dígitos o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo número de telefone não possua 11 dígitos.

Cenário de Teste

Dado que o usuário preencha o campo ‘Telefone’ com <quantidade de dígitos>

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo Telefone inválido”.

Exemplos:

| Quantidade de Dígitos |

| Menos de 11 dígitos |

| Mais de 11 dígitos |

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 10 - O campo ‘Telefone’ permite cadastrar letras.**

**Descrição:** O sistema está permitindo criar conta com o número de telefone contendo letras.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Telefone’ com letras -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Telefone’ com letras o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo número de telefone contenha letras.

Cenário de Teste

Dado que o usuário preencha o campo ‘Telefone' com letras

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo Telefone inválido”.

**Severidade:** Média.

**Prioridade:** Média.

**Bug 11 - O campo ‘Telefone’ permite cadastrar caracteres especiais.**

**Descrição:** O sistema está permitindo criar conta com o número de telefone contendo caracteres especiais.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Telefone’ com caracteres especiais -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Telefone’ com caracteres especiais o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo número de telefone contenha caracteres especiais.

Cenário de Teste

Dado que o usuário preencha o campo ‘Telefone' com caracteres especiais

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo Telefone inválido”.

**Severidade:** Média.

**Prioridade:** Média.

**Bug 12 - O campo ‘Telefone’ permite cadastrar número de telefone inválido.**

**Descrição:** O sistema está permitindo criar conta com o número de telefone inválido, contendo sequencias de números.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher o campo ‘Telefone’ com uma sequência numérica (Exemplo: (11) 1111-1111) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Ao preencher o campo ‘Telefone’ com uma sequência numérica que não corresponde a um número de telefone real o sistema está permitindo a criação da conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta cujo número de telefone não seja válido.

O sistema deve fazer a validação do número de telefone, caso ele não seja válido a mensagem deve retornar: “Campo Telefone inválido”

**Severidade:** Média.

**Prioridade:** Média.

**Bug 13 - Permite criar conta com campo ‘E-mail’ vazio.**

**Descrição**: O sistema está permitindo criar uma conta com o campo ‘E-mail’ vazio. Como não temos Critério de Aceite informando se o campo é obrigatório ou não, partimos do pressuposto que ele seja.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Não colocar nada escrito no campo ‘E-mail' -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem preencher o campo 'E-mail' o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário não preencha o campo 'E-mail’

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo E-mail é obrigatório”.

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 14 - Permite cadastrar E-mail sem o caractere ‘@’**

**Descrição**: O sistema está permitindo criar uma conta com o campo ‘E-mail’ sem conter o caractere ‘@’.

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail sem o ‘@’ (Exemplo: usuáriomail.com) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem colocar o ‘@’ no endereço de e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail sem o caractere ‘@’

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 15 - Permite cadastrar E-mail sem domínio**.

**Descrição**: O sistema está permitindo criar uma conta cujo e-mail não possui domínio.

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail sem o domínio (Exemplo: usuário@.com) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem colocar o domínio no endereço de e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail sem o domínio

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 16 - Permite cadastrar E-mail sem usuário.**

**Descrição**: O sistema está permitindo criar uma conta cujo e-mail não possui usuário descrito antes do caractere ‘@’.

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail sem o usuário antes do caractere ‘@’ (Exemplo: @mail.com) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem colocar o usuário no endereço de e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail sem o usuário antes do caractere ‘@’

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 17 - Permite cadastrar E-mail com domínio incompleto.**

**Descrição**: O sistema está permitindo criar uma conta cujo e-mail possui um domínio incompleto.

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail sem o domínio completo (Exemplo: usuário@mail.c) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem colocar o domínio completo no endereço de e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail com o domínio incompleto

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 18 - Permite cadastrar E-mail com espaçamento.**

**Descrição**: O sistema está permitindo criar uma conta cujo e-mail possui espaçamento em seu preenchimento

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail contendo espaços no meio (Exemplo: usuário @mail . com) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo com espaçamentos no e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail contendo espaços em sua escrita

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 19 - Permite cadastrar E-mail com caracteres inválidos**

**Descrição**: O sistema está permitindo criar uma conta cujo e-mail possui caracteres inválidos em seu preenchimento

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail contendo caracteres inválidos em sua escrita (Exemplo: usuário#mail.com!) -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo com caracteres especiais no meio do e-mail o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail contendo caracteres especiais na sua escrita

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo E-mail inválido”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 20 - Permite cadastrar E-mail já cadastrado**

**Descrição**: O sistema está permitindo criar uma conta com um endereço de e-mail que já está cadastrado.

Considerando que o login é realizado com o endereço de e-mail é de importância para o usuário que o campo esteja correto.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Preencher um endereço de e-mail que já esteja cadastrado no sistema -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo utilizando um e-mail que já está cadastrado, o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento correto do campo ‘E-mail'.

Cenário de Teste

Dado que o usuário preencha um endereço de e-mail que já possui um cadastro no sistema

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Este e-mail já está em uso”.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 21 - Permite criar conta com os campos de senha vazios.**

**Descrição**: O sistema está permitindo criar uma conta sem preencher os campos de criação de senha.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Não preencher os campos ‘Senha’ e ‘Confirmar senha' -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo sem preencher os campos de senha, o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir a criação de uma conta sem o preenchimento dos campos 'Senha’ e ‘Confirmar Senha’.

Cenário de Teste

Dado que o usuário não preencha os campos 'Senha’ e ‘Confirmar Senha’.

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “O campo Senha é obrigatório”.

E “O campo Confirmar Senha é obrigatório”

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 22 - Permite cadastrar uma senha com menos de 08 caracteres.**

**Descrição**: O sistema está permitindo cadastrar uma senha com menos de 08 caracteres. Temos abaixo do campo de Senha um aviso informando que a senha precisa ter no mínimo 08 caracteres.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> No campo de senha cadastrar uma senha que contenha menos de 08 caracteres -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo cadastrando uma senha com menos de 08 caracteres, o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir o cadastro e a criação de uma conta cujo campo senha não tenha os devidos requisitos solicitados em tela.

Cenário de Teste

Dado que o usuário preencha os campos 'Senha’ e ‘Confirmar Senha’ com um valor inferior à 08 caracteres

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo Senha inválido. Sua senha deve conter no mínimo 08 dígitos e 01 caractere especial”

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 23 - Permite cadastrar uma senha sem caractere especial.**

**Descrição**: O sistema está permitindo cadastrar uma senha sem caractere especial. Temos abaixo do campo de Senha um aviso informando que a senha precisa ter no mínimo 08 caracteres.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> No campo de senha cadastrar uma senha que sem caractere especial -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** Mesmo cadastrando uma senha sem o caractere especial, o sistema está permitindo criar uma conta.

**Resultado esperado:** O sistema não deve permitir o cadastro e a criação de uma conta cujo campo senha não tenha os devidos requisitos solicitados em tela.

Cenário de Teste

Dado que o usuário preencha os campos 'Senha’ e ‘Confirmar Senha’ com um valor que não contenha um caractere especial

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “Campo Senha inválido. Sua senha deve conter no mínimo 08 dígitos e 01 caractere especial”

**Severidade:** Crítica.

**Prioridade:** Alta.

**Bug 23 - Permite cadastrar senha e confirmação de senha diferentes**

**Descrição**: O sistema possui um campo de senha e de confirmar senha, porém não está realizando a validação de confirmação da senha.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> No campo 'Confirmar senha' inserir um valor diferente do inserido no campo ‘Senha’ -> Preencher os demais campos corretamente -> Selecionar o botão ‘Criar conta’.

**Resultado atual:** O sistema permite cadastrar e criar uma conta mesmo que os campos ‘Senha’ e ‘Confirmar senha’ sejam diferentes.

**Resultado esperado:** O sistema não deve permitir o cadastro e a criação de uma conta sem a confirmação da senha corretamente.

Cenário de Teste

Dado que o usuário preencha os campos 'Senha’ e ‘Confirmar Senha’ com valores diferentes um do outro

E preencha os demais campos corretamente

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem “As senhas não coincidem”

**Severidade:** Crítica.

**Prioridade:** Alta.

**Feature 02 – Tela Simples de Sucesso**

**Bug 24 - Aviso incorreto de direcionamento para o login.**

**Descrição**: Logo após o usuário criar sua conta, quando está na tela ‘Conta criada com sucesso’ o botão de direcionamento para o login lê “Sair da conta”, mas deveria ler “Acesse sua conta”. Isso passa a mensagem incorreta para o usuário, induzindo ao erro.

**Passos para reproduzir:** Na tela ‘Criar conta’ -> Preencher todos os campos corretamente -> Selecionar o botão ‘Criar conta’ -> Redirecionamento para a tela “Conta criada com sucesso” -> Observar o botão “Sair da conta”.

**Resultado atual:** O botão de redirecionamento para o login está como “Sair da conta”.

**Resultado esperado:** No botão onde se lê “Sair da conta” deve-se ler “Acesse sua conta”.

**Severidade:** Média.

**Prioridade:** Média.

**Feature 03 – Tela de Login**

**Bug 25 - Escrita da palavra ‘E-mail’ incorreta.**

**Descrição:** A palavra ‘E-mail’ está escrita de maneira incorreta.

**Passos para reproduzir:** Acessar a tela inicial -> Visualizar campo ‘E-mail’ na tela ‘Acesse sua conta’

**Resultado atual:** A palavra ‘E-mail’ está escrita incorretamente: ‘Email’.

**Resultado esperado:** A forma mais recomendada e considerada correta na norma culta da língua portuguesa, inclusive pelo Vocabulário Ortográfico da Língua Portuguesa (VOLP) da Academia Brasileira de Letras (ABL), é com hífen.

Onde se lê ‘Email’ deve-se ler ‘E-mail’.

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Bug 26 - O ícone de ícone de visibilidade de senha do campo ‘Senha’ somente aparece quando o usuário digita no campo.**

**Descrição:** Atualmente ao notarmos o place holder do campo ‘Senha’ está com a máscara que aparece ao digitarmos uma senha, porém não está apresentando o ícone de visibilidade de senha, que só aparece quando o usuário digitar algo no campo, o que pode gerar confusão ao usuário.

**Passos para reproduzir:** Acessar a tela inicial -> Visualizar o campo ‘Senha’ -> Digitar sua senha -> Observar que o ícone só está aparecendo ao digitarmos algo no campo.

**Resultado atual:** Não temos o ícone de visualização de senha em todo o momento do fluxo.

**Resultado esperado:** Sugiro ajustar o place holder do campo ‘Senha’ para ‘Digite sua senha', para evitar confusão por parte do usuário.

Quando o usuário digitar sua senha o texto do place holder deve sumir e ser substituído pelos asteriscos de ocultação de senha.

Inserir um ícone de visualização de senha em todo o fluxo do processo (antes, durante e depois da digitação do campo) – um ícone de olho no campo de senha que permitirá ao usuário alternar entre esconder e mostrar os caracteres digitados no campo da senha.

Ao ocultar a senha o ícone deve mostrar um olho fechado; ao mostrar a senha deve apresentar um olho aberto.

O ícone de visualizar senha deve ser apresentado para o usuário em todos os momentos do fluxo de acesso.

**Severidade:** Média.

**Prioridade:** Média.

**Bug 27 - Permite realizar login sem preencher os campos de acesso**

**Descrição**: Caso o usuário esteja na tela de acesso e clique no botão ‘Entrar’ ele consegue entrar no sistema mesmo sem preencher suas credenciais de acesso.

**Passos para reproduzir:** Na tela ‘Acesse sua conta’ -> Não preencher nenhum campo (E-mail e Senha) -> Selecionar o botão ‘Entrar’.

**Resultado atual:**

Quando usuário seleciona o botão ‘Entrar’ mesmo sem preencher os campos ‘E-mail’ e ‘Senha’ o sistema está permitindo acesso.

**Resultado esperado:**

Caso o usuário tente realizar login sem preencher o campo ‘E-mail’ e/ou ‘Senha’ o sistema deve retornar uma mensagem de campo obrigatório, forçando o usuário a preencher suas credenciais de corretamente.

Cenário de Teste – Realizar Login com sucesso.

Dado que o usuário esteja na tela ‘Acesse sua conta’

E preencha suas credenciais corretamente

Quando selecionar o botão ‘Entrar’

Então o sistema deve redirecionar o usuário para a página inicial.

Cenário de Teste – Tentar realizar login sem sucesso.

Dado que o usuário esteja na tela ‘Acesse sua conta’

E não preencha suas credenciais corretamente

Quando selecionar o botão ‘Entrar’

Então o sistema deve retornar a mensagem de ‘Campo obrigatório’ onde houve preenchimento incorreto ou não preenchimento do campo.

**Severidade:** Crítica

**Prioridade:** Alta.

**Bug 28 - Mensagem de ‘Erro inesperado’ ao realizar login com sucesso.**

**Descrição**: Quando o usuário faz login no sistema a tela apresenta a mensagem ‘Login realizado com sucesso’, juntamente com a mensagem ‘Erro inesperado’ no canto inferior da tela.

Ao acessar os logs da tela pela opção Inspecionar do console, não temos nenhum log de erro, somente de sucesso.

**Passos para reproduzir:** Na tela ‘Acesse sua conta’ -> Preencher suas credenciais corretamente -> Selecionar o botão ‘Entrar’ -> Redirecionamento para a tela ‘Login realizado com sucesso’.

**Resultado atual:** Ao realizar login corretamente o usuário está recebendo duas mensagens:  
1. Login realizado com sucesso – em tela centralizado.

2. Erro inesperado – no canto inferior esquerdo da tela.

**Resultado esperado:** Caso o usuário realize login corretamente a mensagem a ser mostrada deve ser ‘Login realizado com sucesso’.

Mensagens de erro só devem ser mostradas caso alguma problemática ocorra – Aqui sugiro que possamos investigar os logs mais atentamente para descobrir se algum problema pode estar ocorrendo e não está apresentando o devido retorno.

Cenário de Teste - Realizar Login com sucesso.

Dado que o usuário esteja na tela ‘Acesse sua conta’

E preencha suas credenciais corretamente

Quando selecionar o botão ‘Entrar’

Então o sistema deve redirecionar o usuário para a página inicial.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bug 29 - Permite acessar a página de sucesso sem autenticação**

**Descrição**: Ao acessar diretamente a rota da página de sucesso pela URL, o sistema permite visualizar a tela mesmo sem login.

**Passos para reproduzir:** Abrir navegador -> Acessar diretamente a URL da página de sucesso (https://qa-play-sim.lovable.app/sucesso?op=login)

**Resultado atual:** Página de sucesso é exibida.

**Resultado esperado:** Ao tentar acessar a URL de sucesso o sistema deve redirecionar para a tela de login.

**Severidade:** Alta.

**Prioridade:** Alta.

**Bugs prioritários de resolução**

Os seguintes bugs devem ser corrigidos primeiro pois afetam funcionalidades críticas do sistema, relacionadas à validação de dados e segurança.

Quando o sistema permite criar contas ou realizar login sem o preenchimento dos campos obrigatórios, ele compromete a integridade das informações armazenadas, podendo gerar registros incompletos ou inválidos na base de dados.

Além disso, no caso do acesso ao sistema, isso representa um risco de segurança, pois pode permitir que usuários entrem na aplicação sem autenticação adequada.

Corrigir esses bugs primeiro garante que o sistema tenha validações essenciais funcionando corretamente, evitando problemas maiores nas demais funcionalidades.

**Bug 01 - Permite realizar login sem preencher os campos de acesso**

**Descrição**: Caso o usuário esteja na tela de acesso e clique no botão ‘Entrar’ ele consegue entrar no sistema mesmo sem preencher suas credenciais de acesso.

**Passos para reproduzir:** Na tela ‘Acesse sua conta’ -> Não preencher nenhum campo (E-mail e Senha) -> Selecionar o botão ‘Entrar’.

**Resultado atual:**

Quando usuário seleciona o botão ‘Entrar’ mesmo sem preencher os campos ‘E-mail’ e ‘Senha’ o sistema está permitindo acesso.

**Resultado esperado:**

Caso o usuário tente realizar login sem preencher o campo ‘E-mail’ e/ou ‘Senha’ o sistema deve retornar uma mensagem de campo obrigatório, forçando o usuário a preencher suas credenciais de corretamente.

Cenário de Teste – Realizar Login com sucesso.

Dado que o usuário esteja na tela ‘Acesse sua conta’

E preencha suas credenciais corretamente

Quando selecionar o botão ‘Entrar’

Então o sistema deve redirecionar o usuário para a página inicial.

Cenário de Teste – Tentar realizar login sem sucesso.

Dado que o usuário esteja na tela ‘Acesse sua conta’

E não preencha suas credenciais corretamente

Quando selecionar o botão ‘Entrar’

Então o sistema deve retornar a mensagem de ‘Campo obrigatório’.

**Severidade:** Crítica

**Prioridade:** Alta.

**Bug 02 - Permite criar conta sem preencher os campos de informação necessários.**

**Descrição**: O sistema está permitindo criar uma conta sem preencher nenhum dos campos de informação solicitados.

Como não possuímos Critérios de Aceite para a funcionalidade ‘Criar conta’, partimos do pressuposto que todos os campos são obrigatórios.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Não preencher nenhum campo de informação -> Selecionar o botão ‘Criar conta’ -> Redirecionamento para a tela ‘Conta criada com sucesso’.

**Resultado atual:** Mesmo sem preencher nenhum campo o sistema permite criar uma conta e redireciona o usuário para a tela ‘Conta criada com sucesso’

**Resultado esperado:**

O sistema não deve permitir a criação de uma conta sem o preenchimento correto dos campos de informação.

Cenário de Teste

Dado que o usuário não preencha o campo <campo de informação>

Quando selecionar o botão ‘Criar conta’

Então o sistema deve retornar a mensagem <mensagem>

Exemplos:

| Campo de Informação | Mensagem |

| Nome Completo | “O campo ‘Nome Completo é obrigatório” |

| Telefone | “O campo ‘Telefone’ é obrigatório” |

| E-mail | “O campo ‘E-mail’ é obrigatório” |

| Senha | “O campo ‘Senha’ é obrigatório” |

| Confirmar senha | “O campo ‘Confirmar senha’ é obrigatório” |

**Severidade**: Crítica.

**Prioridade**: Alta.

**Sugestões de Melhorias para o sistema**

**Melhoria 01 - Realizar ajuste no place holder do campo de informação ‘Nome Completo’**

**Descrição:** Atualmente o place holder do campo ‘Nome Completo’ está como ‘Seu nome’, o que não segue um padrão correto para boa experiência do usuário.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar campo ‘Nome Completo’ na tela ‘Crie sua conta’

**Resultado atual:** O placeholder do campo ‘Nome Completo’ está como ‘Seu nome’

**Resultado esperado:** Para seguir um padrão de boa experiência sugiro mudar o place holder para ‘Digite aqui’.

Ajustar coloração do place holder para um tom mais fraco, como descrito em regras, para não confundir o usuário.

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Melhoria 02 - Realizar ajuste no place holder do campo de informação ‘E-mail'**

**Descrição:** Atualmente o place holder do campo ‘E-mail’ está como ‘seu@rmail.com’, o que não segue um padrão correto para boa experiência do usuário.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar campo ‘E-mail’ na tela ‘Crie sua conta’

**Resultado atual:** O placeholder do campo ‘E-mail’ está como ‘seu@email.com’

**Resultado esperado:** Para seguir um padrão de boa experiência sugiro mudar o place holder para ‘exemplo@mail.com’.

Ajustar coloração do place holder para um tom mais fraco, como descrito em regras, para não confundir o usuário.

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Melhoria 03 - Realizar ajuste no place holder dos campos de informação**

**'Senha’ e ‘Confirmar senha’**

**Descrição:** Atualmente o place holder dos campos ‘Senha’ e ‘Confirmar senha’ está com a máscara que aparece ao digitarmos uma senha, o que pode gerar confusão para o usuário.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar os campos ‘Senha’ e ‘Confirmar senha’

**Resultado atual:** Atualmente o place holder dos campos ‘Senha’ e ‘Confirmar senha’ está com a máscara que aparece ao digitarmos uma senha

**Resultado esperado:** Para seguir um padrão de boa experiência para o usuário deve-se alterar o place holder do campo ‘Senha’ para ‘Digite sua senha'

No place holder do campo ‘Confirmar senha’ alterar para ‘Confirme sua senha’

Ajustar coloração do place holder para um tom mais fraco, como descrito em regras, para não confundir o usuário.

**Severidade:** Média.

**Prioridade:** Média.

**Melhoria 04 - Ajustar mensagem de regra para a configuração da senha.**

**Descrição:** Atualmente e mensagem informando como a senha deve ser configurada parece confuso e repete duas vezes a mesma palavra (caractere).  
A palavra ‘caractere’ está escrita de maneira incorreta.

**Passos para reproduzir:** Acessar a tela inicial -> Selecionar opção ‘Criar conta’ -> Visualizar a mensagem de configuração de senha logo abaixo dos campos ‘Senha’ e ‘Confirmar senha’.

**Resultado atual:** Atualmente a mensagem de configuração da senha é: “A senha precisa ter no mínimo 8 caracteres e 1 caractere especial.”

**Resultado esperado:** Sugiro ajustar a mensagem para: “Sua senha deve conter no mínimo 08 dígitos e pelo 01 caractere especial”

**Severidade:** Baixa.

**Prioridade:** Baixa.

**Melhoria 05 - Realizar ajuste no place holder do campo ‘E-mail' na tela ‘Acesse sua conta’**

**Descrição:** Atualmente o place holder do campo ‘E-mail’ está como ‘seu@rmail.com’, o que não segue um padrão correto para boa experiência do usuário.

**Passos para reproduzir:** Acessar a tela inicial -> Visualizar campo ‘E-mail’ na tela ‘Acesse sua conta’

**Resultado atual:** O placeholder do campo ‘E-mail’ está como ‘seu@email.com’

**Resultado esperado:** Para seguir um padrão de boa experiência sugiro mudar o place holder para ‘exemplo@mail.com’.

Ajustar coloração do place holder para um tom mais fraco, como descrito em regras, para não confundir o usuário.

**Severidade:** Baixa.

**Prioridade:** Baixa.