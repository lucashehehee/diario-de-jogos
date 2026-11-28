# Diário de Jogos

App pessoal para registrar os jogos que zerei: nota em estrelas, data, plataforma, mini crítica e capa (busca pela RAWG). Gera imagem 1080×1920 para story.

Os dados ficam só no aparelho (IndexedDB). Use "Exportar backup" de vez em quando.

Instalar no Android: abrir o endereço no Chrome e tocar em "Instalar app".

## APK

A cada push na `main`, o GitHub Actions gera o APK e publica em Releases ("Diário de Jogos (APK)").
O APK usa uma chave de assinatura fixa (`debug.keystore`), para que novas versões instalem por cima da anterior sem perder os jogos.
