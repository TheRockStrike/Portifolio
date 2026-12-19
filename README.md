# Roque Perez — portfólio

Site estático em HTML, CSS e JavaScript, sem dependências de execução, compilação, rastreamento ou servidor. Os caminhos são relativos para funcionar em repositórios de projeto no GitHub Pages.

## Executar localmente

Na pasta do projeto, execute `python -m http.server 8000` e acesse `http://localhost:8000`. Também é possível usar qualquer servidor estático. Não são necessárias dependências npm.

## Editar conteúdo

O arquivo `content.js` concentra a idade, o telefone e a mensagem de WhatsApp, a trajetória, especialidades, pesquisas, princípios de investigação, vídeos, metodologia e seções do relatório. Os demais textos estão em `index.html`. Revise o conteúdo antes de publicar. A idade é um dado informado para o conteúdo e deve ser atualizada manualmente conforme necessário; não representa tempo de experiência profissional.

Acrescente evidências de pesquisas apenas com autorização e após revisão para publicação. O exemplo de relatório é fictício.

### Adicionar vídeos

Adicione objetos ao array `videos` em `content.js`, por exemplo:

```js
{
  title: 'Título do experimento',
  category: 'Firmware',
  description: 'Descrição autorizada do experimento.',
  technologies: 'Tecnologias utilizadas',
  objective: 'Objetivo da pesquisa',
  learning: 'Aprendizados',
  thumbnail: './videos/miniatura.jpg', // opcional, arquivo local
  type: 'local',
  url: './videos/arquivo.mp4'
}
```

Coloque vídeos próprios na pasta indicada e verifique o tamanho permitido pelo GitHub. Para incorporar conteúdo externo, use `type: 'embed'` e uma URL HTTPS de incorporação de `www.youtube-nocookie.com` ou `player.vimeo.com`, por exemplo `https://www.youtube-nocookie.com/embed/ID_DO_VIDEO`. O carregamento externo só acontece após o visitante clicar em reproduzir; a plataforma externa pode receber dados de conexão nesse momento. URLs de outras origens não são aceitas. A galeria gera os filtros a partir das categorias. Sem vídeos, apresenta um espaço reservado explícito.

## Publicar no GitHub Pages

1. Revise todos os arquivos e informações para garantir que podem ser públicos. O número de WhatsApp ficará público.
2. Crie um repositório no GitHub e envie o conteúdo para a branch `main`.
3. Em **Settings → Pages → Build and deployment**, selecione **GitHub Actions** como origem.
4. O workflow `.github/workflows/deploy.yml` publica o site a cada push na `main`; também pode ser iniciado manualmente em Actions.
5. Após definir o endereço público, substitua `og:image` pela URL HTTPS absoluta de `assets/og-image.png` no `index.html`. A imagem já está preparada em 1200 × 630 para compartilhamento. Se desejar, adicione também `og:url` e um link canônico com o endereço definitivo.

Nenhuma publicação é feita automaticamente sem que o projeto seja enviado a um repositório e o Pages configurado. Para usar outra branch, ajuste o workflow.

## Acessibilidade e privacidade

O site oferece navegação por teclado, link para pular ao conteúdo, conteúdo textual sem depender de animações, preferência por movimento reduzido e layout responsivo. O terminal é uma simulação local; não executa comandos nem acessa o sistema operacional. Não há analytics, cookies de rastreamento ou chamadas externas por padrão. O WhatsApp e eventuais vídeos incorporados levam a serviços externos por interação do visitante.

O processador da primeira seção oferece três camadas interativas, acessíveis também por toque e teclado. A rede de pontos e linhas acompanha as coordenadas da página e responde ao mouse e ao toque sem impedir a rolagem; ela é desativada quando a preferência por movimento reduzido está ativa. O terminal aceita comandos digitados e dispõe de botões de comando rápido. A marca vetorial usada no cabeçalho e no rodapé está em `assets/mark.svg`; o ícone do navegador está em `assets/favicon.svg`.
