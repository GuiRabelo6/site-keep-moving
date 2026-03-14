# Keep Moving Art Studio - Portfolio

Este é o projeto do site portfólio do **Keep Moving Art Studio**, focado em design, ilustração e motion design.

## Estrutura do Projeto

O projeto segue uma estrutura modular para facilitar a manutenção e organização:

- `/src`: Contém todo o código-fonte React.
  - `/components`: Componentes React reutilizáveis (VideoCard, IntroScreen, ExhibitionView).
  - `/data`: Arquivos de dados centralizados (portfolio.ts).
  - `/assets`: Recursos visuais (imagens, vídeos, PDFs) - *Nota: Muitos assets estão na pasta /public para acesso direto.*
- `/public`: Contém assets estáticos acessíveis via URL direta (logo, imagens de perfil, etc).

## Tecnologias Utilizadas

- **React**: Biblioteca principal para a interface.
- **Tailwind CSS**: Estilização baseada em utilitários.
- **Motion (Framer Motion)**: Animações e transições fluidas.
- **Lucide React**: Conjunto de ícones consistentes.
- **Vite**: Ferramenta de build e servidor de desenvolvimento.

## Como Rodar o Projeto

1. Clone o repositório ou extraia o arquivo .zip.
2. Instale as dependências:
   ```bash
   npm install
   ```
3. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```
4. Abra o navegador em `http://localhost:3000` (ou na porta indicada pelo Vite).

## Build para Produção

Para gerar a versão otimizada para produção:
```bash
npm run build
```
Os arquivos finais estarão na pasta `/dist`.

---
Desenvolvido por Guilherme Rabelo.
