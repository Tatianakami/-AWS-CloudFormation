# 🚀 Projeto AWS - Integração S3 + Lambda

Este projeto demonstra como integrar um bucket do **Amazon S3** com uma função **AWS Lambda**, permitindo que arquivos enviados ao bucket acionem automaticamente a execução da função Lambda para validação.

---
![Upload no S3](assets/arquivo.jpg)

## 📌 Arquitetura

- **Amazon S3** → Armazena os arquivos enviados.
- **AWS Lambda (Python 3.11)** → Função responsável por processar e validar os arquivos.
- **Amazon CloudWatch Logs** → Armazena os logs de execução da função.

Fluxo:
1. O usuário faz upload de um arquivo no **S3**.
2. O **evento de criação de objeto** no S3 dispara a função Lambda.
3. A função Lambda processa o arquivo e retorna o resultado.
4. Logs ficam disponíveis no **CloudWatch**.

 ![Execução da Lambda](assets/logs.jpg)
---

## 🛠️ Tecnologias Utilizadas

- AWS S3  
- AWS Lambda  
- AWS CloudWatch  
- Python 3.11  
- AWS Console & VS Code (com extensão AWS Toolkit)  

---

## 📷 Demonstração do Passo a Passo

### 1️⃣ Criando o bucket no S3
📌 Aqui foi criado o bucket `meu-bucket-step-functions`.

  ![Logs no CloudWatch](assets/metrics.jpg)

---

### 2️⃣ Criando a função Lambda
📌 Criamos a função chamada `validar_arquivo` com código Python inicial:

```python
import json

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }

 ![Logs no CloudWatch](assets/metrics1.jpg)

3️⃣ Configurando notificação do S3 → Lambda

📌 Configuramos o evento s3:ObjectCreated no bucket para acionar a função Lambda.

4️⃣ Testando a função Lambda

📌 No console AWS, usamos o botão Testar para verificar se a função estava respondendo.

Exemplo de resposta:

{
  "statusCode": 200,
  "body": "\"Erro: Nenhum arquivo informado\""
}

5️⃣ Upload de Arquivo no S3

📌 Fizemos o upload de um arquivo manualmente pelo console do S3.

6️⃣ Logs no CloudWatch

📌 Cada execução da função Lambda gerou registros no CloudWatch:

Exemplo de log:

REPORT RequestId: beda5939-4bd3-433b-8193-42544a68f998 Duration: 1.34 ms Memory Size: 128 MB

✅ Resultado Final

Sempre que um arquivo é enviado para o bucket S3, a função Lambda é executada automaticamente.
Os logs podem ser verificados no CloudWatch para confirmar o processamento.

🚀 Como Reproduzir

Criar um bucket no S3.

Criar uma função Lambda em Python.

Configurar notificação de evento do S3 para acionar a função.

Fazer upload de arquivos no bucket.

Monitorar a execução via CloudWatch Logs.

👩‍💻 Autor

Tatiana Kamioka – Bootcamp Coder Girl Santander, DIO  
Projeto desenvolvido como estudo prático de **AWS Lambda + S3**.



