# SafeRun 🛡️
**App PWA de segurança para mulheres**

## Funcionalidades
- 🔴 Botão de pânico grande (toque 3× ou segure 2s)
- 📍 GPS captura coordenadas em tempo real
- 📱 SMS pré-preenchido com localização (abre app nativo)
- 👥 Múltiplos contatos em cascata
- ⏱ Contagem regressiva de 5s (anti-acidental)
- 🏃 Modo corrida com GPS ativo e cronômetro
- 🔒 Modo discreto (calculadora falsa)
- 🔔 Alarme sonoro + vibração

## Como instalar como app nativo

### Android (Chrome)
1. Abra o site no Chrome
2. Toque no menu (⋮) → "Adicionar à tela inicial"
3. Confirme → ícone aparece como app nativo

### iOS (Safari)
1. Abra o site no Safari (não Chrome)
2. Toque em Compartilhar (□↑) → "Adicionar à Tela de Início"
3. Confirme → ícone aparece como app nativo

## Como hospedar (gratuito)

### Opção 1: GitHub Pages
```bash
git init
git add .
git commit -m "SafeRun v1"
git remote add origin https://github.com/SEU_USUARIO/saferun.git
git push -u origin main
# Ative GitHub Pages nas configurações do repositório
```

### Opção 2: Netlify (arraste e solte)
1. Acesse netlify.com
2. Arraste a pasta `saferun/` para o painel
3. Site publicado em segundos com HTTPS

### Opção 3: Vercel
```bash
npx vercel --prod
```

## ⚠️ Importante
- O app **precisa de HTTPS** para funcionar como PWA instalável
- GPS requer permissão do usuário
- O SMS **abre o app nativo** de mensagens pré-preenchido — o envio é confirmado pela usuária
- Para envio 100% automático (sem interação), seria necessário uma API como Twilio/Zenvia

## Modo discreto
- Ícone no topo direito da tela inicial
- Mostra calculadora funcional
- **Toque em "=" três vezes** para voltar ao SafeRun
