# portfolio-imagens

Prints e mockups dos projetos exibidos no portfólio (https://portifolio-aedev.vercel.app/). Repositório público: as imagens já são públicas no site.

## URL das imagens

Servidas pelo jsDelivr, a partir da branch `main`:

```
https://cdn.jsdelivr.net/gh/AntonioEduardo-Dev/portfolio-imagens@main/<arquivo>.png
```

O jsDelivr guarda cache da branch por algumas horas. Para ver uma troca na hora, use a URL de purge:
`https://purge.jsdelivr.net/gh/AntonioEduardo-Dev/portfolio-imagens@main/<arquivo>.png`.

## Nomes

- Desktop: `Projeto_01.png` (1440x900).
- Mobile: `ProjetoMobile_01.png` (mockup 1920x960 com dois celulares).
- Os geradores ficam em `~/.config/opencode/docs/scripts/portifolio/`.

## Como adicionar ou trocar uma imagem

1. Copie o arquivo para a raiz deste repositório, seguindo os nomes acima.
2. Commit e push na `main`. Não é preciso mexer no repositório do portfólio.
3. Novo projeto: insira o registro na tabela `portfolio` com `src` igual à URL do jsDelivr.
4. Troca com o mesmo nome de arquivo: o jsDelivr guarda cache por algumas horas. Abra a URL de purge para ver na hora.
5. Para o cache nunca atrapalhar, o `src` também pode apontar para um commit (`@<hash>` no lugar de `@main`), que é imutável. Em troca, a URL precisa ser atualizada no banco a cada mudança.

## Cuidados

- O repositório é público e o jsDelivr só serve repositório público. Não coloque prints com dados reais de clientes.
- Backup dos registros: `~/.config/opencode/docs/scripts/portifolio/backup/` (JSON da tabela `portfolio` antes da migração dos `src`).
