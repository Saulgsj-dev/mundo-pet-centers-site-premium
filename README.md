# Mundo Pet Center

Demonstração de site para pet shop, construída com React, TypeScript, Vite e Tailwind CSS.

## Executar localmente

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Personalização antes de publicar

1. Em `src/App.tsx`, altere a constante `WHATSAPP` para o número real, com código do país e DDD (somente números).
2. Substitua endereço, horário, telefone e redes sociais pelos dados reais da loja.
3. Atualize produtos, marcas, categorias e preços demonstrativos.
4. Confirme quais serviços a loja realmente oferece. A seção veterinária está explicitamente marcada como demonstrativa.
5. As imagens são carregadas do Unsplash. Para produção, prefira fotografias autorizadas da própria loja e configure otimização/CDN.
6. O formulário e o clube de vantagens encaminham os dados para o WhatsApp; não há armazenamento em banco de dados.

## Observações

- Preços, marcas, avaliações, telefone, endereço e horários são fictícios e ilustrativos.
- A área de mapa aponta para a região de Campo Grande, não para um endereço comercial específico.
- O filtro de categoria, filtro por tipo de pet, pesquisa, modal de produto, menu mobile e links de WhatsApp estão implementados.
