# Cocar Sagrado

Reescrita do site [cocarsagrado.com.br](https://cocarsagrado.com.br), de leituras e atendimentos espirituais.

Este projeto é só o front. Os dados (leituras, agenda, pedido, cupom, pagamento) vêm da API do Curumirim; aqui não há banco nem back-end. O site atual, em Laravel, fica em outro repositório.

A maior parte do público chega pelo celular, e SEO importa.

## Stack

- Astro, com React só nas partes interativas (ilhas)
- TypeScript no modo estrito
- CSS
- GSAP com ScrollTrigger para as animações de rolagem

## Comandos

Requer Node 22.23.4 ou mais novo.

| Comando           | O que faz                                   |
| :---------------- | :------------------------------------------ |
| `npm install`     | Instala as dependências                     |
| `npm run dev`     | Sobe o servidor local em `localhost:4321`   |
| `npm run build`   | Gera o site em `./dist/`                    |
| `npm run preview` | Abre o build localmente                     |
