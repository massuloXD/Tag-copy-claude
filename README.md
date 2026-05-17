# RFID Cloner — MIFARE Classic 1K

App Android para leitura e clonagem de tags MIFARE Classic 1K (ISO 14443-A).
Desenvolvido para uso pessoal com a fechadura Soprano DA 201.

## Como compilar

### Pré-requisitos
- Android Studio Hedgehog (2023.1) ou superior
- JDK 17+
- Android SDK 34

### Passos
1. Abra o Android Studio
2. File → Open → selecione esta pasta (RFIDCloner)
3. Aguarde o Gradle sincronizar (~2 min na primeira vez)
4. Conecte o celular via USB com depuração USB ativada
   OU: Build → Build Bundle/APK → Build APK
5. O APK gerado fica em: `app/build/outputs/apk/debug/app-debug.apk`

### Instalar o APK no celular
- Transfira o APK para o celular via USB/WhatsApp/Drive
- Ative "Instalar apps desconhecidos" nas configurações
- Abra o arquivo APK no celular

## Como usar o app

1. **LEITURA**: Pressione o botão, aproxime a tag original (cartão da fechadura)
2. **GRAVAR**: Pressione o botão, aproxime a Magic Card (tag UID gravável)
3. Teste a Magic Card na fechadura

## Tipo de Magic Card necessária
- **Gen1a** (mais comum, "Chinese Magic Card") — recomendada
- **CUID** (Gen2) — funciona na maioria dos casos

## Observações
- Todos os 16 setores foram lidos com chave padrão FFFFFFFFFFFF
- A fechadura Soprano DA 201 valida apenas o UID da tag
- UID original: 394F373E
- 
