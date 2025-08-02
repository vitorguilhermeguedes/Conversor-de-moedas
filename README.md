# 💰 Conversor de Moedas

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![Linguagem](https://img.shields.io/badge/linguagem-JavaScript-yellow)
![Tecnologia](https://img.shields.io/badge/front--end-HTML%2FCSS-orange)

Um projeto funcional de um conversor de moedas que utiliza taxas de câmbio em tempo real para fornecer valores precisos. A interface é limpa, intuitiva e exibe os detalhes da conversão para o usuário.

---

### Demonstração Ao Vivo

**Acesse o projeto em funcionamento clicando no link abaixo:**

➡️ **[Conversor de Moedas](https://vitorguilhermeguedes.github.io/Conversor-de-moedas/)**

---

---

### 🔧 Funcionalidades

* **Conversão em Tempo Real:** Converte valores entre 10 moedas populares.
* **Resultado Detalhado:** Exibe o resultado completo da conversão e a taxa de câmbio utilizada.
* **Taxas Atualizadas:** Busca as cotações mais recentes através da API [ExchangeRate-API](https://www.exchangerate-api.com/).
* **Interface Responsiva:** Funciona bem tanto em desktops quanto em dispositivos móveis.
* **Feedback ao Usuário:** Mostra uma animação de carregamento durante a busca e mensagens de erro claras na própria tela.

---

### 🚀 Tecnologias Utilizadas

* **HTML5:** Estrutura semântica e acessível.
* **CSS3:** Estilização moderna para uma interface agradável.
* **JavaScript (ES6+):** Lógica da aplicação, incluindo:
    * Manipulação do DOM.
    * Requisições assíncronas (`async/await` com `fetch`).
    * Tratamento de erros (`try/catch`).

---

### ▶️ Como Executar o Projeto Localmente

Se quiser rodar o projeto na sua própria máquina, siga os passos:

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/VitorGuilhermeGuedes/Conversor-de-moedas.git](https://github.com/VitorGuilhermeGuedes/Conversor-de-moedas.git)
    ```

2.  **Abra o projeto no navegador:**
    * Navegue até a pasta do projeto e abra o arquivo `index.html`.

O projeto já inclui uma chave de API para testes. Caso queira usar a sua própria chave, siga o passo abaixo.

3.  **(Opcional) Configure sua chave de API:**
    * Acesse [https://www.exchangerate-api.com/](https://www.exchangerate-api.com/) e crie uma conta gratuita para obter sua chave (API Key).
    * Abra o arquivo `main.js`, encontre a constante `API_URL` e substitua a chave existente pela sua.

    ```javascript
    // Substitua a chave no final da URL pela sua chave pessoal
    const API_URL = "[https://v6.exchangerate-api.com/v6/SUA_CHAVE_API_AQUI/latest/](https://v6.exchangerate-api.com/v6/SUA_CHAVE_API_AQUI/latest/)"
    ```

---

### 👨‍💻 Autor

Projeto desenvolvido por **Vitor Guilherme Guedes**.

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/vitorguilhermeguedes/)
[![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VitorGuilhermeGuedes)
