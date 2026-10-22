# Guia F0-01 — WhatsApp Cloud API

Passo a passo para ativar a conta Meta Business e o número oficial da loja na WhatsApp Cloud API ([issue F0-01](https://github.com/carlosbarretoeng/claud.ia-food/issues/1)).

> **Quando:** pelo [ADR-0004](https://github.com/carlosbarretoeng/claud.ia-food/blob/main/docs/decisoes/0004-gateway-de-mensagens-com-simulador.md), o desenvolvimento usa um simulador de WhatsApp; este guia é pré-requisito do **lançamento do MVP**. Comece a etapa 8 (verificação) algumas semanas antes de lançar.

> **Segredos:** tokens de acesso, token de verificação do webhook, PIN do número e senha do app **nunca** vão para o repositório, issues ou Wiki. Guarde num gerenciador de senhas; no código, só variáveis de ambiente. IDs (WABA ID, Phone Number ID) não são segredos, mas também ficam no `.env`.

## Visão geral

| Etapa | Onde | Depende de CNPJ? | Tempo |
| --- | --- | --- | --- |
| 1. Conta pessoal com 2FA | facebook.com | Não | Minutos |
| 2. Portfólio empresarial | business.facebook.com | Não | Minutos |
| 3. App de desenvolvedor + produto WhatsApp | developers.facebook.com | Não | Minutos |
| 4. Testar com o número de teste | App → WhatsApp → API Setup | Não | 1 hora |
| 5. Número oficial da loja | WhatsApp Manager | Não para registrar; sim para crescer | 1 dia |
| 6. Token permanente (usuário do sistema) | Configurações do portfólio | Não | 30 min |
| 7. Forma de pagamento | WhatsApp Manager | Não | Minutos |
| 8. Verificação da empresa | Central de segurança do portfólio | **Sim** | 5–15 dias (relatos) |

As etapas 1 a 4 já permitem começar o desenvolvimento.

## 1. Conta pessoal

- Use sua conta pessoal do Facebook (a Meta exige uma pessoa como administradora).
- Ative a autenticação em dois fatores.

## 2. Portfólio empresarial (Business Portfolio)

- Em business.facebook.com, crie o portfólio com o nome da loja e um e-mail da empresa.
- Ele agrupa a conta do WhatsApp Business (WABA), os números e as permissões.

## 3. App de desenvolvedor

- Em developers.facebook.com, crie um app do tipo **Business** (caso de uso de WhatsApp) e vincule ao portfólio.
- Adicione o produto **WhatsApp**. A Meta cria automaticamente uma WABA de teste e um **número de teste**.
- Aceite os Termos da WhatsApp Business Platform no WhatsApp Manager quando o aviso aparecer.

## 4. Teste com o número de teste

- Em **WhatsApp → API Setup**, cadastre até 5 telefones como destinatários de teste.
- Envie o modelo `hello_world` para o seu celular pela própria tela.
- O número de teste não exige forma de pagamento para enviar modelos e tem limites reduzidos — suficiente para desenvolver.
- O **webhook** (receber mensagens) precisa de uma URL HTTPS pública: será configurado quando houver o primeiro backend (um túnel local serve para testes).

## 5. Número oficial da loja

**Recomendação: um chip novo, dedicado à loja.**

- O número **não pode estar ativo no app WhatsApp ou WhatsApp Business** ao ser registrado na Cloud API. Se usar um número que já tem WhatsApp, é preciso apagar a conta do app antes (perde-se o uso pelo app).
- Existe o modo "coexistência" (mesmo número no app e na API), mas ele é feito por parceiros da Meta via Embedded Signup — não se aplica a um app próprio como o nosso.
- Registre o número no WhatsApp Manager, valide por SMS ou ligação e defina um **PIN de 6 dígitos** (segredo).
- Defina o **nome de exibição** igual à marca da loja (mesmo nome de site/redes sociais/documentos); a Meta revisa o nome.

## 6. Token permanente

- O token da tela API Setup expira em horas. Para o sistema, crie um **usuário do sistema** (System User) nas configurações do portfólio, atribua o app e a WABA e gere um token com as permissões `whatsapp_business_messaging` e `whatsapp_business_management`.
- Guarde no gerenciador de senhas. Nunca commitar.

## 7. Forma de pagamento

- Cadastre um cartão no WhatsApp Manager. Desde 01/10/2026 a Meta cobra também mensagens de serviço (após 1.000 grátis/mês por número); sem forma de pagamento, a entrega pode ser interrompida ([preços da Meta](https://developers.facebook.com/docs/whatsapp/pricing)).

## 8. Verificação da empresa

- Feita na Central de segurança do portfólio, com documentos da empresa (CNPJ, comprovante de endereço) e, de preferência, um site/domínio com o mesmo nome.
- Necessária para aumentar os limites de mensagens; os limites passaram a valer por portfólio desde 07/10/2025 ([Wati](https://www.wati.io/en/blog/whatsapp-api-access/)).
- Como a loja ainda não está aberta, esta etapa depende da [F0-06](https://github.com/carlosbarretoeng/claud.ia-food/issues/6) (regime tributário/CNPJ). Até lá, desenvolvemos com o número de teste.

## Registrar no `.env` (nunca no repositório)

```
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_WABA_ID=
WHATSAPP_ACCESS_TOKEN=
WHATSAPP_WEBHOOK_VERIFY_TOKEN=
WHATSAPP_APP_SECRET=
```

## Fontes

- [Meta — sobre a WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/about-the-platform)
- [Meta — preços](https://developers.facebook.com/docs/whatsapp/pricing)
- [Meta — onboarding de usuários do app (coexistência)](https://developers.secure.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
- [Wati — pré-requisitos da API](https://www.wati.io/en/blog/whatsapp-api-prerequisites/)
