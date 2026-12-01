# Medidor 3D

Mede comprimento, largura, altura e volume com a câmera do celular.

- **Modo AR** (Android + Chrome com ARCore): WebXR com hit-test.
- **Modo foto** (qualquer celular): calibra com objeto de referência.

A câmera e o AR só funcionam em **HTTPS**.

## Hospedar

**Netlify Drop (mais rápido):** abra https://app.netlify.com/drop e arraste esta pasta. O link `https://...netlify.app` já vem com HTTPS.

**GitHub Pages:** suba esta pasta num repositório, vá em Settings > Pages, escolha a branch `main` e a pasta `/ (root)`.

**Teste local com túnel:** `npx serve .` e, em outro terminal, `npx cloudflared tunnel --url http://localhost:3000`.

Abra o link no Chrome do Android. Se aparecer "AR disponível neste aparelho", toque em "Iniciar AR".
