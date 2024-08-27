## 3.2 Colaboração entre Classes
* O objetivo desde tópico é apresentar as principais colaboração entre as classes para executar suas funções dentro de sistema.

## 3.2.1 Cartão

![foto2](https://github.com/user-attachments/assets/ecfe0244-05e3-41ca-a6be-eb6e75cd917a)

3.2.2 Lógica das Responsabilidade
**Classes**; Posse
**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário(matricula)existe.
- Criar objeto usuário
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se a chave esta disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha.
- Add data de entrega da chave.
- Mudar a Chave para indisponível.

**Responsabilidade**; devolver()-Retirar a posse da chave de um usuário.
- Informar a hora e data da posse da chave.
- Add a data de devolução da chave.
- Mudar a chave para disponível.
- Verificar se a chave existe.

**Responsabilidade**; emAberto() -Pesquisar a posse das chaves.
- Se uma chave for informado, Verificar se a chave existe.
- Exibir os dados do Usuário que esta com a chave.
- Caso contrario, se um usuário for informado, Verificar se esse usuário existe.
- Exibir os dados da Chave que esta de posse do usuário.

**Responsabilidade**; emAberto() -Lista todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registradas.
- Retornar as posses que estão em aberto.

**Responsabilidade**; notificacao() -Gerar notificacao para todos os usuários.
- Verificar data de devolucao
- Verificar a posse das chaves em aberto.

**Responsabilidade**; transferir() -Transferir a posse de uma chave para outro usuário.
- Mudar a posse da chave do antigo Usuário para novo usuário
- Informar data e hora da entrega.
- Verificar lista de posses das chaves.
