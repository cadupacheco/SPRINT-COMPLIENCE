# 🚀 Projeto Challenge FIAP - Gestão de Frotas (Motos + IoT + API + Mobile + Web)

Este projeto foi desenvolvido como parte do *Challenge FIAP - 2º semestre de 2025*, integrando as disciplinas de:
- Desenvolvimento com .NET (API)
- Desenvolvimento Mobile
- Desenvolvimento Web
- IoT (Internet of Things)
- Qualidade de Software e DevOps

---

## 📌 Objetivo
Criar uma solução completa para *monitoramento de motos*, integrando API, aplicações Mobile/Web e IoT para rastreamento em tempo real.

---

## 📂 Estrutura do Projeto

- *API (.NET)* → CRUD de motos e usuários + integração com banco Oracle  
- *Mobile (Xamarin/MAUI ou React Native)* → App para cadastro e visualização de motos  
- *Web (React ou Angular)* → Dashboard para gestão e visualização dos dados  
- *IoT (Arduino/ESP32 + MQTT)* → Envio de dados de localização e sensores  
- *DevOps* → Pipeline CI/CD + testes automatizados

---

## 📅 Organização Ágil no Azure Boards

O projeto foi organizado em *Epics, Features, PBIs e Tasks* no *Azure DevOps Boards*, distribuídos em 3 Sprints:

### 🟢 Sprint 1 e 2 (Fundação do Sistema, Dashboard e IoT inicial)
- Cadastro de Moto (API + App)
- Login de Usuário (API + App)
- Listagem de Motos (API)
- Dashboard Web (CRUD + listagem)
- Integração IoT (receber dados MQTT)
- Armazenamento no Oracle

### 🔵 Sprint 3 (Alertas + Qualidade & Deploy)
- Notificação em tempo real (IoT + API)
- Testes unitários e integração
- Pipeline CI/CD

---

## 📖 Exemplo de História de Usuário

*Cadastro de Moto*  
> Como administrador, quero cadastrar motos no sistema para que elas possam ser monitoradas.

*Critérios de Aceite:*
- Deve salvar no banco Oracle.
- Deve validar placa antes de gravar.
- Deve retornar mensagem de sucesso.
- Deve registrar data/hora do cadastro.

*Esforço:* 5 pontos

---

## ⚙ Tecnologias Utilizadas
- *.NET 8* (API REST)
- *Oracle Database*
- *React / Angular* (Web)
- *Xamarin/MAUI / React Native* (Mobile)
- *Arduino / ESP32 (C++)* + *MQTT*
- *Azure DevOps* (Boards + Pipelines)
- *JUnit / xUnit / Jest* (Testes)

---

## 📁 Estrutura
```
/automation → Projeto Selenium IDE (.side)
/evidencia → Vídeo de execução dos testes
TEST_PLAN.md → Plano de testes manuais e automatizados
README.md → Instruções e links
```

## 🧪 Ferramentas Utilizadas
- Selenium IDE (extensão Chrome)
- Azure DevOps Boards (Test Cases)
- Azure Repos (controle de versão)
- Aplicação IdeaTec rodando localmente (`http://localhost:8081`)

---

## ▶️ Execução dos Testes Automatizados

1. Instale a extensão **Selenium IDE** (Chrome ou Firefox).
2. Abra o projeto `automation/ideatec-tests.side`.
3. Base URL: `http://localhost:8080`
4. Clique em **Run All Tests** para executar os 4 cenários.

---

## 📹 Evidência
- **Vídeo mostrando as execuções**: disponível em `/evidencia`
  
- Demonstra app rodando localmente e testes em execução no Selenium IDE.

---

## 🔗 Links Importantes
- **Azure Boards**: https://dev.azure.com/RM558514/IdeaTec/_boards/board/t/IdeaTec
- **Branch Develop**: https://dev.azure.com/RM558514/IdeaTec/_git/IdeaTec?version=GBdevelop

---

## 👥 Equipe
- Carlos Eduar R C Pacheco - RM557323
- Pedro Augusto Costa Ladeira - RM558514

---

## 📎 Link do Projeto no Azure DevOps
👉 https://dev.azure.com/RM558514/IdeaTec

---

