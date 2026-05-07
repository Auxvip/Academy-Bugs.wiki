
***

### TC-001 – Aplicar View 10 ou 50 itens

**Objetivo:**  
Validar a aplicação correta da paginação ao selecionar as opções de View “10” ou “50”.

**Pré-condições:**  
- Usuário na página inicial  
- Lista de itens carregada  

**Passos:**
1. Acessar a URL do sistema
2. Localizar o seletor "View"
3. Selecionar a opção “10” ou “50”

**Resultado Esperado:**  
- Página recarrega sem erros  
- Opção “10” ou “50” aparece em cor cinza indicando a seleção do elemento
- Lista exibe no máximo “10” ou “50” itens  
- Paginação atualizada corretamente  

**Resultado Obtido:**  
- Página apresenta crash após selecionar a opção “10” ou “50”
- Tela fica em branco e não responde

**Status:**  
REPROVADO  

**Observação:**  
Bug reportado – BUG-001


***

### TC-002 – Opção "DropDown" Sorting

**Objetivo:**  
Validar Opção "DropDown" Sorting se todas opções aparecem e se organizam conforme descrição.

**Pré-condições:**  
- Sistema disponível  
- Usuário na página inicial  

**Passos:**
1. Acessar a URL do sistema
2. Clicar no menu Drop Down "Default Sorting"
3. Selecionar uma das opções disponiveis

**Resultado Esperado:**  
- A ordenação dos itens deverá ser organizada conforme opção selecionada

**Resultado Obtido:**  
- Os itens são reorganizados conforme opção selecionada corretamente

**Status:**  
- Aprovado

**Observações:**  
- Todas opções de ordenação estão com o resultado obtido

***

### TC-003 – Incluir Itens no carrinho

**Objetivo:**  
Incluir Itens no carrinho e opções serem dispostas corretamente

**Pré-condições:**  
- Sistema disponível  
- Usuário na página inicial  
- Clicar na opção "ADD TO CART" de qualquer item

**Passos:**
1. Clicar na opção "ADD TO CART" de qualquer item

**Resultado Esperado:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Obtido:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Status:**  
- Rejeitado

**Observação**  
- Este teste deve servir para todos itens do carrinho, excessoes, resultados obtidos e Bugs serão tratados a parte

***

### TC-004 – Título do Caso de Teste

**Objetivo:**  
Descrever de forma clara o que será validado.

**Pré-condições:**  
- Sistema disponível  
- Usuário na página inicial  
- Navegador aberto

**Dados de Teste:**  
- Usuário: user_test  
- Senha: password123  

**Passos:**
1. Acessar a URL do sistema
2. Clicar no botão "Login"
3. Informar usuário válido
4. Informar senha válida
5. Clicar em "Entrar"

**Resultado Esperado:**  
- Usuário autenticado com sucesso  
- Redirecionamento para a página inicial  
- Mensagem de sucesso exibida

**Resultado Obtido:**  
(A preencher após execução)

**Status:**  
- Não Executado / Aprovado / Reprovado / Bloqueado

**Observações:**  
- Campo para comentários adicionais ou evidências

***

### TC-999 – Título do Caso de Teste

**Objetivo:**  
Descrever de forma clara o que será validado.

**Pré-condições:**  
- Sistema disponível  
- Usuário na página inicial  
- Navegador aberto

**Dados de Teste:**  
- Usuário: user_test  
- Senha: password123  

**Passos:**
1. Acessar a URL do sistema
2. Clicar no botão "Login"
3. Informar usuário válido
4. Informar senha válida
5. Clicar em "Entrar"

**Resultado Esperado:**  
- Usuário autenticado com sucesso  
- Redirecionamento para a página inicial  
- Mensagem de sucesso exibida

**Resultado Obtido:**  
(A preencher após execução)

**Status:**  
- Não Executado / Aprovado / Reprovado / Bloqueado

**Observações:**  
- Campo para comentários adicionais ou evidências