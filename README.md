# 📄 Juntar documentos em um PDF — ED-PRINT

Ferramenta web, em um único arquivo HTML, para juntar PDFs e fotos (JPG, PNG) em um só PDF pronto para imprimir. Feita para o dia a dia da **ED-PRINT**: documentos escaneados, RG frente e verso, fotos 3x4 e PDFs digitais, tudo organizado na ordem certa e em folhas A4.

Tudo roda **direto no navegador**: nenhum arquivo é enviado para servidor.

---

## ✨ Funcionalidades

- **Vários formatos de entrada:** PDF, JPG e PNG, adicionados quantas vezes quiser.
- **PDFs digitais preservados:** entram como estão, com o texto selecionável. PDFs protegidos entram como imagem.
- **Seleção de páginas:** escolha quais páginas de cada PDF usar (ex.: `1, 3-5`).
- **Organização da ordem:**
  - botões ↑ e ↓;
  - digitar a nova posição do documento e apertar Enter;
  - arrastar pela miniatura;
  - marcar vários itens (Shift marca um intervalo) e mover todos de uma vez.
- **Rotação manual** de 90° para a esquerda ou direita, e **rotação automática** de fotos horizontais de página inteira.
- **Frente/verso:** junta um documento com o próximo na mesma página, mantendo o tamanho original do scanner.
- **Tamanhos de página para imagens:**
  | Opção | Resultado |
  |---|---|
  | Normal | Imagem em página A4 com margem |
  | Folha inteira, horizontal / vertical | Ocupa a folha toda, sem bordas |
  | Página horizontal / vertical até a margem | Ocupa a folha até a margem de impressão, sem cortar nada |
  | Documento aberto (RG) | Tamanho original, posicionado no topo |
  | Foto 3x4 | Tamanho real (3 × 4 cm), com recorte automático do rosto e várias cópias na mesma folha |
- **Nome do arquivo** final personalizável.

## 🚀 Como usar

1. Baixe o arquivo `Juntar_documentos_em_um_PDF.html`.
2. Abra no navegador (Chrome, Edge ou Firefox).
3. Clique em **+ Adicionar arquivos** e selecione os documentos.
4. Organize a ordem, gire e escolha o tamanho de cada item.
5. Clique em **Gerar PDF**.

> É preciso estar conectado à internet na primeira abertura para carregar as bibliotecas.

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro
- [pdf-lib 1.17.1](https://pdf-lib.js.org/) — montagem do PDF
- [PDF.js 3.11.174](https://mozilla.github.io/pdf.js/) — leitura e renderização de PDFs

## 📁 Estrutura

```
Juntar_documentos_em_um_PDF---ED-PRINT/
├── Juntar_documentos_em_um_PDF.html
└── README.md
```

## 👤 Autor

**Eduardo** — Engenheiro de Software · [@eduardohro](https://github.com/eduardohro)

Desenvolvido para uso na **ED-PRINT**.
