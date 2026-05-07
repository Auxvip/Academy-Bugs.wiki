***
### Execução – TC-001 – Aplicar View 10 ou 50 itens

**Data da Execução:**  
10/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- Página recarrega sem erros  
- Opção “10” ou “50” aparece em cor cinza indicando a seleção do elemento
- Lista exibe no máximo “10” ou “50” itens
- Paginação atualizada corretamente 

**Resultado Obtido:**  
- Página apresenta crash após selecionar a opção "10" ou "50" e tela fica em branco e não responde

**Status:**  
- Reprovado  

**Evidências:**  
- Screenshot: `ViewPage10or50.png`

**Defeito Relacionado:**  
- BUG-001 

***

### Execução – TC-002 – Opção "DropDown" Sorting

**Data da Execução:**  
10/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- A ordenação dos itens deverá ser organizada conforme opção selecionada

**Resultado Obtido:**  
- Os itens são reorganizados conforme opção selecionada corretamente

**Status:**  
- Aprovado

**Observações:**  
- Todas opções de ordenação estão com o resultado obtido

**Evidências:**  
- Screenshot: `DropDownSorting.png`

***

### Execução – TC-003 – Incluir item no carrinho "DNK Yellow Shoes"

**Data da Execução:**  
11/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Obtido:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrita alterada para "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Status:**  
- Aprovado

**Observações:**  
Item testado DNK Yellow Shoes

**Evidências:**  
- Screenshot: `DNK Yellow Shoes ADD TO CART.png`

***

### Execução – TC-003 – Incluir item no carrinho "DARK GREY JEANS"

**Data da Execução:**  
11/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Obtido:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrita alterada para "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Status:**  
- Aprovado

**Observações:**  
Item testado DARK GREY JEANS

**Evidências:**  
- Screenshot: `DARK GREY JEANS ADD TO CART.png`

***

### Execução – TC-003 – Incluir item no carrinho "FLAMINGO TSHIRT"

**Data da Execução:**  
11/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Obtido:**  
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrita alterada para "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Status:**  
- Aprovado

**Observações:**  
Item testado FLAMINGO TSHIRT

**Evidências:**  
- Screenshot: `FLAMINGO TSHIRT ADD TO CART.png`

***

### Execução – TC-003 – Incluir item no carrinho "DARK BLUE DENIN JEANS"

**Data da Execução:**  
11/02/2026

**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Executor:**  
Guilherme

**Resultado Esperado:**  
- Texto informado abaixo do item "ADD TO CART"
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Obtido:**  
- Texto informado incorreto "Login for pricing"
- Ao clicar na opção "Login for pricing" a pagina é direcionada para a tela de login de usuario.

**Status:**  
- Reprovado

**Observações:**  
Item testado DARK BLUE DENIN JEANS

**Defeito relacionado:** 
BUG-002

**Evidências:**  
- Screenshot: 
`DARK BLUE DENIN JEANS BUG.png`
`DARK BLUE DENIN JEANS LOGIN BUG.png`

***
