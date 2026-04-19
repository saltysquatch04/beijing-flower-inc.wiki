This page covers deploying the GPT-4.1 model in Azure AI Foundry and retrieving
the credentials needed for the n8n Azure OpenAI credential configuration.

---

## Deploy the GPT-4.1 Model

1. Navigate to [portal.azure.com](https://portal.azure.com) and sign in
2. Create a **Microsoft Foundry** resource
3. Navigate to [ai.azure.com](https://ai.azure.com) and select the resource you just created
4. Click **Models + endpoints** in the left sidebar
5. Click **Deploy model → Deploy base model**
6. Search for **GPT-4.1**, select it, and click **Confirm**
7. Name your deployment, choose **Global Standard** for the deployment type, and click **Deploy**
8. Once the model finishes deploying, click on it from the **Models + endpoints** page
9. On this page you can find the following — save these values for the next step:

| Field        | Description                        |
|--------------|------------------------------------|
| Endpoint URI | The base URL used to call the model |
| API Key      | The authentication key for the model |
| Model Version | The deployed version of GPT-4.1   |

---

## Checklist

Do not proceed to [[n8n Installation & Configuration]] until every item below is complete.

- [ ] Microsoft Foundry resource created in the Azure Portal
- [ ] GPT-4.1 model deployed with Global Standard deployment type
- [ ] Endpoint URI and API Key retrieved from the Models + endpoints page