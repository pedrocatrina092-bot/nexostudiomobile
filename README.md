# NEXO Studio — protótipo PWA

## Já funciona
- Interface responsiva para celular e computador.
- Adicionar texto, retângulo e círculo.
- Alterar cor, tamanho, posição e movimento procedural.
- Prévia animada, arrastar elementos e selecionar camadas.
- Salvar/abrir projeto em JSON.
- Exportar animação em WebM usando MediaRecorder e canvas.
- Cache offline após a primeira visita.

## Limitações honestas
Esta versão exporta WebM, não MP4. A exportação grava o canvas em tempo real; mantenha a aba aberta. Ainda não há áudio, editor 3D, biblioteca de personagens, keyframes editáveis ou codificação MP4 nativa. O PWA requer hospedagem HTTPS para instalação e service worker.

## Rodar no computador
Na pasta do projeto: `python -m http.server 8000` e abra `http://localhost:8000`.

## Instalar no Android
Publique os arquivos em hospedagem estática HTTPS, abra no Chrome Android e escolha Instalar app / Adicionar à tela inicial.

## Próximas etapas
1. Salvamento automático em IndexedDB.
2. Timeline com keyframes e curvas.
3. Áudio sincronizado.
4. Exportação MP4 nativa Android via MediaCodec.
5. Motor 3D com Three.js otimizado para celular.
