# Harmonix DSP — Detector de Notas e Tríades

Detector musical em tempo real, em um único arquivo HTML (`index.html`), sem dependências externas.

## O que faz

- **Nota fundamental** — detecção por autocorrelação (tipo YIN) com afinador em cents
- **Tríades** — maior, menor, diminuta e aumentada, detectadas por cromagrama (PCP) com similaridade de cosseno contra gabaritos
- **Modos** — Híbrido/Auto, Tríade/Acorde e Nota/Afinador
- **Notação** — alternância entre C D E e Dó Ré Mi
- **Visualizações** — cromagrama de 12 classes de altura e espectro FFT
- **Histórico** — notas e tríades estabilizadas recentemente
- **Ajustes** — gate de ruído, referência Lá (A4) entre 432 e 446 Hz e suavização temporal
- **Sintetizador de teste** — notas e tríades geradas internamente (com harmônicos) para testar o algoritmo sem microfone

## Como usar

Abra `index.html` em um navegador moderno e toque em **Iniciar microfone**.

> A captura de microfone (`getUserMedia`) exige um contexto seguro: HTTPS ou `localhost`. Abrindo o arquivo direto do disco (`file://`), o microfone pode ficar indisponível — nesse caso, o modo **Teste** continua funcionando.

Para servir localmente:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Tecnologia

- Web Audio API (`getUserMedia` sem filtros de voz + `AnalyserNode` com FFT de 16384 pontos)
- HTML, CSS e JavaScript puros, sem frameworks nem CDNs
- Interface em português (pt-BR), tema escuro, pensada para celular
