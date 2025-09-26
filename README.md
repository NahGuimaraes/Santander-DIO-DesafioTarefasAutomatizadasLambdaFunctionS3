# 📜 Desafio DIO: Automação Serverless com S3 Object Lambda e IaC

## 🚀 Objetivo do Projeto
Este repositório documenta a implementação de uma arquitetura de **transformação de dados em tempo real** utilizando o **AWS S3 Object Lambda**, configurada integralmente via **Infraestrutura como Código (IaC)**, por meio do **AWS CloudFormation**.

O foco é consolidar a capacidade de **provisionamento automatizado** de uma arquitetura Serverless complexa na AWS.

---

## 💡 Conceitos Fundamentais
### **S3 Object Lambda**
Serviço que permite **transformar dados S3 em tempo de acesso (GET)**. A função Lambda atua como um *proxy*, executando a lógica de processamento antes de entregar o objeto ao cliente.

### **CloudFormation (CFN)**
Usado para garantir a **Infraestrutura como Código (IaC)**. O CFN automatiza a criação de múltiplos recursos interconectados (Access Points, Lambda, IAM Roles), garantindo que a infraestrutura seja rastreável e repetível.

### **Componentes-Chave**
* **Ponto de Acesso de Suporte (Supporting Access Point):** O *endpoint* S3 original de onde a Lambda buscará o objeto bruto.
* **Ponto de Acesso Object Lambda:** O *endpoint* que o cliente acessa.

---

## 🛠️ Detalhes da Implementação

### **Estrutura do Repositório:**
* `/cloudformation`: Contém o template `.yaml` do CloudFormation.
* `/lambda-source`: Contém o código-fonte da Função Lambda.
* `/images`: Contém capturas de tela e evidências de execução.

### **Recursos Provisionados pelo CFN:**
1.  **IAM Role:** Perfil de execução da Lambda. **Insight:** A permissão crucial é o acesso  ao **Ponto de Acesso de Suporte**.
2.  **Lambda Function:** A função com a lógica de transformação.
3.  **S3 Access Point:** O Ponto de Acesso de Suporte.
4.  **S3 Object Lambda Access Point:** O recurso final que integra a Função Lambda.

### **Lógica da Função Lambda (`lambda-source/index.py`):**
A função recebe o *payload* do Object Lambda, lê o objeto do S3 e o processa.

* ***Transformação Implementada:*** **[Descreva sua lógica. Ex: A função converte o conteúdo de texto do arquivo para MAIÚSCULAS antes de retornar o objeto.]**

---

## ✅ Teste e Validação

Para validar o funcionamento, a requisição de leitura do objeto foi direcionada ao **Object Lambda Access Point ARN**, confirmando que a transformação ocorreu.

* **Teste Realizado:** Requisição GET feita ao Object Lambda Access Point para um objeto de teste (`dados/teste.txt`).
* **Resultado Obtido:** O texto original "ola mundo" foi retornado como **"OLA MUNDO"**, comprovando a execução da transformação em tempo real.
* **Logs:** A execução da função foi rastreada e confirmada via **CloudWatch Logs**.

> 📸 *As capturas de tela da Stack do CloudFormation e dos logs de execução estão no diretório* **`images`**.

---

## 📈 Conclusão e Aprendizados
* **Segurança (IAM):** O ponto mais crítico foi garantir que a Lambda tivesse permissão para acessar o **Ponto de Acesso de Suporte**, e não apenas o Bucket S3 raiz.
* **Eficiência (IaC):** O CloudFormation foi essencial para gerenciar a interdependência dos recursos, tornando a arquitetura complexa repetível e automatizada.
