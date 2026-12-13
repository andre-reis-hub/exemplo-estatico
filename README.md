# exemplo-estatico

Site estático (HTML, CSS, imagens) publicado pelo launchpad.

- Os arquivos do site ficam em `public/` (o `index.html` na raiz dela).
- O `project.toml` diz ao build que é um site estático servido pelo nginx. Não precisa mexer nele.
- No painel do launchpad: **Novo projeto** → URL deste repositório, branch `main`, um nome (vira
  `<nome>.areis-solution.com`).
- Cada push na branch gera um build novo e o site é atualizado sozinho.
