#Welcome to the QuickFixTrayOpencode wiki!

### Entendendo a estrutura do QuickFixTrayOpencode

    folders
    files
    resources

### Acessando a estrutura formada por [folders, files e resources]

##### folders
     / head-fix: esta pasta contém componente frontal para development 
      de uma barra flutuante situada no topo. 
      Seus files são: head_fix.js and head-fix.scss

     
     / styles: esta pasta fornecerá estilo pre-formatados podendo estes serem
      vinculados [linkados] via tag <head> do html, ou vinculado a algum
      arquivo [file] com extensão, sass ou styl as formatações contindas
      nesta pasta , servem para corrigir ou mesmo ter um recurso visual
      adequado para ser usado na loja em algum Tema do TrayOpenCode.

##### files
     / gulpfile.js: este arquvio JS, tem uma alteração sutil na linha 41.
      Esta alteração permite a criação de pastas para melhor divisão do
      dieretório SASS da arquitetura do TrayOpenCode

     / setby_percent.html: este file oferece recurso para exibir desconto em
      formato percentual [%] de produtos em promoção no display de produtos da
      loja. Exemplo: -20% de desconto. 