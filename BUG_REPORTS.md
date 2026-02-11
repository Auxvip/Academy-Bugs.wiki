### BUG-001 – Crash ao clicar no seletor "10" ou "50" da opção View

**Resumo:**  
Ao selecionar a opção "10" no seletor View, a aplicação encerra o carregamento e exibe tela em branco.


**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Pré-condição:**  
- Usuário na página inicial com lista de itens carregada 

**Passos para Reproduzir:**
1. Acessar a URL do sistema
2. Localizar o seletor "View"
3. Selecionar a opção "10"

**Resultado Esperado:**  
- Página recarrega sem erros  
- Opção 10 aparece em cor cinza indicando a seleção do elemento
- Lista exibe no máximo 10 itens  
- Paginação atualizada corretamente  

**Resultado Atual:**  
- Página apresenta crash após selecionar a opção "10"
- Tela fica em branco e não responde

**Severidade:**  
Crítica

**Prioridade:**  
Alta

**Status:**  
Aberto

**Evidências:**  
- Screenshot: `ViewPage10or50.png`
<img width="3836" height="2358" alt="ViewPage10or50" src="https://github.com/user-attachments/assets/d5ed8a95-83fc-474f-9443-2132ce9f6ec4" />


**Caso de Teste Relacionado:**  
TC-001

--

### BUG-002 – Incluir item no carrinho "DARK BLUE DENIN JEANS" redireciona para tela de login

**Resumo:**  
Incluir item no carrinho "DARK BLUE DENIN JEANS" redireciona para tela de login


**Ambiente:**  
- URL: https://academybugs.com/find-bugs/
- Navegador: Chrome (Versão 144.0.7559.133 (Versão oficial) 64 bits)
- Sistema Operacional: Windows 11

**Pré-condição:**  
- Sistema disponível  
- Usuário na página inicial  
- Clicar na opção "ADD TO CART" de qualquer item

**Passos para Reproduzir:**
1. Localizar o item "DARK BLUE DENIN JEANS"

**Resultado Esperado:**  
- Texto informado abaixo do item "ADD TO CART"
- Aparece a mensagem "SUCESSFULLY ADDED TO YOUR SHOPPING CART"
- Botão alterado para cor Verde e escrito "Checkout Now"
- Aparecer o texto acima dos produtos com o Texto "Product sucessfully added to your cart" com a opção "VIEW CART"

**Resultado Atual:**  
- Texto informado incorreto "Login for pricing"
- Ao clicar na opção "Login for pricing" a pagina é direcionada para a tela de login de usuario.

**Severidade:**  
Crítica

**Prioridade:**  
Alta

**Status:**  
Aberto

**Evidências:**  
- Screenshot: 
`DARK BLUE DENIN JEANS BUG.png`
`DARK BLUE DENIN JEANS LOGIN BUG.png`

**Caso de Teste Relacionado:**  
TC-003

--

