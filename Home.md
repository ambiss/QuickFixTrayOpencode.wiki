#Welcome to the QuickFixTrayOpencode wiki!

### Entendendo a estrutura do QuickFixTrayOpencode

    folders
    files
    resources

### Acessando a estrutura formada por [folders, files e resources]

##### folders
     / headfix: esta pasta contém componente frontal para development 
      de uma barra flutuante situada no topo. 
      Seus files são: hfx.js and headfix.scss

     
     / styles: esta pasta fornecerá estilos pre-formatados podendo estes serem
      vinculados [linkados] via tag <head> do html, ou adequados a algum
      arquivo [file] com extensão, sass ou styl. As formatações contidas
      nesta pasta , servem para corrigir ou mesmo ter um recurso visual
      adequado para ser usado na loja em algum Tema do TrayOpenCode.

##### files
     / gulpfile.js: este arquvio JS, tem uma alteração sutil na linha 41.
      Esta alteração permite a criação de pastas para melhor divisão do
      dieretório SASS da arquitetura do TrayOpenCode

     / setby_percent.html: este file oferece recurso para exibir desconto em
      formato percentual [%] de produtos em promoção no display de produtos da
      loja. Exemplo: -20% de desconto. 