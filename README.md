# OptiDestil • Monte Alegre

Sistema de monitoramento operacional do laboratório e destilação com janela de 2 horas em horários ímpares (`07:00`, `09:00`, `11:00`... `05:00`) e virada de dia operacional às `07:00`.

## Estrutura da Pasta
- `index.html`: painel web configurado com o `FEED_URL` da implantação do Google Apps Script.
- `manifest.json`: manifesto PWA para instalação como aplicativo.
- `sw.js`: service worker para cache dos ativos estáticos sem interferir nas consultas ao feed JSON.
- `icon-192.png` e `icon-512.png`: ícones do aplicativo.
- `Logo_OptiDestil.jpg` e `logo-removebg-preview.png`: marcas e logotipos do sistema.
- `apps-script/Codigo.gs`: referência do código `doGet` vinculado à planilha `19oc9JltyoAsEYbhNbuX2n60pbRQd6U3v`.
