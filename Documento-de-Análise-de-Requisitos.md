# Documento de Análise de Requisitos (BRD) - Sistema de Condomínio Empresarial

**Última Atualização:** 14 de agosto de 2025
**Versão:** 1.0 (MVP)

---

## 🎯 Visão Geral e Objetivo do MVP

O objetivo desta primeira versão (MVP) é desenvolver o **módulo financeiro** da plataforma de gestão para condomínios empresariais. O sistema irá automatizar o ciclo de cobranças, facilitar o pagamento para os inquilinos e fornecer ao síndico uma visão clara da saúde financeira do condomínio, resolvendo o problema mais crítico da gestão.

---

## 👥 Perfis de Usuário (Escopo do MVP)

### **Gestor do Condomínio (Síndico)**

- **Quem é?** O usuário principal do sistema, responsável por toda a gestão.
- **Objetivo:** Automatizar tarefas repetitivas, reduzir a inadimplência e ter dados confiáveis para a prestação de contas.

### **Gestor da Empresa (Inquilino)**

- **Quem é?** O cliente que paga a mensalidade do condomínio.
- **Objetivo:** Pagar as taxas de forma simples e rápida, e ter um registro claro de seus pagamentos.

---

## 🗺️ Jornada e Funcionalidades do MVP

### **Etapa 1: Configuração Inicial (Síndico)**

- [ ]  **Cadastro de Empresas:** Área para cadastrar empresas com CNPJ, Razão Social, e-mail do responsável e parâmetros de cobrança.
- [ ]  **Regra de Cálculo:** Configurar como a cobrança mensal é calculada (valor fixo, por m², etc.).
- [ ]  **Cadastro de Despesas:** Ferramenta para lançar os gastos do condomínio (data, descrição, valor, categoria).
- [ ]  **Configuração do Gateway de Pagamento:** Conectar o sistema a um provedor de pagamentos para gerar boletos e PIX.

> ℹ️ Ponto Técnico Crucial
Para gerar Boletos e PIX, precisaremos integrar uma API de Gateway de Pagamento (ex: PagSeguro, Mercado Pago, Stripe, Efí). O sistema irá usar esse serviço para processar as transações financeiras de forma segura.
> 

### **Etapa 2: Geração da Cobrança (Automático e Manual)**

- [ ]  **Geração Automática Mensal:** O sistema deve gerar as cobranças recorrentes para todas as empresas ativas na data programada.
- [ ]  **Adição de Taxas Extras:** Permitir que o Síndico adicione cobranças avulsas a uma mensalidade.
- [ ]  **Cálculo de Multa e Juros:** O sistema deve aplicar automaticamente encargos sobre cobranças pagas após o vencimento.

### **Etapa 3: Pagamento (Jornada do Empresário)**

- [ ]  **Notificação de Cobrança:** Envio de e-mail automático para o Gestor da Empresa com detalhes e link para pagamento.
- [ ]  **Portal do Cliente:** Uma página segura e simples onde o cliente pode ver os detalhes da cobrança e escolher o método de pagamento.
- [ ]  **Opções de Pagamento:** Na página, o cliente pode gerar e copiar a linha digitável do Boleto ou gerar/escanear um QR Code PIX.
- [ ]  **Histórico de Pagamentos:** O cliente pode visualizar seu histórico de cobranças (Paga, Em aberto, Vencida).

### **Etapa 4: Controle e Conciliação (Jornada do Síndico)**

- [ ]  **Dashboard Financeiro:** Tela principal com indicadores chave em tempo real: Receitas (Previsto vs. Realizado), Despesas do Mês e Taxa de Inadimplência.
- [ ]  **Baixa Automática de Pagamentos:** O sistema deve marcar uma cobrança como "Paga" automaticamente ao receber a confirmação do gateway de pagamento.
- [ ]  **Relatório de Inadimplentes:** Uma lista clara de empresas com pagamentos atrasados.

### **Etapa 5: Transparência e Prestação de Contas**

- [ ]  **Relatório de Prestação de Contas:** Permitir que o Síndico gere um relatório em PDF de um período, contendo o resumo das receitas, a lista de despesas e o balanço final.

---

## 💡 Histórias de Usuário (User Stories)

- **US-SINDICO-01:** Como um **Síndico**, eu quero **ver um dashboard com o total a receber, o total recebido e a taxa de inadimplência**, para que eu possa **entender a saúde financeira do condomínio rapidamente.**
- **US-SINDICO-02:** Como um **Síndico**, eu quero que o **sistema gere e envie as cobranças mensalmente de forma automática**, para que eu **economize tempo e evite erros manuais.**
- **US-EMPRESARIO-01:** Como um **Gestor de Empresa**, eu quero **receber um e-mail com um link para pagar minha mensalidade via PIX ou Boleto**, para que eu possa **quitar minhas obrigações de forma rápida e conveniente.**
- **US-SINDICO-03:** Como um **Síndico**, eu quero **gerar um relatório de prestação de contas com todas as receitas e despesas do mês**, para que eu possa **compartilhar os resultados com os condôminos de forma transparente.**