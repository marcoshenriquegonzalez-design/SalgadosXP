# Salgados XP — Marcelo Salgados

Projeto inicial Android (APK) com interface offline em português.

## O que já está incluído
- Tela de acesso (senha inicial `1234`; altere em Configurações).
- Cadastro de pedidos com nome do cliente, data e data de entrega.
- Produtos: bolinha de queijo, kibe, coxinha de carne, coxinha de frango, enroladinho de salsicha, bolinha de pizza, travesseirinho de carne e churros.
- Preços configurados como R$ 85,00 ou R$ 70,00 por 100 unidades.
- Quantidades de 5 em 5 (o campo aceita valores múltiplos de 5; ajuste manualmente se necessário).
- Promoção de sexta: adiciona 100 salgados sortidos e 15 churros.
- Pedidos, calendário de entregas, relatórios e recibo.
- Dados locais no aparelho via armazenamento do navegador (WebView localStorage).

## Como gerar o APK sem instalar ferramentas no Android
1. Crie uma conta no GitHub e entre pelo navegador do Android.
2. Crie um repositório novo chamado `SalgadosXP`.
3. Envie todos os arquivos e pastas deste ZIP para o repositório, mantendo a estrutura.
4. Abra a aba **Actions** do repositório.
5. Execute **Build Android APK** (ou aguarde a compilação após enviar para a branch `main`).
6. Abra a execução concluída, vá em **Artifacts** e baixe `SalgadosXP-APK`.
7. Extraia o arquivo baixado. O APK estará dentro da pasta do artefato como `app-debug.apk`.

## Observações importantes
- Este é um APK de teste (debug), não publicado na Play Store.
- A senha inicial `1234` é apenas uma barreira simples; não protege os dados como um sistema empresarial com autenticação segura.
- Os pedidos ficam no armazenamento local do app. Desinstalar ou limpar os dados do aplicativo pode apagar os registros. Exporte/backup antes de trocar de aparelho.
- O recibo é um comprovante simples de pedido, não uma nota fiscal eletrônica.
- A promoção adiciona 100 unidades ao primeiro produto da lista e 15 churros; confira e ajuste a distribuição dos salgados sortidos antes de salvar.
- O preço é interpretado como valor por cento (100 unidades), seguindo os valores informados no projeto.
