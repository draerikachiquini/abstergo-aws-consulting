# Relatório de Implementação de Serviços AWS

**Data:** 06 de Fevereiro de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Érika Chiquini

---

## 1. Introdução
Este relatório apresenta o processo de implementação de ferramentas e padrões na empresa **Abstergo Industries**, realizado por **Érika Chiquini**. O objetivo central do projeto foi elencar 3 serviços AWS estratégicos para a migração da startup, visando a padronização de APIs RESTful e a diminuição imediata de custos operacionais.

---

## 2. Descrição do Projeto
O projeto foi dividido em 3 etapas fundamentais, cada uma focada em um pilar do AWS Well-Architected Framework:

### Etapa 1: Computação Eficiente e Escalável
- **Nome da ferramenta:** **AWS Lambda**
- **Foco da ferramenta:** Execução de código Serverless (Pague pelo uso).
- **Descrição de caso de uso:** Implementação da lógica de padronização de endpoints. Ao utilizar Lambda para processar as rotas da API, a Abstergo elimina custos com servidores ociosos, pagando apenas pelos milissegundos em que a lógica de conversão de CamelCase para kebab-case é executada.

### Etapa 2: Armazenamento Otimizado
- **Nome da ferramenta:** **Amazon S3 com Intelligent-Tiering**
- **Foco da ferramenta:** Gestão automática do ciclo de vida de dados.
- **Descrição de caso de uso:** Armazenamento de logs de requisições e documentação técnica. O Intelligent-Tiering monitora os padrões de acesso e move automaticamente os dados para camadas de custo menor, garantindo economia sem impactar a disponibilidade dos manuais da API.

### Etapa 3: Governança Financeira
- **Nome da ferramenta:** **AWS Budgets**
- **Foco da ferramenta:** Monitoramento e controle de custos.
- **Descrição de caso de uso:** Criação de orçamentos personalizados para monitorar os custos de migração. O serviço emitirá alertas automáticos caso os gastos com a nova infraestrutura de APIs ultrapassem o limite estabelecido, garantindo que a consultoria entregue a solução dentro da meta financeira da startup.

---

## 3. Conclusão
A implementação das ferramentas e padrões na empresa **Abstergo Industries** tem como benefícios esperados a **modernização da arquitetura de software, escalabilidade automática e controle total sobre o faturamento de nuvem**. Estas medidas aumentarão a eficiência técnica e a previsibilidade financeira, permitindo que a startup foque no desenvolvimento de novas funcionalidades em Java/Spring Boot.

Recomenda-se a continuidade da utilização das ferramentas implementadas e a futura adoção de ferramentas de observabilidade, como o Amazon CloudWatch, para monitorar a performance das rotas padronizadas.

---

## 4. Anexos
- Código-fonte do Padronizador de Rotas (Java).
- Guia de Design RESTful para Desenvolvedores.
- Dashboard de Previsão de Custos AWS.

**Assinatura do Responsável pelo Projeto:** *[Seu Nome Completo]*
