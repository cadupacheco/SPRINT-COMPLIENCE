# 🧪 PLANO DE TESTES - SPRINT 4 (COMPLIANCE, QA & TESTS)

## 🔹 Parte A — Testes Manuais

| ID | Funcionalidade | Entrada | Saída Esperada | Procedimento |
|----|----------------|----------|----------------|---------------|
| 1 | Visualizar motos no pátio | Usuário logado acessa /motos | Lista de motos exibida corretamente | Acessar o sistema → clicar em “Visualizar motos” |
| 2 | Login válido | Email e senha corretos | Usuário é redirecionado para a dashboard | Preencher login e senha válidos e clicar em “Entrar” |
| 3 | Login inválido | Email ou senha incorretos | Mensagem “Usuário ou senha inválidos” | Preencher login e senha incorretos e clicar em “Entrar” |
| 4 | Cadastro de moto | Dados válidos do veículo | Moto cadastrada e exibida na lista | Acessar tela de cadastro e preencher dados obrigatórios |

📌 **Observações:**
- Testes foram criados como *Test Cases* nos Work Items do Azure Boards (IDs 139 e 140).
- Dados de entrada e saída controlados e replicáveis.
- Resultados esperados validados visualmente.

---

## 🔹 Parte B — Testes Automatizados (Selenium IDE)

| Nº | Caso de Teste | Descrição | Status |
|----|----------------|------------|---------|
| 1 | Login válido | Verifica login com credenciais corretas | ✅ Pass |
| 2 | Login inválido | Testa validação de login incorreto | ✅ Pass |
| 3 | Visualizar motos no pátio | Garante que a listagem é exibida | ✅ Pass |
| 4 | Cadastro de moto | Valida fluxo de cadastro e retorno na lista | ✅ Pass |

📦 Projeto Selenium IDE: `/automation/ideatec-tests.side`  
🎥 Vídeo de evidência: `/evidencia/evidencia_tests_sprint4.mp4`

---

## 🔹 Execução
- Base URL: `http://localhost:8080`  
- Browser: Google Chrome  
- Ferramenta: Selenium IDE  
- Execução: manual via interface e vídeo gravado como evidência

---

## 🔹 Repositório e Azure Boards
- Repositório: [Azure DevOps - IdeaTec (branch develop)](https://dev.azure.com/RM558514/IdeaTec/_git/IdeaTec?version=GBdevelop)
- Work Items:  
  - **139** – API: Visualizar Motos no Pátio  
  - **140** – Visualizar motos no pátio - test  
