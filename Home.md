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
- Add data de entrega da chave.
- Mudar a Chave para indisponível.

**Responsabilidade**; devolver()-Retirar a posse da chave de um usuário.
- Informar a hora e data da posse da chave.
- Verificar se a chave existe.
- Retirada da chave para disponível. 
- Informar quem devolveu a chave.

  
